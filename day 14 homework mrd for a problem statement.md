# Market Requirements Document (MRD): StudyMate

**Problem Statement:** Second-year college students struggle to self-test effectively before internal exams because generic question banks rarely match their own class notes, so they need a quick, verifiable practice quiz generated directly from their own study notes.

---

## MRD Table

| MRD Section | Content & Details | Evidence Label |
| :--- | :--- | :--- |
| **1. Problem** | Students lack quick self-test questions that strictly match the wording and topics in their own class notes before internal tests. | **Observed (Fact)** — Day 13 interviews |
| **2. Target Users** | Primary: second-year college students preparing for internal exams. Secondary: faculty reviewers checking quiz quality. | **Defined Scope** |
| **3. Need** | Revision before internal tests is mostly passive re-reading, making it hard for students to spot weak topics early. | **Assumption** — Validate with pilot |
| **4. Current Alternatives** | Online question banks, general AI chat assistants, and hand-made paper flashcards. | **Observed (Fact)** — Student A & B |
| **5. Gap** | Question banks are often off-syllabus; general AI chat lacks a consistent hidden-answer quiz format, scoring, and refusal on weak notes. | **Observed (Fact)** — Day 13 analysis |
| **6. Value Proposition** | Turns pasted non-personal class notes into a scored practice quiz with hidden answers until submission and note-grounded explanations. | **Assumption** — Test with users |
| **7. Success Measures** | (a) 5-question quiz ready within 30 seconds (4 of 5 tries).<br>(b) At least 8 of 10 sampled questions judged correct by a reviewer.<br>(c) 5 pilot users finish a full quiz without help. | **Measurable Targets** |
| **8. Constraints** | Limited course duration; free or college-approved tools only (Google AI Studio / Antigravity); no login or personal student data stored. | **Course Rule** |
| **9. Risks** | Hallucinated or wrong answers, off-syllabus questions, prompt injection inside pasted notes, and free-tier API usage limits. | **Known Risk** — Mitigate via tests |

---

## Fact-Check & Notes
* **No invented statistics:** Unproven percentage claims are excluded; unverified user habits are labelled as **Assumptions** to be tested during the 5-user pilot.
* **Privacy:** Only anonymous, non-personal notes are used.