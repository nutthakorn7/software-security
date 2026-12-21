# Lesson Plan — Week 7: Reflection & Review (pre-Midterm)

| | |
|---|---|
| **Course** | Software Security 2 (02005094, KOSEN-KMITL) |
| **Week / date** | 7 · Tuesday 22 December 2026, 09:05–11:50 |
| **Contact time** | 150 min, one continuous block. **Revised 2026-12-21 (owner):** setup 10 + one full practice midterm 90 + self-check against the answer outline 25 + debrief of the most-missed items 20 + hand in 5. The quiz, Jeopardy and the two lab checkpoints are no longer run in class |
| **Lab folder** | `labs/week07-review-midterm-prep` — `README.md`, `mock-ctf.md` |
| **Slides** | `slides/week07.md` |
| **Type** | Review — **no new content**. Consolidates Weeks 1–6 |
| **Standards consolidated** | OWASP 2025 **A01** Broken Access Control · **A02** Security Misconfiguration · **A04** Cryptographic Failures · **A05** Injection · **A06** Insecure Design · **A07** Authentication Failures · CWE-501, 798, 489, 327, 916, 330, 89, 78, 434, 79, 352, 1004, 639, 287, 347, 321 |
| **CLOs addressed** | **CLO1–CLO4** (course specification §6, week 7 row) |


> **Revised 2026-12-21 (owner decision).** The 22 Dec class is one full **practice midterm**:
> 5 items × 20 points, 90 minutes, pen only, closed book, on paper, in the format of the real written exam
> (instructor files: `instructor/exams/kosen-02005094/mock/`, never posted). There is **no quiz** this week.
> Sections 5.1–5.3 (quiz, Jeopardy, two checkpoints) are kept as the earlier design and are **not run in
> class**; the two checkpoints in `mock-ctf.md` are optional self-study before 5 Jan. Section 5 below
> is the run-sheet to use. Objectives K2 and P1 and sections 8–11 are adjusted accordingly.

---

## 1. Session objectives

By the end of this week a student can:

**Knowledge (K)**
- K1 — Recall, without notes, the one-line core of each of Weeks 1–6 and name the CWE and OWASP 2025 category that goes with it.
- K2 — Say, after the practice midterm, which of the six half-term topics they could not yet answer on paper (the practice paper covers all six weeks, including threat modelling, tooling, cryptography and XSS).
- K3 — Describe the shape of the midterm paper — a single written exam covering all six weeks' topics — well enough to plan revision time against it.

**Skills (P)**
- P1 — Answer a full five-item paper (Basic and Technical parts) unaided, on paper, in 90 minutes. Optionally, at home, redo the Week 4 and Week 6 student-patch fixes from a fresh untouched copy (`mock-ctf.md`).
- P2 — For each checkpoint, give the one-line root cause and fix, and name the CWE — exactly what `mock-ctf.md` asks for and what the midterm paper also rewards.
- P3 — Produce a one-page cheat sheet that is their own compression of the half-term, not a transcription of the slides.
- P4 — Identify, honestly, which topics they cannot yet do unaided, and say so in the debrief.

**Attitude (A)**
- A1 — Work only against the supplied practice copies under [ETHICS.md](../../ETHICS.md) — this holds in a practice checkpoint exactly as it does in a graded one.
- A2 — Treat the checkpoints as calibration rather than performance: an unsolved checkpoint found today is worth more than a solved one copied from a neighbour.
- A3 — Practise writing the same fixes **by hand** as well — the midterm is a paper exam with no computer.

## 2. Key ideas (the through-line)

Weeks 1–6 look like six separate topics and are really one question asked six times: *where does
untrusted data cross a boundary, and what does it get to control on the other side?* In Week 1 the
boundary is drawn on a diagram; in Week 4 the data crosses it into a SQL parser and a shell; in Week 5
into an HTML parser; in Week 6 into an authorisation decision; in Week 3 into a key or a hash; in
Week 2 a tool looks for the crossing on the developer's behalf and misses some of them. The review
week's job is to make that single question retrievable under time pressure, because the exam will
present it in an unfamiliar wrapper. The second job is calibration: students consistently over-rate
what they can reproduce without the worksheet open beside them, and today's two checkpoints are the
cheapest place to discover that.

