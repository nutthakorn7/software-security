---
marp: true
theme: default
paginate: true
header: "Software Security · Week 6"
style: |
  section.pic { padding: 58px 36px 12px; }
  section.pic h2 { font-size: 30px; margin: 0 0 4px; }
  section.pic img { height: 565px; width: auto; }
  section.fit22 { font-size: 22px; }
  section.fit22 td, section.fit22 th { padding: 5px 10px; }
  section.fit20 { font-size: 20px; }
  section.fit20 td, section.fit20 th { padding: 2px 10px; }
  section.fit20 code { font-size: 0.85em; }
---

# Week 6
## Authentication, Sessions & Access Control
Software Security 2 · Nutthakorn Chalaemwongwan · Shinya Oyama

<!-- Hook: change /orders/1 to /2 and read a stranger's data — promise that demo. The #1 web risk in 2025 is Broken Access Control, and it's mostly missing one check. ~2 min. -->

---

## Today

**KOSEN class: 150 minutes.** Quiz/review 10 + brief/demo 15 + practical 100 + debrief 20 + capture 5. Full slide explanations are preparation/reference.

**Worksheet:** common practical 60 + assigned 40. **This week: odd student IDs do Conventional (Part 2 + Part 4), even student IDs do AIR-Sec (Audit 20 / EiPE 10 / Prompt 10); the mapping swaps every week.** Each totals 100. Your instructor may ask you to show or repeat a step. Extensions add no graded points.


- Authn vs authz
- JWT from zero → pitfalls → the fix (Part A)
- OAuth2 / OIDC at a glance
- IDOR from zero → test it → fix it (Part B)
- 🎮 Game: **IDOR Treasure Hunt + JWT Forgery**

<!-- Roadmap, 1 min. This is the last teaching week before review/midterm. Lab = exploit IDOR + forge a JWT, then implement object ownership and proper token verification. -->

---

## Recap — Week 5

- XSS steals sessions → today we manage them
- Client-side trust is limited — enforce on the server

<!-- 1-min bridge. XSS could steal a session token; today: what IS that token, and how do we stop theft + misuse? Theme of the week: enforce on the server, every request. -->

---

## Authn vs Authz

- **Authentication** — *who are you?* (login, MFA)
- **Authorization** — *what are you allowed to do?*
- Most breaches today are **authz** failures
- Maps to **A01 Broken Access Control**, **A07 Authentication Failures**

<!-- The distinction students most often blur — make them repeat it. Authn = identity; authz = permission. A01 is #1 in OWASP 2025 precisely because authz checks get forgotten. Ask for an example of each failing. ~5 min. -->

---

## Sessions

- Server issues a session token after login
- Classic pattern: stored in a cookie (`HttpOnly`, `Secure`, `SameSite`)
- Risks: fixation, predictable IDs, **no expiry**, no logout invalidation
- **Today's lab is 100% JWT bearer-token — no cookies at all.** Of these four risks, only "no expiry" is what you'll actually exercise (the fix adds a 15-min `exp` claim); fixation/predictable-ID/logout-invalidation are cookie-session concepts, general knowledge, not tested here

<!-- Connect cookie flags to W5: HttpOnly stops XSS theft, SameSite restricts cross-site cookie attachment; a server-side authorization/CSRF check is still needed, Secure forces HTTPS. Be upfront that this lab doesn't touch cookies — don't let students expect a cookie-based task today. Explain session fixation briefly (attacker sets the id before login) as general knowledge. ~5 min. -->

---

## Part A — JWT from zero

```text
login  →  token  →  3 parts  →  signature  →  server checks  →  attacks  →  fix
```

- Each step is **one picture**. Read them in order, like a story.
- Every token, status code and response is **real**: captured from today's lab app.
- Already know JWT? Jump to **A6 (attacks)**.

<!-- Part A map, ~1 min. Foundation pages A1-A5 are the groundwork the owner asked for after the Week 6 class on 15 Dec 2026: students met alg:none and weak secrets before they had seen what a JWT is. All values were captured from the lab apps (Flask 3.1.2 / PyJWT 2.15.1, run locally on 2026-12-16); see the capture files in instructor/research/w6-foundation-slides-20261216/. In class: A1, A2, A5 are the core (about 12 min); A3 and A4 are reference and a short hands-on. -->

---

<!-- _class: pic -->

## A1 · The login flow

