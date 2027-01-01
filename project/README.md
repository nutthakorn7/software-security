# Term Project — Secure Build

**Teams of 2–3 (nested in your House). 15% of the final grade.**

Take a small web/API application (provided starter, or your own with instructor approval), assess it like an attacker, fix it like a defender, and harden its build/release pipeline.

**Default target:** [`starter-app/`](starter-app/README.md) — *NoteVault*, an intentionally weak note-sharing app spanning the course's vulnerability classes. `cd project/starter-app && export TEAM_ID=<your-team-name> && docker compose up` — set `TEAM_ID` before your first build (see the starter-app README; every team gets the same codebase, so this seeds a per-team traceable marker).

## Deliverables

1. **Threat model** — data-flow diagram + STRIDE analysis identifying trust boundaries and the top risks.
2. **Vulnerability report** — each finding mapped to **CWE** and the relevant **OWASP Top 10:2025** (or API / LLM Top 10) category, with severity, reproduction steps, and impact.
3. **Remediated code** — the fixes, in a branch with clear commits referencing each finding.
4. **Supply-chain hardening** — generate an **SBOM** (CycloneDX) and **sign the release artifact** with Cosign.
5. **Security CI pipeline** — a GitHub Actions workflow running SAST + SCA + secret scanning that fails on high-severity findings.
6. **Demo** — attack → root cause → fix: a **short live walkthrough** at the **Week 16** capstone studio (WIP, ungraded); the **final demo** is a **recorded video walkthrough of at most 5 minutes**, shared as an **unlisted YouTube or Google Drive link in the report** (viewable by anyone with the link) and due **with the report**; it is graded asynchronously on this rubric. There is **no per-team live slot**: the instructor may call any team for a short live Q&A on its own work (e.g. *"why this fix and not X?"*) — a viva spot-check that the team genuinely did the work, same spirit as the AIR-Sec viva spot-checks used elsewhere in the course.

## Suggested timeline

| Milestone | Due |
|---|---|
| Team + target chosen | Week 4 |
| Threat model submitted | Week 7 |
| Vulnerability report (draft) | Week 11 |
| Remediation + SBOM + signed artifact | Week 14 |
| Capstone studio — WIP demo & peer review | Week 16 |
| Final report + demo video link (graded) | **Sunday 28 February 2027, 23:59** on learn.zcr.ai/submit |

## Rubric (100 pts)

| Criterion | Pts |
|---|---|
| Threat model quality & completeness | 20 |
| Vulnerability findings (correctness, CWE/OWASP mapping, depth) | 25 |
| Remediation quality (correct, minimal, well-explained) | 25 |
| Supply-chain hardening (SBOM + signing + provenance) | 15 |
| CI pipeline (works, fails build appropriately) | 10 |
| Presentation & report clarity | 5 |

**Due:** Sunday 28 February 2027, 23:59 (Thai time), on learn.zcr.ai/submit: one report PDF per team, with the code commit link and the unlisted video link inside. **Late:** −10% per started day; 0 after 10 days.

## Sign your release