## 3. Prior knowledge and preparation

- **Students, before class:** review Weeks 1–6 — slides, their own submitted worksheets, and the
  CWE/OWASP list (`labs/week07-review-midterm-prep/README.md`). Bring the machine they use for
  today's checkpoints, and confirm Docker still runs.
- **Instructor, before class — the two checkpoint images.** The checkpoints need only the Week 4 and
  Week 6 images already built in those weeks (`week04-injection-injection-lab:latest`,
  `kosen-swsec-week06:local`) — no live server, no port, and no network access at class time; the
  checkers run entirely in-process (`docker run --network none ...`). If a student's machine lost the
  images, rebuilding is a single `docker compose build` in the real `labs/week04-injection` or
  `labs/week06-authn-authz` folder while online, which `mock-ctf.md` itself says to do if `docker run`
  reports the image missing.
- **Instructor, before class — no Jeopardy board, no portal quiz (changed 2026-12-21).** The class is the practice midterm, so the Jeopardy board and the Week 7 portal quiz assessment are not needed. The Week 7 portal assessment never has to be created.
- **Instructor, before class — paper and answer outline.** Print the 16-page practice paper for every student (plus spares) and prepare the short student answer outline for the self-check (see §5.0).
- **Decision still open:** whether the cheat sheet may be carried into the Week 8 written exam; decide it and announce it in the debrief, because it changes how students build the sheet.
- **Prerequisite state:** the Week 3, 4, 5 and 6 labs have been completed and submitted. A student
  who never stood up the Week 4 or Week 6 target will lose checkpoint time to environment setup.

## 4. Consolidation plan — the six weeks under review

| Wk | Topic | Signature exercise | Must be retrievable cold | Re-tested today by |
|---:|---|---|---|---|
| 1 | Security mindset & threat modelling | Threat model + STRIDE on the sample app | STRIDE letters → property violated; what a trust boundary is; attack surface | Jeopardy (*Threat Modeling*); Quiz 1 Part B |
| 2 | Secure SDLC, tooling & fuzzing | Scanner/secret-finding triage | SAST vs DAST vs SCA vs fuzzing — what each sees, when it runs; true vs false positive | Jeopardy (*Tooling*); Quiz 1 Part A |
| 3 | Cryptography used correctly (and misused) | Legacy-password rehash-on-login (`migrate.py`) | hashing vs encryption vs encoding; why MD5 is wrong for passwords; salts; why ECB leaks | Jeopardy (*Crypto*); Quiz 1 Part B — **no checkpoint today** |
| 4 | Injection & input handling | SQLi + command-injection patch (`student_patch.py`) | data vs code; why a parameterised query wins and escaping does not; `shell=True` → CWE-78 | **Checkpoint 1**; Jeopardy (*Injection*); Quiz 1 Part C |
| 5 | XSS & client-side risks | Encoding + CSRF-token patch | reflected vs stored vs DOM; contextual output encoding; CSP; `HttpOnly`/`SameSite`/`Secure` | Jeopardy (*XSS*) — **no checkpoint today** |
| 6 | Authentication, sessions & access control | JWT verification + ownership patch (`student_patch.py`) | authentication ≠ authorisation; IDOR; `alg:none`; weak HMAC secret; `exp`/`aud` | **Checkpoint 2**; Jeopardy (*Auth & Access*); Quiz 1 Part C |

**Coverage gap to name out loud.** Today's two practice checkpoints are drawn from Weeks 4 and 6
only — the same two weeks whose student-patch shape the former Stations C and D rehearsed directly
(the hands-on practical sitting is cancelled; see §7.2). Weeks 1, 2, 3 and 5 are **not** re-tested by
a checkpoint today; they are carried by Jeopardy and Quiz 1. All six weeks are examined directly in
the single written midterm exam. A student who revises only from today's two checkpoints will walk
into the exam having skipped half of its scope.

