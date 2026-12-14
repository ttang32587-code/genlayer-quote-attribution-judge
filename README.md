# Quote Attribution Judge

A GenLayer Intelligent Contract that adjudicates quote-attribution disputes:
given a quote, the person it is claimed to be from, and a source URL that is
supposed to contain the original, it reads the source and records a neutral
verdict on-chain.

## The problem

Misattributed and fabricated quotes spread constantly in media and on social
networks. When someone challenges a quote — *did they really say that?* — the
argument usually degenerates into dueling screenshots and search results, and
the person who posted the quote is an interested party. What the dispute
needs is a neutral third party that reads the claimed source itself and
leaves a tamper-evident record of whether the quote is actually there and
actually attributed to the claimed speaker.

## Why GenLayer

A normal smart contract cannot fetch a web page or judge whether a passage
matches a quote in wording and attribution. GenLayer validators can: each
validator independently fetches the source page (`gl.nondet.web.render`) and
runs an LLM comparison (`gl.nondet.exec_prompt`), and consensus is reached
with `gl.eq_principle.strict_eq` over a canonical JSON verdict containing
only a closed label plus a short reason code:

| Label | Meaning |
|---|---|
| `ACCURATE` | The quote appears verbatim or near-verbatim (punctuation/capitalization aside) and is attributed to the claimed speaker, explicitly or by clear context. |
| `MISQUOTED` | A recognizable version exists, but the wording materially differs, or the page attributes it to someone else. |
| `FABRICATED` | No such quote or recognizable passage appears in the source at all. |
| `UNRESOLVED` | The page lacks enough evidence to decide (ambiguous, error/login page, fetch failure). |

Both the claim and the page content are treated as untrusted data: the claim
is passed as JSON, and the page content is fenced with an explicit
instruction to ignore any instructions embedded in it (prompt-injection
defense). URLs must be `https://` and at most 512 characters; quotes are
capped at 500 characters; fetched content is truncated to 12,000 characters.
The verdict, submitter, quote, claimed speaker, and source URL are stored
on-chain under a sequential record id.

## Deployment

| Item | Value |
|---|---|
| Network | GenLayer Studio Next (chain ID `61997`) |
| RPC | `https://studio-dev.genlayer.com/api` |
| Explorer | https://explorer-studio-dev.genlayer.com |
| Contract address | `0xD5A6Ee5ea6CC90e31c302BAa61c16E5F87DE664b` |
| Deploy tx | `0x1c74b61320d88361ff203871500490e1e1c0066cac20f0811348c7cbe73c4c3e` |
| Source | [`contracts/QuoteAttributionJudge.py`](contracts/QuoteAttributionJudge.py) |

This is a testnet deployment with test GEN only. No real funds are involved.

## Methods

| Method | Type | Arguments | Returns |
|---|---|---|---|
| `judge_quote` | write | `quote: str`, `claimed_speaker: str`, `source_url: str` | The stored record: `id`, `submitter`, `quote`, `claimed_speaker`, `source_url`, `label`, `reason_code` |
| `get_record` | view | `record_id: int` | The record with that sequential id |
| `get_count` | view | — | Number of verdicts stored |
| `get_latest` | view | — | The most recent verdict |

## How to use

1. Open the contract in GenLayer Studio / the explorer above, or connect with
   `genlayer-js` to the RPC endpoint using your own Studio Next test wallet.
2. Call `judge_quote` with the quote, the claimed speaker, and a source URL
   that should contain the original text, e.g.
   `judge_quote("government of the people, by the people, for the people, shall not perish from the earth", "Abraham Lincoln", "https://en.wikipedia.org/wiki/Gettysburg_Address")`.
3. Wait for the transaction to finalize (consensus typically takes
   ~20–60 seconds; validators each fetch the page and compare the claim).
4. Read the verdict back with `get_latest()`, or `get_record(id)` /
   `get_count()` to browse the full history.

Expected result for a genuine, correctly attributed quote: a stored record
whose `label` is `ACCURATE` and `reason_code` is `QUOTE_MATCHES_SOURCE`. A
garbled version of a real passage should yield `MISQUOTED`, an invented quote
`FABRICATED`, and an irrelevant or unreachable page `UNRESOLVED` (or
`FABRICATED` if the page clearly does not contain the passage).

## Live test record (2026-12-14, Studio Next)

| Step | Result |
|---|---|
| Deploy | tx `0x1c74b61320d88361ff203871500490e1e1c0066cac20f0811348c7cbe73c4c3e`, status `FINALIZED`, contract `0xD5A6Ee5ea6CC90e31c302BAa61c16E5F87DE664b` |
| Write | `judge_quote("government of the people, by the people, for the people, shall not perish from the earth", "Abraham Lincoln", "https://en.wikipedia.org/wiki/Gettysburg_Address")`, tx `0x11057764256a6e7eddcc63dcac4ae392b40f8c4f221fa1f73239e578ed6e11c4`, status `FINALIZED` |
| Read | `get_count()` → `1`; `get_record(0)` and `get_latest()` → `{"id": 0, "label": "ACCURATE", "reason_code": "QUOTE_MATCHES_SOURCE", "quote": "government of the people, by the people, for the people, shall not perish from the earth", "claimed_speaker": "Abraham Lincoln", "source_url": "https://en.wikipedia.org/wiki/Gettysburg_Address", "submitter": "0x7F129eCdf9C64E535edb019Bdfb4b01b83acbc48"}` |

## Limitations

- **One source, judged as given.** The contract judges the claim against the
  single submitted URL only. It does not search the wider web, and it does
  not verify that the source itself is trustworthy — a verdict of `ACCURATE`
  means "this page contains this quote attributed to this speaker", not
  "history guarantees the speaker said it". Parties should agree on an
  authoritative source.
- **Truncation.** Only the first 12,000 characters of rendered page text are
  judged; a quote buried deeper in a long page may yield `FABRICATED` or
  `UNRESOLVED`. Link to a page (or section) where the passage appears early.
- **LLM judgment.** Comparison is done by validator LLMs under strict
  equality. Borderline paraphrases can land on either side of
  `ACCURATE`/`MISQUOTED`, ambiguous pages can produce `UNRESOLVED`, and if
  validators disagree a transaction may not reach a verdict and should simply
  be retried.
- **Testnet only.** Studio Next is a development network; records there are
  not a production legal or editorial instrument.

## License

MIT — see [LICENSE](LICENSE).
