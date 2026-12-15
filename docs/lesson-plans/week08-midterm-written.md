# Lesson Plan — Week 8: Midterm Exam (written only)

**Updated 2026-12-15: format fixed — one written paper, 5 items × 20, answers on the paper.**
**Updated 2026-12-13: the separate Week 9 individual practical sitting is cancelled; its 12% now
counts toward this single written exam (20% of the course total). Exam date/time moved to the
official academic-calendar midterm slot.**

| | |
|---|---|
| **Course** | Software Security 2 (02005094, KOSEN-KMITL) |
| **Week / date** | 8 · Tuesday 5 January 2027, 14:00–15:30 |
| **Contact time** | 90 min, one continuous written-exam block (the official midterm slot). Five written items × 20 points, about 15 minutes per item, answers written on the paper (format fixed 2026-12-15). |
| **Lab folder** | `labs/week08-midterm-written` — holds the public format guide and sample item, not a coding target |
| **Slides** | `slides/week08.md` — proctor deck, not a teaching deck |
| **Covers** | Weeks 1–6 |
| **Standards** | Mapped per item in the private key. At topic level: CWE-89 and CWE-78 (Item 3 — injection), CWE-79 and CWE-352 (Item 4 — XSS, CSRF), CWE-287 / CWE-285 family (Item 5 — authentication and authorization), STRIDE (Item 1). Students are never asked for CWE numbers |
| **CLOs addressed** | **CLO1–CLO4, CLO6** (`docs/course-specification.md`, assessment table: "Midterm written / practical … CLO1–4,6"). CLO5 (evaluate/communicate AI claims) is deliberately absent from this paper — it is carried by the Assigned Conventional/AIR-Sec worksheet sections instead |

> **This plan quotes no exam question, no answer and no flag.** The public format guide is
> `labs/week08-midterm-written/exam.md` (format guide and one sample item); the sitting paper, its
> key and the item bank are instructor-only and are referenced here by path only.

---

## 1. What this paper evidences

This is an assessment week, so the objectives are stated as *what a script demonstrates about its
author*, not as what is taught. A student whose script scores well has shown that they can:

**Knowledge (K)**
- K1 — Model a small service (data flows, trust boundaries, STRIDE) and explain what security
  scanners can and cannot show (Item 1, Basic).
- K2 — Explain why a piece of cryptography in application code is or is not safe, using Week 3 ideas
  (Item 2, Basic).
- K3 — Explain SQL and OS command injection as data becoming code, with the boundary and the impact
  (Item 3, Basic).
- K4 — Match output encoding to the HTML context and explain what cookie attributes do and do not
  control (Item 4, Basic).
- K5 — Tell authentication apart from authorization in code and judge a handler's behaviour
  (Item 5, Basic).

**Skills (P)**
- P1 — Analyse tool output against code and write a testable security requirement (Item 1, Technical).
- P2 — Find and fix a crypto-related flaw in code and give tests (Item 2, Technical).
- P3 — Show an injection working on paper, then rewrite the code safely with tests (Item 3, Technical).
- P4 — Show an XSS input and the HTML it produces, fix the output, and reason about a CSRF defence
  (Item 4, Technical).
- P5 — Rewrite token verification and authorization code and give test cases (Item 5, Technical).

**Attitude (A)**
- A1 — Answer in their own words, as the paper's own instruction line requires, rather than reciting
  memorized definitions.
