# Quote Attribution Judge

A GenLayer Intelligent Contract that adjudicates quote-attribution
disputes: given a quote, the person it is claimed to be from, and an HTTPS
source URL that is supposed to contain the original, it reads the source,
runs **two separate rule checks** — one for the passage, one for the
speaker — and records both sub-verdicts plus the aggregated label
on-chain.

## The problem

Misattributed and fabricated quotes spread constantly in media and on
social networks. When someone challenges a quote — *did they really say
that?* — the argument usually degenerates into dueling screenshots and
search results, and the person who posted the quote is an interested
party. A single "accurate / not accurate" score also hides *why* a quote
fails: the words may be real but credited to the wrong person, or the
person right but the wording invented. What the dispute needs is a
neutral third party that checks the passage and the attribution
**separately** against the claimed source and leaves a tamper-evident
record of each check.

## How it works (v2)

Each GenLayer validator independently fetches the source page
(`gl.nondet.web.render`) and applies two independent rules via
`gl.nondet.exec_prompt`. Each rule produces its own stored sub-verdict;
the final label is then aggregated **deterministically in code**, never
by the LLM:

**Rule A — `passage_check`** (is the passage in the source?)

| Value | Meaning |
|---|---|
| `PASSAGE_VERBATIM` | Quote appears verbatim / near-verbatim (punctuation, capitalization, whitespace aside). |
| `PASSAGE_RECOGNIZABLE` | A recognizable version exists, but the wording materially differs. |
| `PASSAGE_ABSENT` | No such quote or recognizable passage appears in the source. |
| `PASSAGE_UNRESOLVED` | Page gives insufficient evidence (ambiguous, error/login page, fetch failure). |

**Rule B — `speaker_check`** (does the source attribute it to the claimed speaker?)

