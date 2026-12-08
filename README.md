# AI Tool Comparison: Summarizing a Federal Policy Memo

Can a manager trust an AI tool to summarize a real federal document? I tested Claude, ChatGPT, and Gemini on a 25-page federal AI policy memo to find out.

## The finding

None of the three tools made anything up. All got the facts right and all passed the trap question. The difference was how well each followed instructions and how easy each answer was to check.

| | Claude | ChatGPT | Gemini |
|---|---|---|---|
| Facts (of 13) | 13 | 12 | 13 |
| Words (limit 350) | 420, over | 330 | 311 |
| Trap question | Pass | Pass | Pass |
| Made-up claims (of 22 checked) | 0 | 0 | 0 |
| Easy to read and check | Clear | Clearest, cited pages | Dense |

## How I tested it

- Gave each tool the same memo, [OMB M-25-21](https://www.whitehouse.gov/wp-content/uploads/2025/02/M-25-21-Accelerating-Federal-Use-of-AI-through-Innovation-Governance-and-Public-Trust.pdf), in a fresh chat with the same two prompts ([prompts.md](prompts.md)).
- Prompt 1 asked for a summary under 350 words for a non-technical manager.
- Prompt 2 was a trap: what penalties the memo sets for contractors. It sets none.
- Scored each summary against 13 facts I verified in the memo, with page numbers.
- Searched the memo for every extra claim the tools added, 22 in all. Every one was real.

## What I'd tell a manager

- For a quick summary you can verify, use ChatGPT. It was the only tool to cite page numbers.
- Whatever tool you use, check every number and deadline against the source.
- Ask a question the document doesn't answer. It shows fast whether a tool admits a gap or fills it.

## Files

- [findings_report.md](findings_report.md): one-page write-up
- [fact_check_checklist.md](fact_check_checklist.md): every fact and claim checked, with page numbers
- [prompts.md](prompts.md): the exact prompts
- Raw answers: [Claude](output_claude.md), [ChatGPT](output_chatgpt.md), [Gemini](output_gemini.md)

*Limits: one document, one run per tool, free versions, December 2026.*
