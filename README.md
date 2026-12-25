# P16 – Phishing Awareness Campaign with Measurement

CET231 Cyber & Information Security | Phase 2 artefact
Team: PhishGuard Team | Lab group: Lab A4 | Team leader: Mohamed Magdy

| Member | Student ID |
|---|---|
| Mohamed Magdy | 250103405 |
| Abdelrahman Hanfy | 250100525 |
| Abdelrahman Talha | 250101405 |
| Moustafa Mahmoud | 250104275 |
| Yousif Gamal | 240103307 |

## 1. What this artefact is

A short phishing-awareness campaign for consenting adult students, and the
tools used to measure its effect. It contains the campaign materials (poster and video; the interactive quiz is hosted on Blooket),
the pre-test and post-test forms, the raw anonymous responses, the Excel
workbook that scores and compares them, and the evidence for the test cases.

Target behaviours: check the real sender address; inspect a link before
clicking; resist urgency and threats; report or verify instead of reacting.

## 2. Folder structure

| Folder | Contents |
|---|---|
| `01_Materials/` | Poster (`Poster.jpg`), awareness video (about 1 min 48 s, `.mp4`) |
| `02_Forms/` | Pre-test and post-test question lists, answer keys, consent text |
| `03_Data/` | Google Forms exports: pre-test, post-test, feedback survey; `data hashing.txt` |
| `04_Analysis/` | `P16_Analysis.xlsx` (scoring, paired comparison, statistics) and PNG charts |
| `05_Evidence/` | `TC-01/` screenshots and charts, `TC-04/` empty-data run, `TC-05/` scoring re-run, `evidence_index.md`, `test_case_log.md` |
| `06_Report/` | The Phase 2 report (PDF) |

## 3. Requirements

- Microsoft Excel (any recent version) to open `04_Analysis/Analysis/Excel_Workbook/P16_Analysis.xlsx`.
- A web browser and a Google account only if you want to open the live forms.
- No installation, scripts or network access are needed to re-run the scoring.

## 4. Workbook sheets

| Sheet | What it holds |
|---|---|
| `Summary` | Headline results: respondents, matched pairs, means, p-values, effect size |
| `Answer_Key` | Every pre and post question, its topic, the correct answer and its matching item |
| `Pre_Raw` / `Post_Raw` | Responses copied from the exports in `03_Data/` |
| `Pre_Scored` / `Post_Scored` | 1/0 per question by formula against `Answer_Key` |
| `Paired` | One row per matched code; mean, SD, median, paired t-test, sign test, Cohen's d_z |
| `Item_Analysis` | % correct per topic, pre vs post, with chart |
| `Behaviour` | Self-reported habits (pre-test only) |
| `Timing_Check` | Gap between each person's pre-test and post-test |
| `Feedback_Raw` / `Feedback_Summary` | Feedback survey responses and summary |
| `Charts` | The PNG charts from `04_Analysis/Analysis/Charts/` |

## 5. How to re-run the scoring (TC-05)

1. Open `P16_Analysis.xlsx`.
2. Recalculate all formulas (Ctrl+Alt+F9).
3. Check that `Pre_Scored` and `Post_Scored` totals are unchanged and that each `Post_Scored` total equals the Google Forms "Total score" in `Post_Raw` (out of 12).
4. Check `Summary`: pre mean 7.0, post mean 9.0 on the 10 equivalent questions (17 matched pairs).

## 6. How to run a live test with fresh input

1. Submit a new response through the form preview: choose "Yes, I agree" and enter a code starting with `TEST`.
2. In a copy of the workbook, paste the row below the last row of `Pre_Raw` (or `Post_Raw`) and fill the scoring formulas in `Pre_Scored` (or `Post_Scored`) one row down.
3. Confirm the new total matches the expected score, then delete the test row. Rows with no code are skipped, so the analysis returns to its previous values.

## 7. Test cases

| ID | Case | Evidence in this package |
|---|---|---|
| TC-01 | Normal pre/post quiz with a consenting cohort | `05_Evidence/TC-01/`, `03_Data/`, `04_Analysis/` |
| TC-02 | Participant has not consented | Feedback survey export (one "No" row with all answers empty, dated 27 Nov 2026, possibly a team test); no TC-02 folder; partial |
| TC-03 | Form could collect emails | The exports in `03_Data/` contain no email, name or ID column; no TC-03 folder |
| TC-04 | Zero responses | `05_Evidence/TC-04/` (empty copy of the workbook: every result shows "No data") |
| TC-05 | Re-run the quiz scoring | `05_Evidence/TC-05/` (re-run of 2026-12-19: all totals identical); live test at the demo |

## 8. Ethics and privacy

- Informed consent on the first page of the pre-test and the feedback survey; choosing No ends the form. The post-test export has no consent column; all 17 post-test participants had consented on the pre-test.
- No names, emails, phone numbers or ID numbers were collected; email collection was off.
- A self-chosen anonymous code was used only to match pre and post answers.
- No real phishing: all example messages are fictional, use invented names and contain no working links.
- Results are reported at group level only.

## 9. Known limitations

Small self-selected sample; short interval between the two quizzes; self-reported
behaviour; matching by self-chosen code can fail (group averages are then
compared); no control group. See Section 10 of the report.
