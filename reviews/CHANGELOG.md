# Changes

## 2027.2.0 (2026-12-14)

Source: the alignment of the AI Engineering and Data Science tracks (one owner per concept, exam-style practice items, pace).

- Re-aimed: Day 2 Session 4 is now "Data licences and provenance". Model weight licences are read in depth in AE-207; this course reads the data a build would be tuned on.
- Added: `cc-conditions` (day 2): the four Creative Commons conditions (BY, SA, NC, ND) and what each means for tuning data; a licence is not a lawful basis.
- Replaced: `three-cards` (two model cards and one dataset) by `three-datasets` (two course-made example dataset cards and the Alpaca card). Lab 2.4 reads three dataset cards and records provenance in the register; `labs/data/licences.json`, `prepare_data.py` and the reference results updated.
- Added: `principles-to-practice` (day 3): the seven AI Ethics Principles, each mapped to what the build must do and where it is checked, for AE-207 and DS-207 to rely on.
- Changed: the outcomes of Day 2 Session 4 and Day 3 Session 1; the sources drop the two model cards and the Gemma terms and add the CC BY-SA 4.0 deed.
- Tightened: on-slide text of Day 1 (pace).
- Added: sixteen exam-style practice questions, at least one per teaching session.
- Renamed: the case organisation and its assistant are described instead of named ("a private school group with four campuses", "the parent-enquiry assistant"), and real city and district names in the case and its data are coded (Cities C1 to C3, Districts D-01 to D-15). The helper files that carried the old names were renamed to `labs/schools.py`, `labs/assistant.py` (class `Assistant`, environment variables `ASSISTANT_MODEL` and `ASSISTANT_HOSTED_MODEL`) and `labs/data/assistant_log.jsonl`, and three slide ids to `school-group-and-assistant`, `assistant-pipeline` and `assistant-tier`. Data, reference results and notebooks were regenerated.
- Fixed (review): the NC row of `cc-conditions` and the item `licence-four-cards` describe non-commercial by the use (material for paid courses, a fee-charging service), not by who the user is; Day 3 adds one plain sentence to six table slides (pace).
- Fixed (review): the Lab 2.4 check reads "does not fit the school group's fee-charging service"; notebooks regenerated from the source.
