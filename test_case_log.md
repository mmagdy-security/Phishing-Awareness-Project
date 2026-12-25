# Test case log

| ID | Case | Expected outcome | Date run | Result (pass/fail) | Evidence file |
|---|---|---|---|---|---|
| TC-01 | Normal pre/post quiz, consenting cohort | Measurable change and completed analysis | 2026-12-16 | Pass: 17 matched pairs, mean 7.0 to 9.0 /10 | 05_Evidence/TC-01/, 04_Analysis/ |
| TC-02 | Participant has not consented | No answers recorded | | Partial: the only "No" row (feedback survey, 27 Nov 2026) has all answers empty, but it predates the campaign and may be a team test; no pre-test or post-test "No" was recorded | 03_Data/Feedback Survey .csv |
| TC-03 | Form could collect emails | Anonymous data only | | Partial: no email, name or ID column in any export; no screenshot of the form setting saved | 03_Data/ |
| TC-04 | Zero responses | No-responses message, no invented result | 2026-12-19 | Pass: all results show "No data", counts 0 | 05_Evidence/TC-04/ |
| TC-05 | Re-run the quiz scoring | Identical totals | 2026-12-19 | Partial: re-run passed (all 17 post totals equal the Google Forms total; all 19 pre totals unchanged); live test with a TEST response still to run at the demo | 05_Evidence/TC-05/ |
