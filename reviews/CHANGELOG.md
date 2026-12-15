# Changes

## 2027.3.0 (2026-12-16)

Source: the teaching standard of 15 Dec 2026 (each course stands alone, a term is introduced before it is used, ideas are revealed in the order they are spoken).

- Added: `course-map` (day 1), the generated map of the course after the agenda, and `course-assumes` (day 1), a three-line refresher on language models, prompts and hosted models at the start of Session 1.
- Added: `"terms"` in course.json: 37 terms, each introduced with `<dfn>` on the slide where the room first meets it (personal data, controller, minimisation, hash, weights, quasi-identifier, classification level, open-weight, tuning, threshold, test set, the four bias types, risk register, residual risk, AI disclosure, recall and others). Recap callouts on `keyed-hash`, `three-things-licensed`, `paired-test` and `routing-rule`.
- Changed: progressive reveal on 84 content slides; trainer notes say what each press shows and what to ask before it.
- Changed: headings that named a term before introducing it, or gave away an answer the room is asked to predict, now introduce it or ask the question, and highlighted table rows no longer mark an answer before it is revealed (for example `who-is-who`, `five-rights`, `two-failures`, `quasi-identifiers`, `ninety-six-percent`, `log-past-its-rule`, `three-results`, `forty-results`, `register-results`, `recall-results`); kickers that named a lab step now name the idea.
- Changed: the breach heading follows the Implementing Regulation (an incident that discloses, destroys or gives unauthorised access to personal data); the stand-in card no longer names the variety it misses; the router is introduced on `forty-results`; safeguards, conformity assessments and HMAC are glossed.
- Changed: plain words for terms the course does not teach (a pandas join is "matching", "aggregate" is "summary table", IBANs are "bank accounts", NDMO and SPDX spelled out, MSA written in full, "L × I" as "Likelihood × impact").
- Tightened: on-slide text of Day 1 to 2,597 words. Labs, data, solutions, assessments, slide ids, outcomes and checkpoint keys unchanged.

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