![Seven steps: the browser logs in with POST /login, the server checks the password and signs {sub: alice} with its secret, returns the token, the browser keeps it and sends it as Authorization: Bearer on every later request, and the server verifies the signature and reads sub = alice. The server stores nothing between requests; the token is the memory, so it must be impossible to forge.](img/jwt-login-flow.svg)

<!-- A1, ~4 min. Walk the arrows top to bottom. Key idea: there is NO session table on the server. The token carries the identity, and the only thing that makes it trustworthy is the signature. Everything that follows (alg:none, weak secret, exp, aud) is a way to break that one promise. Values: POST /login with alice/alicepw returns 200 and a token; GET /api/orders/1 returns 200 {item: Laptop, owner: alice, total: 1200}. -->

---

<!-- _class: pic -->

## A2 · A token has three parts

![A real token from the lab split into header, payload and signature. The header and payload are base64url encoded JSON that anyone can decode; the signature is 32 bytes of HMAC-SHA256 made with the secret.](img/jwt-anatomy.svg)

<!-- A2, ~4 min. The token is the real vulnerable-app token for alice, shown as its three parts (header . payload . signature): eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9 . eyJzdWIiOiJhbGljZSJ9 . c3brGQkxoiCgrl5LGiV0go9qgN0MtrdnDBCCfJ45f_Q. Header decodes to {"alg":"HS256","typ":"JWT"}, payload to {"sub":"alice"}. The signature is 32 bytes (hex 7376eb190931a220a0ae5e4b1a2574828f6a80dd0cb6b7670c10827c9e397ff4). Stress: base64url is NOT encryption. Never put secrets in the payload. -->

---

## A3 · Decode it yourself (one line)

```bash
python3 -c "import base64;print(base64.urlsafe_b64decode('eyJzdWIiOiJhbGljZSJ9').decode())"
```

```text
{"sub":"alice"}
```

- Same one-liner for the header → `{"alg":"HS256","typ":"JWT"}`
- Python complains about padding? Add `=` until the length is a multiple of 4
- Burp **Decoder** does the same in two clicks

> Reading a token is **not** trusting it. Trust comes only from the signature check (A5).

<!-- A3, ~3 min, optional hands-on: students paste the payload part of their own token from the lab login. The output shown was produced by exactly this command. The padding note is general base64 knowledge; the two parts shown here happen to need none (36 and 20 characters). -->

---

## A4 · The claims you will meet

<!-- _class: fit22 -->

| Claim | Means | In the lab | The server must |
|---|---|---|---|
| `sub` | **sub**ject: who the token is about | `"alice"` | use it as the user name, **only after** the signature is verified |
| `exp` | **exp**iry time (Unix seconds) | `1797392829` = Wed 16 Dec 2026 03:47:09 UTC (login + 15 min) | reject the token once the time has passed |
| `aud` | **aud**ience: which app the token is for | `"week06-lab"` (fixed app only) | reject a token made for another app |

- The **vulnerable** app issues `{"sub":"alice"}` only: no `exp`, no `aud`
- Others you will see in real systems: `iss` (issuer), `iat` (issued at), `nbf` (not before)

<!-- A4, ~3 min. Registered claim names come from RFC 7519. The exp value is real: the fixed app's login returned exp=1797392829 which is Wed 16 Dec 2026 03:47:09 UTC, i.e. login time plus 15 minutes. Accuracy note for Q&A: PyJWT does check exp when a token carries one, so the vulnerable app would refuse a token whose exp is in the past; the weakness is that it never issues exp and never requires it, so its tokens never expire. -->

---

<!-- _class: pic -->

## A5 · How the signature works

![At login the server runs HMAC-SHA256 over header.payload with its secret to make the signature. On every request it runs HMAC-SHA256 again and compares. If an attacker edits the payload to sub bob and keeps the old signature, the recomputed value differs and the server answers 401.](img/jwt-signature.svg)

<!-- A5, ~5 min. Real result: with alice's token, replacing the payload with {"sub":"bob"} but keeping alice's signature gave 401 invalid token (Flask 3.1.2 / PyJWT 2.15.1, run locally on 2026-12-16). Recomputing HMAC-SHA256('secret', header.payload) in Python reproduces alice's signature exactly (checked: equal = True). Punch line: to make a valid token for bob the attacker needs the secret. Everything in A6-A7 is about getting around that. -->

---

## JWT pitfalls