- A2 — Treat a catalogue identifier (a CWE number) as something to justify from the mechanism, not a
  slogan to recite — the paper states that an answer naming the mechanism scores higher than a long general one and
  that CWE numbers are not needed (the paper's instructions).
- A3 — Sit an individual, closed-book written assessment under the same integrity conditions as every
  other graded instrument ([ETHICS.md](../../ETHICS.md)), carrying that standard into a paper sitting
  with no computer to check against.

## 2. Exam blueprint — what is assessed

From the sitting paper and its key (`instructor/exams/kosen-02005094/week08-midterm-sitting-paper.md`,
`week08-midterm-sitting-key.md`), kept at item-and-topic granularity so this file can stay public:
**90-minute slot · one paper (no Form B) · KOSEN cover + answer-sheet pages · 5 items × 20 points ·
100 raw · Basic 50 + Technical 50 · closed book · answers in English or Thai, written in the box under
each part.**

| Item | Topic | Week(s) | Basic | Technical |
|---|---|---|---:|---:|
| 1 | Threat model (DFD, trust boundaries, STRIDE) and scanner triage | 1, 2 | 10 | 10 |
| 2 | Cryptography used in code | 3 | 10 | 10 |
| 3 | Injection — SQL and OS command | 4 | 10 | 10 |
| 4 | XSS output contexts and CSRF | 5 | 10 | 10 |
| 5 | Authentication and access control — JWT and ownership | 6 | 10 | 10 |

**Raw 100 → the whole 20% midterm component** (`instructor/GRADEBOOK.md`: Midterm % = the written
score alone). The former Week 9 practical (12%) is cancelled and its topics — threat-model/scanner
triage and password-hash migration — are covered by Items 1 and 2.

> **Known drift — do not rotate items from this source.** `instructor/exams/item-bank.md`'s own
> "MIDTERM POOL (Weeks 1–6)" section still describes an old four-section exam (A-Concepts /
> B-Spot-the-Vulnerability / C-Applied-SQL-Injection / D-Defense-&-Design, 120 minutes). It is a
> separate, already-logged finding (`instructor/platform-build/deploy/GO-LIVE-CHECKLIST.md`, Week 8
> check, 2026-11-24). Until it is rebuilt, the sitting paper and key under
> `instructor/exams/kosen-02005094/` are the only authoritative description of this exam.

## 3. Preparation before the day

- **Students, before the exam:** revise Weeks 1–6 using the Week 7 consolidation — cumulative review
  quiz `quizzes/quiz1.md`, Security Jeopardy and the two practice checkpoints
  (`labs/week07-review-midterm-prep/mock-ctf.md`) — then read the public format guide
  (`labs/week08-midterm-written/exam.md`) for the format and one sample item. The sample is practice
  only; the real items are handed out on the day and are different.
- **Instructor, at the Week 7 debrief** (`docs/lesson-plans/week07-review-midterm-prep.md` §7.4):
  the closed/open-note decision — whether the Week 7 one-page cheat sheet is admitted — must already
  have been announced there, before students built the sheet. Confirm it was actually said.
- **Instructor, before the day:** print from the final PDF
  `instructor/exams/kosen-02005094/week08-midterm-sitting-paper.pdf` (KOSEN cover + 16 answer-sheet
  pages, 17 pages, A4). Proof one printed copy end to end: the 7.6 pt code blocks must be legible and
  every page must show the Name / Surname / Student ID line. The cover's Word source is
  `week08-midterm-cover.docx`; the question pages are rebuilt from the paper markdown with
  `build_answer_sheet.py` in the same folder.
- **Never post the paper, key or PDF** to Classroom or `learn.zcr.ai` — it is printed and sat offline
  (owner, 2026-12-15).
- **No portal component this week.** Confirmed this is a paper exam with no `learn.zcr.ai`
  assignment or assessment row for Week 8 — nothing to create or check on the portal, unlike every
  ordinary teaching week.
- **⬚** Room, seating plan, number of sections/sittings, invigilator roster and printing arrangements
  are not recorded in this repository.

## 4. The 90-minute block — logistics

The sitting uses the official academic-calendar midterm slot, Tuesday 5 January 2027, 14:00–15:30
(90 minutes). The paper asks students to plan about 15 minutes per item and use the rest to check.
Order of business follows the proctor deck:

| Step | Action | Source |
|---|---|---|
| Before the clock | Seat the cohort apart (one paper only — there is no second form); distribute papers face down | `slides/week08.md` |
| Before the clock | State the duration, the closed-book rule and the integrity policy (no phones, no AI) aloud | `slides/week08.md`, presenter note: "Owner decision 18 Nov 2026: closed book; bring student ID card and pen" |
| Before the clock | State the format and course weight: 5 items × 20, write in the boxes, English or Thai, 20% of the course | `slides/week08.md`, slide *Format and time* |
| Before the clock | State the biggest score-saver — explain the mechanism and give the fix, not just name the bug | `slides/week08.md`, slide *What is assessed* |
| Clock starts | About 15 minutes per item, then checking. Students may leave after the first hour (cover instruction 1) | cover page; `slides/week08.md` |
| On the paper | Name, surname and student ID on the cover **and** at the top of every page — check before collecting | cover instruction 2 |
| At collection | Collect the whole paper (cover + answer pages). There is no separate Week 9 practical sitting — it is cancelled | `slides/week08.md`, closing note |

**Materials allowed.** Closed book throughout (cover instruction 4; `exam.md`);
bring a student ID card and a pen, blue or black; no notes, phone, calculator, computer or AI
(`exam.md`, `slides/week08.md`). Whether the Week 7 one-page cheat sheet is admitted is the
instructor's decision, to be announced at the Week 7 debrief (§3) — confirm it actually was.

## 5. One paper, and make-up sittings

- **One set only** (owner, 2026-12-15): there is no Form B for this midterm. The older Form A/B files
  (`week08-written-specimen-A-key.md`, `week08-written-form-B*.md`) belong to the retired ten-question
  format and are not used.
- **Make-up sittings:** a student who misses the sitting needs a paper they have not been able to
  hear about from classmates. **⬚** Whether a new make-up paper is written, its date, eligibility
  and any cap on the mark are not decided and not recorded in this repository.
- **Do not confuse the current paper with the obsolete top-level files**
  `instructor/exams/week08-midterm-written-{formB,formB-answers}.md` — they describe an old
  four-section exam and are not for use at any sitting.

## 6. Invigilation and academic integrity

Sourced from `instructor/anti-cheating.md` §C (*Written exams (W8/W18)*) and the `slides/week08.md`
presenter notes.

- In-class and **monitored** throughout.
- **One paper for everyone**, so seat students apart; **closed book** — or the one-page cheat sheet
  only, if admitted (§4).
- **No phones, no AI**, stated aloud before the clock starts.
- The paper is individual work; the instruction line on the paper requires answers in the student's
  own words, which is also the marking stance (§7).
- Identical wrong answers across adjacent scripts are the written-exam form of the red flag listed in
  `instructor/anti-cheating.md` §F. Keep the seating record so an adjacency claim can be checked later.
- **If copying is found:** follow `instructor/anti-cheating.md` §G — keep the evidence, apply the
  syllabus penalty consistently, and follow [ETHICS.md](../../ETHICS.md) plus **⬚** (institutional
  conduct process).

## 7. Marking

- **Who marks: ⬚.** The course specification names one instructor (plus a second named instructor at
  course level) and records no explicit co-marker or moderation arrangement for this paper. If more
  than one person marks, fix a split (one marker takes all Technical items across every script) so a
  judgement call is at least applied consistently.
- **The key.** `instructor/exams/kosen-02005094/week08-midterm-sitting-key.md`. **Never** the
  obsolete top-level `instructor/exams/week08-midterm-written-{answers,formB-answers}.md` or the
  retired Form A/B keys (§5) — they describe different papers.
- **The key is point-level.** Every part (1a–5d) has its own mark lines and accepted alternatives.
  Mark by mechanism; language and grammar are never marked, and answers in Thai, English or a mix
  are equal.
- **Borderline answers.** Apply the course specification's rubric stance: credit a correct mechanism
  explained clearly even if a catalogue id is slightly off, or a parameterized-query answer has a
  minor syntax slip but the right bound-value idea. Decide each such class of answer **once**, write
  the ruling in the margin of your working copy of the key, and apply it to every script.
- **Score entry.** Enter the raw score (0–100) in the gradebook column `Midterm written`; `instructor/GRADEBOOK.md`
  computes **Midterm % = the written score alone**, so this paper is the whole 20% midterm component.
  The Week 9 practical was cancelled on 2026-12-13 and its 12% moved into this paper; leave the
  `Midterm CTF` column blank.
- **⬚** Grading scale / letter-grade boundaries (institutional).

## 8. After the exam — item analysis

The repository defines the *loop* but not the *statistics*. Everything below that is not sourced is
marked ⬚ rather than guessed.

1. **Mark, then look at the paper rather than the students.** For each item, note where the cohort
   clustered: near-universal correct (the item discriminated nothing), near-universal wrong (the item
   was mis-set, mis-worded, or the teaching week did not land), and split-with-good-students-wrong
   (the item is probably ambiguous).
2. **Separate a bad item from a real gap.** If Item 1's scanner-triage part failed cohort-wide, that is a Week 2
   signal, not a bad item — feed it to the Week 17 review rather than deleting the item.
3. **Rotate, don't patch.** Build the next cohort's paper from the current sitting paper and key in
   `instructor/exams/kosen-02005094/` (the answer-sheet builder `build_answer_sheet.py` is there
   too). `instructor/exams/item-bank.md`'s own "MIDTERM POOL" is **not** a reliable source (§2).
   `instructor/anti-cheating.md` §E requires rotating the paper every cohort regardless of how the
   items performed.
4. **Write the ruling back.** Every borderline-answer ruling made in §7 is evidence that an item's
   wording could be sharper. Add it to the item's worked-answer note in the current key, or reword the
   item, before it is used again.
5. **Close the loop.** The next cohort must not sit the exact paper this cohort has already seen or
   photographed.

**⬚ Not defined anywhere in this repository, and deliberately not invented here:** which item
statistic is used (facility index, discrimination index, point-biserial or none), the threshold at
which an item counts as discriminating poorly, who reviews the analysis, when it is done, and where
it is recorded.

## 9. Assessment for this week

| Instrument | Evidence | Outcome | Weight |
|---|---|---|---|
| Midterm written paper, Items 1–5 (parts a–d) | The script, 100 pts | K1–K5, P1–P5, A1–A2 | The whole 20% midterm component (`instructor/GRADEBOOK.md`: Midterm % = the written score alone) |
| Invigilation record + seating record | Sitting conditions, incidents | A3 | Integrity control, not a mark |
| Item analysis (§8) | Per-item performance | Course-level, not student-level | Feeds the current KOSEN instruments and the Week 17 review |

No worksheet, no quiz and no portal component this week — nothing is submitted to Classroom,
`learn.zcr.ai` or GitHub.

## 10. Materials

- Public format guide and sample item: `labs/week08-midterm-written/exam.md`
- Week brief: `labs/week08-midterm-written/README.md`
- Proctor deck: `slides/week08.md` (Marp)
- Instructor-only, **never published**: `instructor/exams/kosen-02005094/` — sitting paper
  (`week08-midterm-sitting-paper.md` + print PDF), key (`week08-midterm-sitting-key.md`), cover
  (`week08-midterm-cover.docx`), builder (`build_answer_sheet.py`); `instructor/GRADEBOOK.md`;
  `instructor/anti-cheating.md`
- What students revised from: `labs/week07-review-midterm-prep/` (`quizzes/quiz1.md`,
  `mock-ctf.md`), the Week 1–6 lab folders
- Rules of engagement: [ETHICS.md](../../ETHICS.md)
- **⬚** Printed papers (17 pages each), room booking

## 11. Risks and contingencies

| Risk | Mitigation |
|---|---|
| **The paper leaks before the sitting** — there is only one set | Never post the paper, key or PDF (§3); print close to the day and keep copies with the instructor |
| **The obsolete top-level files or the retired Form A/B keys could be opened while marking** (§5, §7) | Mark only from `week08-midterm-sitting-key.md` |
| **`instructor/exams/item-bank.md`'s MIDTERM POOL still describes an old four-section format** (§2) | Do not rotate items from it until it is rebuilt |
| **`instructor/` is git-ignored** — a colleague marking from a fresh clone of the public repo has **no key at all** | Transfer the key out-of-band before marking day; never "fix" this by committing it |
| **The cheat-sheet admit/no-admit decision is made at the Week 7 debrief, a week earlier** | Confirm it was actually announced there (`docs/lesson-plans/week07-review-midterm-prep.md` §7.4) before relying on it here |
| **Small code text on a photocopy** — the code blocks are 7.6 pt | Print-proof one copy (§3) and check it is legible in greyscale before duplicating |
| **A student loses track of pages** — answers are on 17 loose pages | Staple each paper; name and ID on every page (cover instruction 2) |
| **A student misses the sitting** | Make-up paper, date and eligibility are **⬚** (§5) |
| **The paper is long for 90 minutes** — an outside review estimated about 92 minutes for a strong student; the owner kept the length (2026-12-15) | Note in §12 how many students finished, and feed it into the next paper |

## 12. Post-teaching reflection

*Complete after the session — this also feeds the course's engagement data.*

- Attendance / completion: ⬚
- Time actually used by the cohort (how many finished all five items in 90 min?): ⬚
- Item-by-item mark distribution, and which item was weakest: ⬚
- Items that discriminated poorly, and what replaced them: ⬚
- Borderline-answer rulings made during marking, and the item wording they imply: ⬚
- Integrity incidents, and how they were handled: ⬚
- Anything to change before this exam runs again: ⬚
