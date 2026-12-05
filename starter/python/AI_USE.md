# AI Use Disclosure — PA2

_Generative AI is allowed on PA2 as a tutor, reviewer, debugging partner and
helper with tooling. It is not allowed to be the author of your work. See the PA2
brief, "AI, Authorship and You". Fill in every section. "None" is an acceptable
answer only if it is true._

## 1. Did you use generative AI on this assignment?

- [ ] No. None of us used any generative AI tool for any part of PA2.
- [x] Yes, as described below.

## 2. Statement (the syllabus form)

> The author acknowledges the utilization of _[tool name]_, a language model
> developed by _[provider]_, in the preparation of this assignment. _[Tool name]_
> was employed in the following manner(s) within this assignment: _[for example:
> explaining RFC 6298; reviewing my window code; debugging a timer;
> suggesting test cases; editing DESIGN.md for clarity]_.

> The author acknowledges the utilization of _[CluadeAI]_, a language model
> developed by _[Anthropic]_, in the preparation of this assignment. _[ClaudeAI]_

ChatGPT assisted with:
Formatting
Bug catches

Claude assisted with:
Anylsis Numbers
Capture steps
checksum verification

Claude also assisted with some bug catches when it came to failing code, but I manually fixed them. -Alec Szczechowicz

## 3. Log

_One row per substantive interaction, by any team member. Summaries are fine; you do not need to paste
whole conversations, but keep them in case you are asked._

| # | Who | What was asked (summary) | What was used from the answer | What was changed or rejected | How it was checked |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |

1. Explainations of anylsis facts Q2-Q5 and making sure these answers are accurate.
2. Capture setup and troubleshooting with WSL.
3. Q1 header decoding and checksum verification.
4. Feedback on everything I typed and correcting spelling and grammer errors in the README portion.
5. ChatGPT helped with formatting in transport_etpt.py, and some bug catches, since python formatting confuses me sometimes.

## 4. Where AI-produced material remains

_List each file and function (or document section) that still contains code or
text an AI tool generated, even after you edited it. If none, say none._
1. evidence/pa2-capture.pcap: the packet came from our program, but claude wrote the script that ran tem and I kept this script outside of the repo.
2. evidence/ANALYSIS.md: Claude generated some of the numbers to test abd also Q1-Q5 I wrote answers in my own words and had claude check against each number against the CSV myself. AI explained the analysis and I wrote my take away from it. As well as helped me format data from my measurements.
3. transport_etpt.py: ChatGPT helped format some of the functions, but I wrote them.

## 5. One thing the AI got wrong — or how you checked it

_Describe one answer, suggestion or piece of code that was wrong, misleading or
did not fit the specification, and how you caught it. If you found nothing wrong,
say so and describe how you checked (a test you ran, the part of the
specification you compared it with). If you did not use AI, describe one thing
you got wrong yourself and how you caught it._

1. Claude did originally give me the wrong steps to start a capture, and also used the wrong path to the relay.