- `alg: none` accepted → forge any token
- Weak/guessable HMAC secret → re-sign
- Not checking `exp` / `aud` / signature at all
- Sensitive data in payload (it's only base64!)

```sim
jwt-forge
```

<!-- The sim IS the "decode a JWT live" demo — edit the payload, watch base64url decode instantly (not encrypted), then flip alg to none and watch a server that trusts the header accept it. Emphasize: never put secrets in the payload. This is the JWT Forgery game, live. ~7 min. -->

---

<!-- _class: pic -->

## A6 · Attack 1: alg:none

![The attacker writes a header with alg none, a payload with sub bob and no signature. The vulnerable server skips verification when alg is none and returns bob's order with the flag; the fixed server only allows HS256 and answers 401.](img/jwt-attack-none.svg)

<!-- A6, ~4 min. Real values: forged token (header . payload . empty signature) eyJhbGciOiJub25lIiwidHlwIjoiSldUIn0 . eyJzdWIiOiJib2IifQ .  sent to /api/orders/2 on the vulnerable app returned 200 with bob's order; the same token on the fixed app returned 401. On /api/admin a forged sub=admin none token returned 200 and the JWT flag on the vulnerable app; the fixed app returned 401. Say it plainly: the server read the attacker's own header and obeyed it. -->

---

<!-- _class: pic -->

## A7 · Attack 2: a weak secret

![The attacker guesses the HMAC secret offline from a word list; secret matches on guess 6. With the secret they sign any payload, so the vulnerable server accepts sub bob with 200. The fixed server uses a random 32-byte secret and answers 401.](img/jwt-attack-weak-secret.svg)

<!-- A7, ~5 min. Measured here: the secret 'secret' was found on guess 6 of a word list; plain Python on one core did about 985,507 guesses per second. No request ever reaches the server, so rate limiting and logs cannot help. Forged weak-secret token for bob returned 200 on the vulnerable app and 401 on the fixed app. The fixed app reads JWT_SECRET from the environment, or generates 32 random bytes (64 hex characters). -->

---

## A8 · exp and aud: limit the damage

Real answers from the **fixed** server for one real user (alice, order 1):

| Token sent | Answer |
|---|---|
| signed correctly, `aud` = `week06-lab`, `exp` in 15 min | **200** |
| signed correctly, `exp` one minute ago | **401** invalid token |
| signed correctly, `aud` = `some-other-app` | **401** invalid token |
| signed correctly, no `exp` at all | **401** invalid token |

- `exp` — a stolen token stops working on its own after 15 minutes
- `aud` — a token issued for one app is useless in another
- The **vulnerable** app's tokens never expire

<!-- A8, ~3 min. Real results from the fixed app run with a known secret so valid, expired, wrong-aud and no-exp tokens could be built (Flask 3.1.2 / PyJWT 2.15.1, run locally on 2026-12-16). exp and aud do not stop forgery (the signature does); they limit how long and where a stolen or leaked token works. -->

---

## The fix: verify the signature — one check, every endpoint

```python
# vulnerable: 'none' allowed + weak secret -> any forged token passes
if alg == "none": jwt.decode(token, options={"verify_signature": False})
SECRET = "secret"

# fixed: pin the algorithm, strong secret, require sub + exp + aud
jwt.decode(token, SECRET, algorithms=["HS256"],
           audience=AUD, options={"require": ["sub", "exp", "aud"]})
```

- base64url is **encoding, not a seal** — only the signature check stops forgery
- Pin `algorithms=["HS256"]` (never `"none"`) + a strong random secret from env
- Fix it in **one place** (`current_user`) → every endpoint is covered at once

<!-- Parallel to Wk4's parameterize slide. The break was never that the payload is readable (base64url always is) — it's that the server trusted a token whose signature it didn't properly check. alg:none says 'no signature' and a vulnerable server obeys; a weak secret ('secret') lets anyone RE-sign. Both defeat the ONE thing that matters: does the signature verify under a key only we hold? Fix: pin HS256 so 'none' is rejected, use a strong random secret from the environment, and require exp+aud so a stray token can't be replayed. Punch line, and the analog of 'parameterize once': this fix lives in current_user(), so the moment you fix it, /api/orders AND /api/admin are both protected — there is no per-endpoint patch to forget. Never put secrets in the payload. ~6 min. -->

---

<!-- _class: pic -->

## A9 · What the fixed server checks every time

![The fixed server checks the algorithm is allowed, the signature matches, sub exp and aud are present, exp is in the future and aud is our app. Any failure is a 401. After Gate 1 passes, Gate 2 asks whether the order belongs to the user: if not, 403.](img/jwt-server-checks.svg)

<!-- A9, ~4 min. This is the fixed current_user() from solution_app.py drawn as a flow: jwt.decode(token, SECRET, algorithms=['HS256'], audience=AUD, options={'require': ['sub','exp','aud']}). Every red exit is a real 401 the students will see in student_checks.py. Gate 2 is the ownership check, covered next in Part B. One check in one place covers every endpoint. -->

---

<!-- _class: fit20 -->

## A10 · One shared secret, many services

The lab app and a clubs app share **one** HS256 secret. The clubs app is broken into and its copy leaks. Real checks (PyJWT 2.15.1, run locally 2026-12-21):

| Setup | Attacker has | Forged token (sub alice, right `aud`, valid `exp`) |
|---|---|---|
| One shared secret | the clubs app's copy | **accepted** |
| A separate secret per service | that one secret | **401** invalid signature |
| RS256: one issuer signs, services hold the public key | the public key | **401** (cannot sign) |

- HS256 is **symmetric**: whoever can verify a token can also **sign** one
- `aud` and `exp` do not help: the attacker writes them too
- Fix by design: a **separate secret per service**, or **asymmetric signing** (RS256 / EdDSA)
- Pin the algorithm on the verifier (`algorithms=["RS256"]`)

<!-- A10, ~3 min. Real results, run locally on 2026-12-21 with PyJWT 2.15.1 and cryptography: with a shared HS256 secret a token forged by the holder of the leaked copy (sub alice, aud of the target app, exp in 15 minutes) is accepted; with a different secret per service the same forged token gets InvalidSignatureError; with RS256 and a public key on the verifier a token signed with the attacker's own RSA key gets InvalidSignatureError, and PyJWT even refuses to build an HS256 token from the public key text (InvalidKeyError). Bridge from A8: exp and aud limit where a stolen token works, but they cannot stop someone who holds the signing key. This closes the gap behind midterm item 5b (leaked shared secret, design change). Keep the example neutral: do not reuse the exam's service names. -->

---

## JWT forgery in one picture

![A JWT is header.payload.signature in base64url: the header and payload are readable and editable by anyone, only the signature is a seal. Two forgeries: alg:none sets an empty signature and a vulnerable server skips the check and accepts sub:admin; a weak secret lets the attacker re-sign sub:admin so the signature verifies. The fix pins algorithms to HS256, uses a strong secret, and requires exp and aud, so both forged tokens return 401 — and because the check lives in current_user it covers every endpoint at once.](img/jwt-signed-not-sealed.svg)

<!-- Consolidation slide — leave it up during the JWT Forgery lab. It shows the whole story: the payload is always readable (blue), so the bug is never 'they saw the data' — it's a signature that wasn't verified. Point at the orange empty signature (alg:none) and the orange HMAC(secret) (weak key), then the blue fix line: pin HS256, strong secret, require exp+aud. Same story the jwt-forge sim animates live. Land the punch line: signed, not sealed. ~3 min. -->

---

## OAuth2 / OIDC (high level)

- Delegated access via tokens — don't share passwords
- OIDC adds identity (ID token) on top of OAuth2
- Common bugs: open redirect, missing state, token leakage

<!-- Keep high-level (full OAuth is its own course). Key idea: "Login with Google" = delegation, you never give the app your Google password. The `state` parameter prevents CSRF on the callback. ~4 min. -->

---

## Part B — IDOR from zero

```text
object IDs  →  one request, two gates  →  how to test  →  why random IDs fail  →  fix
```

- **IDOR** = **I**nsecure **D**irect **O**bject **R**eference (CWE-639)
- The user changes one value and gets **someone else's** data
- Nothing is forged and nothing is "hacked": the server just never asked
- Every result below was captured from the lab app

<!-- Part B map, ~1 min. CWE-639 is titled 'Authorization Bypass Through User-Controlled Key'. Keep the framing: IDOR is the cleanest example of A01 Broken Access Control. In class: B1, B2 and B3 are the core (about 12 min); B4 is a short discussion. -->

---

## B1 · Where object IDs hide

<!-- _class: fit20 -->

| Where | Example |
|---|---|
| URL path | `GET /api/orders/2` |
| Query string | `GET /api/orders?id=2` |
| JSON body | `{"order_id": 2}` |
| Header or cookie | `X-Account-Id: 17` |
| Hidden form field | `<input type="hidden" name="uid" value="17">` |
| File name | `/download?file=invoice-2.pdf` |

**The question to ask every time:** if I change this value to someone else's, what does the server do?

- It is not only **reading** (`GET`): changing or deleting someone else's object (`PUT`, `DELETE`) is the same bug
- Hiding the link in the page is not a control: the attacker talks to the API directly

<!-- B1, ~3 min. Generic examples of where a client-controlled key appears; only /api/orders/<id> exists in the lab. Ask students to find other places in apps they use. -->

---

<!-- _class: pic -->

## B2 · IDOR step by step

![alice logs in, reads her own order 1, then changes only the number to order 2 with the same genuine token. The server checks the token but never asks whether order 2 is alice's, so the vulnerable app returns bob's order and the flag. The fixed app compares owner and user and answers 403.](img/idor-flow.svg)

<!-- B2, ~4 min. Real responses (Flask 3.1.2 / PyJWT 2.15.1, run locally on 2026-12-16): GET /api/orders/1 -> 200 {"item": "Laptop", "owner": "alice", "total": 1200}; GET /api/orders/2 with the same token -> 200 {"item": "Phone", "note": "FLAG{idor_demo}", "owner": "bob", "total": 800}; fixed app -> 403. This is the IDOR Treasure Hunt the lab asks for. Emphasize: alice's token is genuine, so this is an authorization failure, not an authentication one. -->

---

## IDOR & broken access control

```text
GET /api/orders/1   → your order
GET /api/orders/2   → someone else's  😱
```

- Object reference with no ownership check
- Vertical (become admin) vs horizontal (other users)

<!-- The worked example — this is the IDOR Treasure Hunt. The server authenticated you but never checked the object BELONGS to you. Horizontal = peer data; vertical = privilege escalation. ~6 min. -->

---

## B3 · How to test for IDOR

<!-- _class: fit20 -->

1. Use **two accounts** (alice and bob). Log in as alice
2. Do an action on **her** object, then repeat the request with **bob's** object ID
3. Read the status code **and** the body

| Request (alice's token unless noted) | Vulnerable app | Fixed app |
|---|---|---|
| `GET /api/orders/1` (hers) | 200 | 200 |
| `GET /api/orders/2` (bob's) | **200** ← bug | 403 forbidden |
| `GET /api/orders/3` (does not exist) | 404 | 404 |
| `GET /api/admin` | 403 | 403 |
| order 2 with a forged `alg:none` token | **200** ← bug | 401 |
| `/api/admin` with a forged `sub=admin` token | **200** ← bug | 401 |

**Read it like this:** 200 on someone else's object = IDOR · 403 = the server checked · 401 = the token itself was refused

<!-- B3, ~4 min. Every cell is a real response from the two lab apps (Flask 3.1.2 / PyJWT 2.15.1, run locally on 2026-12-16). The 404 row shows the server separates 'no such order' from 'not yours'; some teams return 404 for other users' objects to hide that the id exists, both are acceptable as long as no data leaks. The fixed app's /api/admin returns 403 for alice because she is not admin. -->

---

## B4 · Random IDs do not fix IDOR

- Switching `1, 2, 3` to random IDs (UUIDs) makes guessing **slower**, not impossible
- IDs leak: links in e-mail, logs, browser history, screenshots, list endpoints
- If the server never checks the owner, **whoever has the ID has the data**
- An ID is a **label**, not a password

> The fix is the ownership check, on **every** object access, **deny by default**.

```python
if order["owner"] != user:
    return jsonify(error="forbidden"), 403
```

<!-- B4, ~3 min, discussion: ask 'if the order id were a 128-bit random value, is the bug gone?' Answer: no, only harder to find; a leaked link still works. This is the same lesson as 'unguessable is not authorized'. The code is the one-line fix from solution_app.py. -->

---

## The fix: check ownership — a valid token is not permission

```python
# vulnerable: authenticated, but the result is thrown away -> no Gate 2
def get_order(oid):
    current_user()                 # WHO you are...
    return jsonify(ORDERS[oid])    # ...but never 'may you see THIS?'

# fixed: deny-by-default ownership check on every object access
    if order["owner"] != user: return 403
```

- Authentication answers **who**; authorization answers **may you touch THIS object**
- alice's real, valid token must **still** be refused bob's order
- Check ownership at **every** object access — deny by default

<!-- The IDOR fix mechanism. The vulnerable get_order literally CALLS current_user() and throws the answer away — Gate 1 runs, Gate 2 doesn't exist. Drive it home: this is an authorization bug, alice really is alice; being authenticated was treated as permission to read any object. The one-line fix compares the object's owner to the caller and denies by default. Emphasize every object access and centralize the check so one forgotten endpoint does not reopen it. ~5 min. -->

---

## One request, two gates

![One HTTP request must pass two gates. Gate 1, authentication: verify the token's signature and algorithm — broken by alg:none and a weak hardcoded secret, so a forged token passes. Gate 2, authorization: does the caller own THIS object — broken because the ownership check never runs. The key point: even a perfectly valid, genuine token clears Gate 1 but must not be enough to clear Gate 2 on its own — alice's own valid login token can still read bob's order if Gate 2 is missing.](img/authn-vs-authz.svg)

<!-- The thesis of the whole week, made concrete: JWT pitfalls broke Gate 1, IDOR broke Gate 2, and they're independent failures — fixing one doesn't fix the other. This is why "Defenses" lists both "verify JWT" and "check ownership" as separate bullets, not one fix. ~4 min. -->

---

<!-- _class: pic -->

## B5 · Two gates, four worlds

![A grid with Gate 1 (token check) broken or fixed against Gate 2 (ownership check) missing or present. Only when both are fixed do alice's attempt on order 2 and the forged tokens both fail. Fixing one gate leaves the other attack open.](img/gates-four-worlds.svg)

<!-- B5, ~4 min. All four cells are real: the vulnerable app, the vulnerable app with only the ownership check added, the fixed app with only the ownership check removed, and the fixed app (Flask 3.1.2 / PyJWT 2.15.1, run locally on 2026-12-16). Results: both broken -> alice 200 and forged bob 200; ownership only -> alice 403 but forged bob 200; token check only -> forged 401 but alice 200; both fixed -> 403 and 401. This is why the worksheet grades both fixes separately. -->

---

## Access control models

- **MAC** — Mandatory: system-enforced labels (military)
- **DAC** — Discretionary: owner grants access (file perms)
- **RBAC** — Role-Based: permissions via roles
- **RuBAC** — Rule-Based: conditions (time of day, IP)

> Best practices: separation of duties · least privilege · implicit deny

<!-- Quick taxonomy — general knowledge. Today's lab does NOT implement RBAC/ABAC: the actual fix is a flat ownership check (`order["owner"] != user`), no roles or permissions structure at all. Don't tell students they'll build RBAC today; they won't. Stress the three best-practice principles — especially implicit deny (default to no access). ~4 min. -->

---

## Exercise — RBAC

| Role | Permissions |
|---|---|
| Developer | Read/write Git, JIRA, run unit tests |
| QA Engineer | Read Git, write test reports, JIRA, **deploy to staging** |
| Project Manager | Read Git, JIRA, view dashboard |
| Intern | Read Git, run unit tests |

1. Who may deploy to staging?
2. An intern must create bug entries — which role's perms to add?
3. List all roles that can modify the codebase.

<!-- Run this interactively — give 2 minutes, then poll answers. (1) QA only. (2) add JIRA-write, narrowly (least privilege, not a full role bump). (3) Developer (write Git); discuss whether QA's staging deploy counts. ~6 min. -->

---

## Reading the attack in the logs

Reconstruct the kill chain from Apache logs:

```text
GET /login.php?username=' or 1=1 limit 1; -- a&...   302   ← SQLi admin
POST /upload.php                                     200   ← backdoor
GET /uploads/backdoor.php?cmd=ls%20-l                200   ← RCE
```

- `%20` = space (URL-decode!) · logs let you trace what happened

<!-- Ties W4 (SQLi auth bypass + upload→RCE) into incident response. Walk the three lines as a story: get in → plant webshell → run commands. Teach URL-decoding (%20=space). Defenders read logs; attackers leave them. ~5 min. -->

---

## CWE mapping

- **CWE-639** — IDOR / missing ownership check
- **CWE-347** — improper signature verification (`alg:none` forgery)
- **CWE-321** — use of a hardcoded/weak cryptographic key (the guessable HMAC secret)

<!-- Reference for the worksheet — these three are what's actually graded (worksheet header + Q1). CWE-321 is easy to drop since it's not the "obvious" JWT CWE, but it's the weak-secret task's specific id. ~1 min. -->

---

## Defenses

- **Server-side authorization on every request** (deny by default)
- Check ownership, not just authentication
- Strong session tokens + proper expiry/rotation
- Verify JWT signature, `alg`, `exp`, `aud`; keep secrets strong
- RBAC / ABAC enforced centrally
- **Centralize** the check — don't scatter `if role==...` everywhere

<!-- The payoff. #1: authorize EVERY request, deny by default. "Check ownership, not just authentication" is the IDOR fix in one line. Centralize so you can't forget a check on one endpoint. ~6 min. -->

---

## Tool — Burp Suite workflow

| Tool | Use |
|---|---|
| **Proxy** | intercept & modify requests |
| **Repeater** | replay/tweak one request |
| **Intruder** | automate brute-force/fuzz |
| **Decoder/Comparer** | encode payloads / diff responses |

- Set **scope**, intercept, change a value (e.g. `price=1`), forward
- Test auth, sessions, **IDOR**, privilege escalation

<!-- Practical — they'll use Repeater to tweak object ids and Intruder to enumerate. Demo: intercept, change orders/1→2, forward, see another user's data. Set scope first so you don't attack out-of-bounds. ~5 min. -->

---

## 🗺️ Game — IDOR Treasure Hunt + JWT Forgery

1. Tamper object IDs to reach **another user's** data (horizontal — read bob's order) → the shared local demo flag is the expected evidence; nothing is submitted on ctf.zcr.ai
2. Forge a JWT two ways: `alg:none`, then sign with the exposed weak HMAC secret
3. **Defend:** complete `student_patch.py`, then use `student_checks.py` to prove legitimate access works and cross-user or forged-token access fails. Compare `solution_app.py` only after your own tests.

<!-- Explain before lab. Treasure hunt = change the order id with alice's real token: horizontal access to bob's order. The local demo flag is shared practice, not proof from an individually assigned hosted instance. Worksheet Task 4 is optional, ungraded admin-forgery practice; Task 5's common-core controls still verify that a real non-admin user gets 403 and forged tokens get 401 on /api/admin. The common core includes student-written JWT verification and object ownership in student_patch.py; the pre-written solution stays a comparison. Do not mislabel object ownership as a complete RBAC system. ~3 min. -->

---

## Lab steps

> 📋 **Worksheet 6** — `labs/week06-authn-authz/worksheet.md` (Part 3) · **before class:** `docker compose build` · **kickoff:** `docker compose up --no-build --pull never` → http://localhost:8080

1. Find IDOR endpoints; enumerate other users' objects
2. Forge a JWT (`alg:none` AND signing with the exposed weak HMAC secret — two separate graded observations)
3. Complete the JWT verification and ownership TODOs in `student_patch.py`
4. Run `student_checks.py` in the prepared image before and after the patch; explain the positive and negative results

<!-- Logistics. The graded defense is the student's verification and ownership patch with positive and negative checks. solution_app.py remains the complete reference. The weekly quiz no longer asks for the object id/fix/flag (dropped — quiz runs before the lab) — that's required in the worksheet instead. Also the NoteVault project access-control task. -->

---

## Deliverable

- IDOR + JWT findings with impact
- Your `student_patch.py` commit and `student_checks.py` results
- Proof legitimate access works and forged-token / cross-user access fails
- **This week: odd student IDs do Conventional written 40; even student IDs do AIR-Sec 40 (Audit / EiPE / Prompt)** (see worksheet)

<!-- Before/after + proof must come from the student's patch. The supplied solution is comparison material. -->

---

## Key takeaways

- Authenticate once, **authorize every request**
- Never trust client-supplied IDs or tokens blindly
- Deny by default

<!-- Recap. Cold-call: "we authenticated the user — why can they still read another user's order?" (no ownership/authz check). ~2 min. -->

---

# Questions?
Next week: Reflection & review (midterm prep)

<!-- Wrap the teaching block: "Next week we consolidate W1-6 — Jeopardy + a mock CTF in the exact midterm format. Bring your cheat-sheet of CWEs." Remind cumulative review quiz in W7. -->

<!-- Current authored work: student_patch.py plus student_checks.py, positive and negative controls, and an explanation. Reference-only output does not demonstrate the student patch. -->