| Value | Meaning |
|---|---|
| `SPEAKER_CONFIRMED` | Source attributes the passage to `claimed_speaker`, explicitly or by clear context (e.g. the page is the text of that speaker's own speech or work). |
| `SPEAKER_DIFFERENT` | Source attributes the passage to someone else. |
| `SPEAKER_UNRESOLVED` | Source does not state who said/wrote it. |

**Aggregation (in code)**

| passage_check | speaker_check | label | reason_code |
|---|---|---|---|
| `PASSAGE_VERBATIM` | `SPEAKER_CONFIRMED` | `ACCURATE` | `QUOTE_AND_SPEAKER_CONFIRMED` |
| `PASSAGE_RECOGNIZABLE` | `SPEAKER_CONFIRMED` | `MISQUOTED` | `WORDING_DIFFERS` |
| `PASSAGE_VERBATIM` / `PASSAGE_RECOGNIZABLE` | `SPEAKER_DIFFERENT` | `MISQUOTED` | `ATTRIBUTED_TO_OTHER_SPEAKER` |
| `PASSAGE_ABSENT` | any | `FABRICATED` | `PASSAGE_NOT_IN_SOURCE` |
| present | `SPEAKER_UNRESOLVED` | `UNRESOLVED` | `SPEAKER_NOT_CONFIRMED` |
| `PASSAGE_UNRESOLVED` | any | `UNRESOLVED` | `INSUFFICIENT_EVIDENCE` (or `FETCH_FAILED` / `PAGE_EMPTY`) |

Consensus is `gl.eq_principle.strict_eq` over a canonical JSON string
containing only the two sub-verdicts, so validators compare byte-for-byte
and the stored record shows exactly which rule passed or failed. The
claim and page content are treated as untrusted data: the claim is passed
as JSON and the page is fenced with an explicit instruction to ignore
instructions embedded in it (prompt-injection defense). URLs must be
`https://` and at most 512 characters; quotes are capped at 500
characters; fetched content is truncated to 12,000 characters.

> v2 note: v1 produced a single label from one combined judgment. v2
> stores the passage and speaker sub-verdicts separately and aggregates
> them with an auditable in-code table.

## Deployment

| Item | Value |
|---|---|
| Network | GenLayer Studio Next (chain ID `61997`) |
| RPC | `https://studio-dev.genlayer.com/api` |
| Explorer | https://explorer-studio-dev.genlayer.com |
| Contract address (v2) | `0xcdDA075d0843ad4CE3aC854676f973C07857724C` |
| Deploy tx (v2) | `0x679f172f647d71a104d99729de914216d1f3d1d3eb27279ab617f9c64dedc319` |
| Source | [`contracts/QuoteAttributionJudge.py`](contracts/QuoteAttributionJudge.py) |
| Previous v1 | `0xD5A6Ee5ea6CC90e31c302BAa61c16E5F87DE664b` (superseded) |

This is a testnet deployment with test GEN only. No real funds are involved.

## Methods

| Method | Type | Arguments | Returns |
|---|---|---|---|
| `judge_quote` | write | `quote: str`, `claimed_speaker: str`, `source_url: str` | The stored record: `id`, `submitter`, `quote`, `claimed_speaker`, `source_url`, `passage_check`, `speaker_check`, `label`, `reason_code` |
| `get_record` | view | `record_id: int` | The record with that sequential id |
| `get_count` | view | — | Number of verdicts stored |
| `get_latest` | view | — | The most recent verdict |

## How to use

1. Open the contract in GenLayer Studio / the explorer above, or connect
   with `genlayer-js` to the RPC endpoint using your own Studio Next test
   wallet.
2. Call `judge_quote` with a valid quote, the claimed speaker, and an
   HTTPS source URL that should contain the original text, e.g.
   `judge_quote("government of the people, by the people, for the people, shall not perish from the earth", "Abraham Lincoln", "https://en.wikipedia.org/wiki/Gettysburg_Address")`.
3. Wait for the transaction to finalize (consensus typically takes
   ~20–60 seconds; validators each fetch the page and run both rules).
4. Read the verdict back with `get_latest()`, or `get_record(id)` /
   `get_count()` to browse the full history.

Expected result for a genuine, correctly attributed quote:
`passage_check=PASSAGE_VERBATIM`, `speaker_check=SPEAKER_CONFIRMED`,
`label=ACCURATE`. The same passage credited to the wrong person yields
`PASSAGE_VERBATIM` + `SPEAKER_DIFFERENT` → `MISQUOTED` /
`ATTRIBUTED_TO_OTHER_SPEAKER`; an invented quote yields
`PASSAGE_ABSENT` → `FABRICATED`.

## Live test record (2026-12-17, Studio Next, v2)

| Step | Result |
|---|---|
| Deploy | tx `0x679f172f647d71a104d99729de914216d1f3d1d3eb27279ab617f9c64dedc319`, status `FINALIZED`, contract `0xcdDA075d0843ad4CE3aC854676f973C07857724C` |
| Write 1 (correct speaker) | `judge_quote("government of the people, by the people, for the people, shall not perish from the earth", "Abraham Lincoln", "https://en.wikipedia.org/wiki/Gettysburg_Address")`, tx `0x0a7a0bf5c5d5a329d658798f794877046d27b0b92e057560a31011b53fd4a674`, `FINALIZED` → `passage_check=PASSAGE_VERBATIM`, `speaker_check=SPEAKER_CONFIRMED`, `label=ACCURATE`, `reason_code=QUOTE_AND_SPEAKER_CONFIRMED` |
| Write 2 (wrong speaker) | Same quote and source, `claimed_speaker="George Washington"`, tx `0x5fcf4108cdbdecc2dfbc232123e2533a236242017b4cd6ddcceeea883dc0b7ca`, `FINALIZED` → `passage_check=PASSAGE_VERBATIM`, `speaker_check=SPEAKER_DIFFERENT`, `label=MISQUOTED`, `reason_code=ATTRIBUTED_TO_OTHER_SPEAKER` |
| Read | `get_count()` → `2`; `get_record(0)` / `get_record(1)` return the two records above |

The two writes differ only in the claimed speaker, demonstrating that the
passage rule and the speaker rule are evaluated and stored separately.

## Limitations

- **One source, judged as given.** The contract judges the claim against
  the single submitted URL only. It does not search the wider web, and it
  does not verify that the source itself is trustworthy — `ACCURATE`
  means "this page contains this quote attributed to this speaker", not
  "history guarantees the speaker said it". Parties should agree on an
  authoritative source.
- **Truncation.** Only the first 12,000 characters of rendered page text
  are judged; a quote buried deeper in a long page may yield
  `PASSAGE_ABSENT` or `PASSAGE_UNRESOLVED`. Link to a page (or section)
  where the passage appears early.
- **LLM judgment.** The two rules are applied by validator LLMs under
  strict equality. Borderline paraphrases can land on either side of
  `PASSAGE_VERBATIM`/`PASSAGE_RECOGNIZABLE`; ambiguous pages can produce
  `UNRESOLVED` sub-verdicts.
- **Testnet only.** Studio Next is a development network; records there
  are not a production legal or editorial instrument.

## License

MIT — see [LICENSE](LICENSE).