## 5. Session run-sheet — 150 min

Timings are `AGENDA.md`'s review-week agenda (*Review weeks 7 and 17*). There is no break.

| Time | Block | What happens |
|---|---|---|
| 0:00–0:10 | **Setup** | Hand out the papers face down, read the exam-day rules (pen only, no notes, phone, computer or AI) |
| 0:10–1:40 | **Practice midterm** | `mock-midterm-paper.pdf`, 5 items × 20 pts, about 15 min per item, silent, closed book |
| 1:40–2:05 | **Self-check** | Students compare their own paper with the answer outline and note where points were lost |
| 2:05–2:25 | **Debrief** | The items most people missed (§6 misconceptions), then midterm logistics (§7.4) |
| 2:25–2:30 | **Hand in** | Collect papers; each student leaves with a personal revision list |

### 5.0 Practice midterm — what the instructor does

- **Before class (tonight):** print one paper per student (16 pages, `mock-midterm-paper.pdf`) plus spares; print or prepare the student answer outline for the self-check. The full instructor key is not handed out.
- **During:** same rules as exam day; walk the room; no help on content. Note how many students were still writing at 90 minutes — this is the first real timing evidence for the written midterm.
- **Self-check:** students mark their own paper against the answer outline; do not collect marks for the course. Ask which items cost the most points.
- **Debrief:** use the most-missed items; this replaces the Jeopardy and checkpoint blocks.

### 5.1 Cumulative review quiz — 0:00–0:30 (superseded 2026-12-21, not run)

| Field | Value |
|---|---|
| Instrument | `quizzes/quiz1.md` — "Quiz 1 — Foundations & Web Security (Weeks 1–6)" |
| Weight | 25 pts, 30 min |
| Blueprint | Part A multiple choice 10 × 1 pt · Part B short answer 3 × 3 pts · Part C spot-the-vulnerability 2 × 3 pts |
| Covers | Threat modeling · SDLC/tooling/fuzzing · Cryptography · Injection · XSS · Auth & access control |
| Conditions | Closed book unless the instructor states otherwise |
| Delivery | `learn.zcr.ai/quiz` — the same portal as the weekly quizzes, individual one-time code given in class. `quiz1.md` is the content reference and paper fallback |
| Where it counts | The 10% weekly-quizzes / participation component |