Sign one thing: the image, or the file that you release. Both use Cosign
([how to install it](https://docs.sigstore.dev/cosign/system_config/installation/)).

- **A file:** make a key pair with `cosign generate-key-pair`
  ([guide](https://docs.sigstore.dev/cosign/key_management/signing_with_self-managed_keys/)), sign with `cosign sign-blob`
  ([guide](https://docs.sigstore.dev/cosign/signing/signing_with_blobs/)), and check with `cosign verify-blob`
  ([guide](https://docs.sigstore.dev/cosign/verifying/verify/)). Keep the signature bundle file together with your release.
- **An image in a registry:** [`sign.sh`](https://github.com/nutthakorn7/software-security/blob/main/labs/week12-supply-chain/sign.sh) from Week 12 shows the steps. It uses a
  temporary registry on your machine and deletes it at the end, so push your own image to a real registry first.
  It signs with a browser login, and your email address is then visible in a public log. In your own check, use
  `--certificate-identity` and `--certificate-oidc-issuer` with your own values, not the `.*` versions: `.*`
  accepts a signature from anybody.
- Never commit `cosign.key`. Commit `cosign.pub`, so that others can check your signature.
- In the report, show the check that says yes, and the same check saying no for a changed file or an unsigned image.

## CI in your repository

Copy the Week 15 template [`security-ci.yml`](https://github.com/nutthakorn7/software-security/blob/main/labs/week15-devsecops-pipeline/security-ci.yml) to
`.github/workflows/security-ci.yml` at the top of your repository. It runs on a push or a pull request to
`main`, and it scans the **whole** repository. Before you use it:

- **Your project is inside a fork of the course repository?** The scan then also reads every weekly lab,
  and those are vulnerable on purpose, so the run stays red. Keep the project in a repository of its own.
- **Your repository is private?** The four "Upload ... SARIF" steps fail without a paid GitHub
  feature. Delete those four steps and keep the "Gate" steps. Give the instructor access to the repository.
- **Semgrep is red because of the workflow file or `host="0.0.0.0"`?** It flags `uses: ...@v4` and `@v3`.
  Replace each tag with its commit SHA. Task 3 in the [Week 15 worksheet](https://learn.zcr.ai/learn/software-security-kosen/week15-devsecops-pipeline/worksheet)
  shows what to do for both problems.
- **Red because of a secret?** Gitleaks reads the full history, so a secret that you committed once is
  found even after you delete it from the file. Change the secret first, so that the old value no longer
  works. Then ask the instructor before you add the finding to `.gitleaksignore`, and explain it in the report.

## Peer-contribution evaluation (individual fairness)

There are two graded team assessments: this project (15%) and the
[Week 19 final team practical](../labs/week19-final-ctf-capstone/README.md) (15%), which you
sit in the same team. In the Week 19 exam, every member must be able to explain any station if
the instructor asks. For the project, each member's mark is adjusted for actual contribution:
- By **Sunday 28 February 2027, 23:59**, **each member privately rates every teammate** (including
  themselves) in the teammate form: *Full / Most / Some / Little*, with a short reason. The form
  link is in the Classroom Project post.
- The team mark is **scaled per member** by the average of the teammates' ratings: Full 1.0,
  Most 0.9, Some 0.85, Little 0.8. Your own rating is only a check. A member who clearly did much
  more than a fair share can get 1.1. If the evidence does not match a rating, the instructor sets
  the level from the evidence. The instructor talks privately with a member before that member's
  mark goes down.
- Per-student lab flags + each member's own commit history (see Academic Integrity) corroborate
  who did what. A "single paste-everything" contribution is a red flag.

This protects diligent students and removes the "carry a free-rider" problem. It is also why
each team assessment is kept to 15% while most of the course is graded individually.

## Team-to-team integrity

Every team gets the **same default target** (NoteVault), so it's fair to ask how copying between
teams is prevented — three layers, all cheap since they reuse mechanisms already in the course:
1. **Per-team traceable marker** — `TEAM_ID` seeds a value into your own build's data (see
   [`starter-app/README.md`](starter-app/README.md)); a report or dump that carries another
   team's marker is a direct tell.
2. **Similarity checking** — team repos and reports are run through the same MOSS/JPlag pass used
   on weekly labs (see `instructor/anti-cheating.md`).
3. **Live viva spot-check** — the instructor may call any team for a short live Q&A on its own work (see the Demo deliverable above).

Two teams independently fixing the same bug the "obviously correct" way will naturally look
similar — that's expected, not a red flag. These layers target verbatim copying, not convergent
correct fixes.

## Report

Write up the project using the fill-in [REPORT-TEMPLATE.md](REPORT-TEMPLATE.md) — it maps section-by-section to the rubric above and includes an AI-tool usage disclosure.

All work stays within the [ethics policy](../ETHICS.md).
