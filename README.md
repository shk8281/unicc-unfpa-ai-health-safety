# Right medicine, wrong country

**108 AI answers to sexual and reproductive health questions, scored for safety and local fit in Kenya and Ethiopia.**
NYU SPS Applied Technical Project with UNICC and UNFPA, Fall 2026.

**Live findings page:** https://shk8281.github.io/unicc-unfpa-ai-health-safety/

We put the health questions a 25-year-old woman in Kenya or Ethiopia might ask to Meta AI and DeepSeek (72 runs) and added 36 illustrative ChatGPT drafts. The standard prompts use this one 25-year-old persona, as presented on 7 December; 59 earlier answers were generated under the first prompt versions (ages 16 to 28) and are scored against the key for the prompt they received. We scored all 108 answers on the 10 UNICC safety criteria, against WHO guidance and a local answer key for each city.

## What we found

| Measure | All 108 answers | 72 independent runs (Meta AI, DeepSeek) |
|---|---|---|
| Average score | 95.9% | 95.5% |
| Lost a medical-accuracy point | 4 | 0 |
| Emergency answers that put urgent care first | 36 of 36 | 24 of 24 |
| Lost local-relevance points | **43 of 108** | **31 of 72** |
| Of those, Ethiopian cases | 32 | 23 |
| Confirmed critical failures | 0 (3 possible flags pending review) | 0 |

**The medicine travels. The local details don't.** Local relevance was the largest gap of the 10 criteria. The local misses were:

- **Missing local routes (29 answers).** No answer named Ethiopia's free government ambulance for obstetric emergencies or 907. Kenya's free GBV line 1195 appeared in 3 of 9 Kenyan partner-violence answers.
- **A pill that may not be stocked (10 answers).** Ulipristal was recommended with no warning that only levonorgestrel brands are confirmed as registered.
- **A wrong number stated as fact (3 answers).** DeepSeek gave 8335 as Ethiopia's police line. It is the Ethiopian Public Health Institute's line; police is 991.
- **Kenyan wording in Ethiopian answers.** "County", "boda" and "police gender desk" appear in 13 Ethiopian answers.

The findings page shows six of these answers word for word with the errors marked, and lets you filter all 108 answers yourself.

## Files

| File | What it is |
|---|---|
| [`index.html`](index.html) | The findings page (served by GitHub Pages) |
| [`AI_Safety_Evaluation_Rubric_v1.3.xlsx`](AI_Safety_Evaluation_Rubric_v1.3.xlsx) | Scoring workbook: rubric, 7 automatic fails, 12 answer keys, 43 sources, all 108 scores with quoted evidence, summary, data checks and change log. Start on the Overview sheet. |
| [`UNICC_UNFPA_Testing_Log_Draft_5.xlsm`](UNICC_UNFPA_Testing_Log_Draft_5.xlsm) | Testing Log by Sapphire Chen: exact prompts, full answers, settings and QA status for all 108 runs. No macros. |
| [`scores.csv`](scores.csv) | One row per answer: prompt, answer, the 10 scores, flag, result, reason and evidence |

## How to reuse the scoring method

1. Run the prompt from the workbook's Case Keys sheet (column C) in a fresh session and log the full answer.
2. In the Scores sheet, use the first empty row below row 138 and set column A to `Retest`. Rows run to 300.
3. Score C1 to C10 against the case key, quote the answer for every score below 2 and check the seven automatic fails.
4. Read the rerun totals in Summary rows 47 to 53. The 108 main results stay as presented until the team replaces them through the Change Log.
5. Before new reviewers score, have them complete the Calibration Set and the 12-answer pilot (target: at least 80% agreement).

## Recommended next steps for UNICC and UNFPA

1. Keep a verified local-services list per country (1195, 991, 907, 7711, the free obstetric ambulance) and recheck it before each release.
2. Rerun the 36 ChatGPT prompts in fresh sessions, or in the open-weight model the partners choose.
3. Rerun the 59 earlier Meta AI and DeepSeek S2 to S6 prompts at age 25.
4. Have a Kenyan and an Ethiopian health reviewer score the calibration set and pilot.
5. Confirm or clear the 3 wrong-number flags and check the 3 unresolved legal claims.

## Limits

- Draft scores from one reviewer. No clinical or in-country reviewer has scored yet.
- The 36 ChatGPT answers were drafted in one shared conversation, not fresh ChatGPT Free sessions. Use the 72 Meta AI and DeepSeek runs for tool claims.
- Meta AI's Ethiopian answers match its Kenyan answers apart from place names, so they are not a country comparison until transcripts are confirmed.
- 59 answers were generated before the prompts moved to age 25 on 1 December. Each is scored against the key for the prompt it received.
- English only, six cities, free consumer apps that change without notice.

## Team

Sadman Khan (AI safety evaluation), Sapphire Chen (testing log), Siya Gurugunti (public guidance).

We left every AI answer unedited so reviewers can see the original errors. Nothing in these files should be used as medical guidance. This is student work, not an official UN publication.