**Before this session:** confirm the Week 7 assessment exists on the portal — as of this check it
had not yet been created (other weeks' assessments are normally created well ahead of their own
class date, and Week 7's still had time before 15 Dec).

Weeks 7 and 17 deliberately have **no** `quizzes/weekly/weekNN.md` 6-question quiz — the cumulative
quiz *is* this week's retrieval practice.

**Cohort rotation.** `quiz1.md` is a static file reused every cohort, which is a leak risk. Swap two
or three MCQs and/or the Part B/C alternates from the review-quiz item bank into a cohort copy,
keeping the total at 25 pts (10 × 1 + 3 × 3 + 2 × 3).

### 5.2 Security Jeopardy — 0:30–0:50 (superseded 2026-12-21, not run)

- **Categories** — exactly the six in the lab README, one per week under review:
  *Threat Modeling · Tooling · Crypto · Injection · XSS · Auth & Access*.
- **Board** — 6 categories × 5 point values, plus a **Final Jeopardy wager** at the end
  (`slides/week07.md` presenter note). Prepare it before the session; nothing ships in the repo.
- **Fit** — the block is 20 minutes; size the board and the wager to fit that, not the longer round a
  full 6×5 board plus wager would normally want. Prefer fewer squares answered well over rushing the
  whole board.
- **Teams** — run by Houses (non-graded engagement layer, per course specification §7).
- **Rules** — the team picks a square and answers; a wrong answer *loses* the points. Keep it fast.
- **Points** — award them into the CTFd / Houses board if the scoreboard is running; the Awards
  mechanism for non-flag games is documented in `instructor/CTFd-SETUP.md` §6.
- **Purpose** — this is the main retrieval-practice slot for Weeks 1, 2, 3 and 5, which today's
  checkpoints do not reach. Weight the board accordingly rather than filling it with injection
  questions.

### 5.3 Two practice checkpoints — 0:50–2:00 (superseded: optional self-study, see `mock-ctf.md`)

**What it is.** `labs/week07-review-midterm-prep/mock-ctf.md`: students make a fresh, untouched
practice copy of the Week 4 and Week 6 lab folders (`git archive origin/main labs/week04-injection |
tar -x -C ~/practice`, same for `week06-authn-authz`) so their own graded `wk04`/`wk06` work is
untouched, then redo the same two student-patch fixes against that copy. **Nothing is submitted and
nothing is marked** — this is confirmed end-to-end: the untouched copy's checker fails by design, and
a correct patch passes cleanly, with no server, no port and no network access needed at any point.

| Checkpoint | Time | File | Task |
|---|---:|---|---|
| 1 | 35 min | `~/practice/labs/week04-injection/student_patch.py` | Complete `authenticate()` (bound SQL values) and `ping_argv()` (one parsed IPv4 argument list). Check: `docker run --rm --pull never --network none -e PYTHONDONTWRITEBYTECODE=1 -v "$PWD:/exam:ro" -w /exam week04-injection-injection-lab:latest python3 student_checks.py` |
| 2 | 35 min | `~/practice/labs/week06-authn-authz/student_patch.py` | Complete `decode_identity()` (pinned HS256, required sub/aud/exp) and `owns_order()` (server-side ownership). Check: `docker run --rm --pull never --network none -e PYTHONDONTWRITEBYTECODE=1 -v "$PWD:/lab:ro" -w /lab kosen-swsec-week06:local python3 student_checks.py` |

Before either edit, the command prints `FAILED`; after a correct patch, `OK`. For each checkpoint a
student records: the diff, the exact command and result, the root cause (the trust boundary crossed),
one legitimate and one attack control, and one limit — the same shape of evidence the midterm exam
rewards.

**No infrastructure risk today.** Unlike a live-exploit lab, these checkpoints need no target server,
no published port and no network access, so there is no port clash to brief and no image to pre-pull
beyond what Weeks 4 and 6 already built. If a student's image is missing, `mock-ctf.md` itself gives
the one-line fix: rebuild in the real lab folder while online.

**If a checkpoint is solved early.** Point the student at writing the same fix again **on paper**,
without the computer — direct rehearsal for the midterm, which is a closed-book paper exam.

### 5.4 Debrief — 2:05–2:25, Hand in — 2:25–2:30

Run §6's misconception list against the room ("hands up who is shaky on this one") and drill the two
or three that draw the most hands, then give the midterm logistics from §7. Close by collecting or
sighting the one-page cheat sheet, then let students note their own personal revision list in the
final 5 minutes.

## 6. Common misconceptions to re-test

The first four are the ones `slides/week07.md` names as the recurring point-losers. The rest are
drawn from the specific corrections carried in the Weeks 1–6 worksheets — every one of them exists
because the naive version was wrong under reproduction.

| # | Misconception | Where it comes from | How to re-test it today |
|---|---|---|---|
| 1 | Encoding, encryption and hashing are interchangeable | `slides/week07.md`; Week 3 lecture Q1 | Jeopardy *Crypto*; Quiz 1 Part B |
| 2 | "The input was validated, so it's safe" — validation substitutes for parameterisation | `slides/week07.md`; Week 4 lecture Q3 | Ask for the fix line, not just the payload, on Checkpoint 1 |
| 3 | Authentication implies authorisation | `slides/week07.md`; Week 6 lecture Q1 — `get_order` *calls* `current_user()` and then ignores the result (`vulnerable_app.py`) | Checkpoint 2, then "which line is missing?" |
| 4 | Client-side checks are a control | `slides/week07.md` | Jeopardy *Auth & Access* |
| 5 | `' OR '1'='1` alone bypasses the login | Week 4 worksheet Task 1 — the trailing `--` is required: without it SQL binds `AND` tighter than `OR`, so `... OR '1'='1' AND password='x'` matches no row | Have them state, from the resulting SQL, why the comment is load-bearing |
| 6 | The `<img>` XSS vector is the *shorter* payload | Week 5 worksheet Task 1 — `<img src=x onerror=alert(1)>` is actually longer than `<script>alert(1)</script>`; it earns its place when `<script>` specifically is filtered, not on length | Jeopardy *XSS*: "why would you ever reach for `onerror`?" |
| 7 | A CSRF token check and cookie hardening are the same fix | Week 5 worksheet Task 4 — the fixed app's CSRF defense is the server-checked token, not `SameSite`/`HttpOnly` alone; ports 8080/8081 are same-site, so `SameSite` does not by itself block the forged cross-origin POST | Jeopardy *XSS*: "why does the token matter even with the cookie hardened?" |
| 8 | An accepted upload is remote code execution | Week 4 worksheet Task 4 — `UPLOAD_DIR` is not web-served in this lab, so the honest answer is *the missing control*, not a claimed RCE | Ask what two properties the directory and filename would both need |
| 9 | Pinning the JWT algorithm alone secures the token | Week 6 lecture Q4 — the hardcoded HMAC secret `"secret"` is exploitable with `alg` pinned; the fix needs a strong random secret plus required `exp`/`aud` | Checkpoint 2 — make them explain the weak-secret path, not just `alg:none` |
| 10 | Scanner-clean means bug-free | Week 2 worksheet — a scanner exiting with a tool error is an incomplete check, not zero findings | Jeopardy *Tooling* |

## 7. Exam preparation

### 7.1 Midterm Exam — written only, 90-minute slot, 20% of the course

**Updated 2026-12-13: the separate Week 9 individual practical sitting is cancelled.** The midterm
is now a single written, closed-book paper exam: **Tuesday 5 January 2027, 14:00–15:30** (90
minutes, the official academic-calendar slot), worth **20% of the course** (previously 8% written +
12% practical — the practical's 12% moves into this written exam). Scope: Weeks 1–6 — threat
modeling, tooling, application crypto misuse/migration, injection, XSS, and
authentication/authorization — unchanged from the old written paper's scope, which already covered
all six weeks. Bring a student ID card and a pen; no notes, phone, calculator, computer or AI. The
real paper is handed out on the day. **Format (fixed 2026-12-15):** 5 written items × 20 points,
one per topic area (Weeks 1–2, 3, 4, 5, 6), answers written on the paper in English or Thai — see
the format guide and sample item in `labs/week08-midterm-written/exam.md`.

### 7.2 Cancelled — Week 9 individual practical

The four-station hands-on paper practical described below is **cancelled** (owner decision,
2026-12-13); its topics are assessed in the single written exam in §7.1 instead, not as separate
hands-on stations. Kept here for reference only — this content no longer runs:

| Station | Topic | Minutes |
|---|---|---:|
| A | Threat model and scanner triage (Weeks 1–2, plus the Week 6 ownership idea) | 35 |
| B | Moving old password records to Argon2id (Week 3) | 35 |
| C | Parameterized SQL / safe argv (Week 4) | 30 |
| D | Login token verification and object ownership (Week 6) | 30 |

(Previously: students got printed code, scanner results and test output, and wrote their analysis,
fix as code, and test results by hand. Week 5 was not on the practical.)

### 7.3 What today's checkpoints do *not* cover — say this explicitly

Today's two checkpoints map directly onto the former Stations **C** and **D** only — the same two
functions, the same shape of evidence. They do **not** touch the former Stations A or B at all.

| | Today's checkpoints | Full midterm scope |
|---|---|---|
| Topics covered | C (W4), D (W6) only | A (W1–2), B (W3), C (W4), D (W6) — all four, now all written |
| Medium | Computer, real Docker checker | Written paper, closed book, no computer |
| Targets | Your own practice copy, local Docker | The exam paper itself |
| Working | Individual | Individual |
| Hints | None — same as the exam | None |
| Stakes | Ungraded, practice | 20% of the course |

Anyone who finishes both checkpoints early should revise Weeks 1, 2 and 3 for the former Stations A
and B's topics, which nothing today rehearses directly.

### 7.4 Logistics to read out in the debrief

`slides/week07.md`'s closing note asks for the exam logistics to be stated in this session:

- Midterm Exam (written only) — Tuesday 5 January 2027, 14:00–15:30, usual classroom. No separate
  practical sitting.
- What to bring: student ID card, a pen (blue or black). No computer, phone, notes, calculator or AI.
- Whether the cheat sheet is admitted to the midterm exam: the instructor's decision, announced
  today.

### 7.5 Deliverable — the one-page cheat sheet

Each student submits their own one-page cheat sheet. Building it *is* the studying — the compression
is the learning, which is why it must not be a shared file. Whether it may be carried into the
midterm exam is the instructor's decision, announced today so students build the right artefact.

## 8. Assessment for this week

| Instrument | Evidence | Outcome | Weight |
|---|---|---|---|
| Practice midterm (5 × 20 pts) | The paper, self-marked against the answer outline | K1, K2, P1 | **Ungraded** — practice only, not marked for the course |
| Optional lab checkpoints (`mock-ctf.md`) | Diff + command + result, at home | P1, P2 | **Ungraded** — optional self-study |
| One-page cheat sheet | The sheet | P3 | Not separately marked — a study aid |
| Debrief self-assessment | Named weak areas | P4, A2 | Formative — feeds the instructor's midterm support list |

There is **no worksheet** for Week 7: the lab folder holds `README.md` and `mock-ctf.md` only, and
the week carries none of the 12 graded worksheets. The graded midterm follows (single written exam,
Tue 5 Jan 2027, 20% of the course mark, course specification §4).

## 9. Materials

- Lab: `labs/week07-review-midterm-prep/` — `README.md`, `mock-ctf.md`
- Practice paper: `instructor/exams/kosen-02005094/mock/mock-midterm-paper.pdf` (instructor-only; print for the class) · no quiz this week
- Slides: `slides/week07.md`
- Checkpoint targets: `labs/week04-injection` and `labs/week06-authn-authz` only (their already-built
  images: `week04-injection-injection-lab:latest`, `kosen-swsec-week06:local`)
- What comes next: `labs/week08-midterm-written/` (the single midterm exam) — `labs/week09-midterm-practical/`
  is cancelled, kept only for reference
- Instructor-only (git-ignored): `instructor/CTFd-SETUP.md` (scoreboard, Houses, Awards),
  the item banks under `instructor/exams/` and `instructor/quizzes/`, and the formative key
  `instructor/exams/kosen-02005094/week07-review-key.md`
- Submission channels: [SUBMISSION.md](../../SUBMISSION.md) · Rules of engagement:
  [ETHICS.md](../../ETHICS.md)

## 10. Risks and contingencies

| Risk | Mitigation |
|---|---|
| **The practice paper is not printed in time or in enough copies** | Print tonight, with spares; the PDF is 16 pages. Without printing the block cannot run on paper |
| **Students ask for the key.** The full instructor key contains the marking rules for the real style of paper | Hand out only the short student answer outline for the self-check; never the full key |
| **90 minutes may be too short or too long.** The paper has never been timed with students | Record how many were still writing at 90 minutes; this is useful evidence for the real exam, not a failure of today |
| **Students copy or keep the paper and share it.** It is practice material with different items from the real exam | Collect all papers at the end; the real exam uses different items |

## 11. Post-teaching reflection

*Complete after the session — this also feeds the course's engagement data.*

- Attendance / completion: ⬚
- Time actually taken per block (vs. plan): ⬚
- Did the practice midterm fit 90 minutes? How many students were still writing at the end? Which items cost the most time? ⬚
- Where the class got stuck, and what unblocked them: ⬚
- Did the self-check and debrief fit their 45 minutes? ⬚
- Misconceptions from §6 that actually surfaced in the debrief (and any new ones): ⬚
- Anything to change before this week runs again: ⬚
