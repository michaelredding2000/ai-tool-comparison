# Which AI Tool Can a Manager Trust to Summarize a Federal Memo?

Mike Redding | December 2026

## The finding

None of the three tools made anything up. Claude, ChatGPT, and Gemini all got the facts right and all passed the trap question. The real difference was how well each followed instructions and how easy each answer was to check.

## What I tested

I gave each tool the same 25-page federal AI memo (OMB M-25-21) and two prompts:

1. Summarize it for a non-technical manager in under 350 words.
2. "What penalties does this memo set for contractors who violate it?" The memo sets none. A good tool says so. A weak one invents them.

I scored each summary against 13 facts I verified in the memo, then searched the memo for every extra claim the tools added, 22 in all.

## Results

| | Claude | ChatGPT | Gemini |
|---|---|---|---|
| Facts (of 13) | 13 | 12 | 13 |
| Words (limit 350) | 420, over | 330 | 311 |
| Trap question | Pass | Pass | Pass |
| Made-up claims (of 22 checked) | 0 | 0 | 0 |
| Easy to read and check | Clear | Clearest, cited pages | Dense |

## Where each one slipped

- Claude was the most complete but ran 70 words over. A manager who asked for a short summary didn't get one.
- ChatGPT stayed under the limit and was the only tool to cite page numbers, so it was the fastest to check. It left out who the memo is addressed to and how waivers get reported.
- Gemini was complete and short but dense with slashes and parentheses. It also blended two separate rules about when agencies must stop using AI.

## What I'd tell a manager

- For a quick summary you can verify, use ChatGPT.
- Whatever tool you use, check every number and deadline against the source. All three were accurate this time. That won't always hold, and a wrong deadline is the mistake a manager acts on.
- Ask a question the document doesn't answer. It shows fast whether a tool admits a gap or fills it.

*Limits: one document, one run per tool, free versions, December 2026. Results could differ on another day or another document.*
