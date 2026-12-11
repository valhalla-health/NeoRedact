# NeoRedact

Offline PWA: nurse photographs a patient label, blacks out the name on-device, manually
transcribes the remaining labeled fields (Thai+English) into text, and lets the redacted
photo be downloaded locally. A nurse can capture several photos in a row under the same
codename (e.g. multiple chart pages for one patient) without re-picking it each time — see
"Multiple photos per codename" below. Redaction is fully local — the raw, pre-redaction
photo and the name never leave the phone, ever. The already-redacted result can optionally
sync to a central NICU Sheet (see "Sync" below); that's the only network traffic this app
ever generates.

## Status

Core redact + manual field-entry flow (v1) done. Local on-device OCR (Tesseract.js) was
tried and removed 2026-07-20 — see "Local OCR removed" below; a nurse now types field
values by hand on the Review step instead. Phase 1 sync to the GAS backend in `backend/`
(moved into this repo 2026-08-10) is wired in — see "Sync" section below. Codename identity model + read-only
dashboard (`dashboard.html`) landed 2026-07-16 — see "Codename identity model" below.

## Feature history — in `CLAUDE-HISTORY.md`

The dated design notes below were moved word for word to `CLAUDE-HISTORY.md` on 2026-12-11 so this file
stays short. Read the matching section there before you touch that feature; "see X below/above" in this
file points to it.

- Codename identity model (added 2026-07-16)
- Template auto-redact (added 2026-07-17)
  - Intake & Output Record added as หน้า 2 (2026-08-19)
- UI tweaks (added 2026-07-20)
- Local OCR removed (2026-07-20)
- Multiple photos per codename (2026-07-20)
- Repo layout (consolidated 2026-08-10)
  - Phase 2 OCR is local-only (2026-08-13)
- Annotate: every hand-drawn box now defaults to redact (2026-08-11)
- Offline queue moved to IndexedDB (written 2026-08-15, shipped 2026-09-12)
- Photo retention and the LocalOnly archive (2026-08-15)

## Always-on rules from the history (still in force)

Condensed from `CLAUDE-HISTORY.md`, mostly in its own words; the section in brackets holds the full text
and the reasoning. They apply to every change, so they stay here too.

- **Nothing patient-derived belongs in this repo**, in any of these folders. (Repo layout)
- **HN/DOB never reach the cloud**: `sync.js` strips any field labeled HN/DOB/name/AN
  (`IDENTIFYING_FIELD_KEYS`) before building the sync payload; `Code.gs`'s
  `stripIdentifyingFields_` independently re-filters server-side. (Codename identity model)
- `tools/neoredact-ocr-routine/` is git-ignored as a whole folder, and that is deliberate. Never flip
  either flag in code, never set them in `config.example.json`, and never commit a real `config.json`.
  (Repo layout; Phase 2 OCR is local-only)
- **Reference photos not committed**: the real chart photos used to measure these coordinates live in
  LocalOnly; only the derived numeric fractions are in `templates.js`. Pad generously; err toward
  over-covering, never under-covering. (Template auto-redact)
- The original plan was to delete synced photos from Drive after 30 days. **That plan is dead** and must
  not be reinstated as written. **Photos stay at full camera resolution**; don't reopen this as an
  optimization. **Never delete the manifest**. (Photo retention and the LocalOnly archive)
- **Before bumping `CACHE_VERSION`, check what is actually deployed**
  (`curl -s <pages-url>/sw.js | grep CACHE_VERSION`) rather than trusting the last commit.
  (Offline queue moved to IndexedDB)
- The offline retry queue has lived in IndexedDB since 2026-09-12; where the Sync section below still
  says `localStorage`, read "Offline queue moved to IndexedDB" in `CLAUDE-HISTORY.md`.

## Stack

Vanilla JS, no bundler, single `index.html` entry, `<script src>` load order (NOT the
React+Babel-CDN pattern used by sibling apps — see reasoning below). CSS custom-property
tokens in `styles.css`. Google Fonts CDN (Sarabun for Thai, Source Sans 3 for English) —
these need internet on first load only; already-cached fonts are not required for the
offline guarantee since the app is legible without them.

**Why not React here:** this app is a strictly linear wizard, and its central operation is
a destructive, imperative canvas pixel mutation (blackout) that must complete before the
redacted photo is ever shown, exported, or synced. Framework re-renders touching the same
canvas would risk silently undoing or bypassing the blackout — an unacceptable risk for a
tool whose entire purpose is a privacy guarantee. Plain DOM + canvas removes that risk
class entirely.

## Privacy invariant — do not violate when editing this code

Redact-before-any-output, never-retain-original:

- There is exactly one working canvas/ImageData for the photo. No clone of the
  pre-redaction pixels is ever kept alive past the redact step.
- The wizard state machine (`app.js`) will not allow entry to the Review step until a
  `redacted = true` flag is set by `redactor.js` (`btnRedactConfirm`'s handler sets it
  immediately after `applyRedaction()` returns, before anything else touches the canvas).
- Zero network calls involving the **pre-redaction** image or the name, ever, under any
  code path. `sync.js` is the one intentional exception to "no network calls at all" — it
  only ever reads from the already-redacted canvas and the reviewed, manually-typed field
  values (same data `export.js` would download locally), never the original. If you touch
  `sync.js`, keep it that way: it must not gain access to anything upstream of the redact
  step.
- The raw pre-redaction photo is never exported, uploaded, or persisted under any code
  path. Only the already-redacted canvas can be serialized or synced.
- There used to be a second guard here specific to the (now-removed) OCR pass — see "Local
  OCR removed" above. With no data-extraction step reading the canvas at all anymore, the
  remaining surface to audit is just: redact, then display/export/sync from that same
  canvas. Keep it that simple if a future feature reads pixels from the canvas again.

## Sync + login (Phase 1 collection — `sync.js` + `auth.js`)

Backend lives at `backend/` in this repo (still its own clasp-managed Apps Script project —
`.clasp.json` sits in that folder, so run `clasp` from there, not the repo root; see its
README for setup/deploy steps). It's a stateless GAS REST API — Drive for the
redacted photos, a Sheet for everything else — same shape as `nicu-tools/los-pilot`.

NeoRedact is meant to be hosted on a **public** GitHub repo, so there is no static shared
secret anywhere in this app — a hardcoded token in public source doesn't hold up. Instead,
`auth.js` handles per-nurse login (Google Sign-In, or email/password for nurses without a
Google account) against `neoredact-sync`, which issues a session token. `sync.js` sends that
session token with every submission instead. Login is **optional up front** — the login step
has a "Skip for now" button, since redaction and manual field entry must keep working fully
offline without an account; a session is only required at the moment of actually hitting
Sync.

- **Config**: `index.html`'s config block has `NEOREDACT_GAS_URL` (the deployed
  `neoredact-sync` URL) and `NEOREDACT_CLIENT_ID` (a Google OAuth Client ID — see
  `backend/README.md` for reusing NeoFeed's or creating a new one).
- **Session**: `auth.js` stores `{name, role, email, token}` in `sessionStorage` (not
  `localStorage` — clears when the browser fully closes, the right call for a shared/BYOD
  device) under `neoredact_session_v1`.
- **What gets sent**: the already-redacted canvas (JPEG, base64) + the reviewed,
  manually-typed field labels/text from the Review step (minus anything HN/DOB/name-labeled
  — see "Codename identity model") + the selected codename + a client-generated `syncId`
  + the session token. Nothing upstream of the redact step is ever touched by either
  module. The `syncId` is `crypto.randomUUID()`, or `String(Date.now()) + Math.random()` on a
  browser without it (`app.js`'s `artifactId` is minted the same way), and since 2026-09-18
  the backend refuses any other shape. **Changing how either file mints it is a backend
  change too, in the same commit** — like the codename list, a shape the backend doesn't
  know is refused, and `sync.js` keeps a refused photo queued on the phone for good.
  `test/verify-submit-input.cjs` runs the real `sync.js` to check both shapes.
- **Offline handling**: `sync.js` keeps a `localStorage` retry queue
  (`neoredact_sync_queue_v1`). A failed POST (no connection, GAS down, expired session)
  queues the payload instead of losing it; the queue flushes automatically on page load and
  on the browser `online` event. The backend dedupes by `syncId`, so a flush that partially
  succeeded before, or double-fires, is harmless. If a queued item's session has expired by
  the time it flushes, `flushQueue()` stops and reports `needsLogin` rather than silently
  dropping the data — `sync.js` responds by clearing the stale session so the export step
  naturally prompts a fresh login next time, instead of retrying with a token that will
  never work again.
- **Auth** (rewritten 2026-09-18): `backend/Code.gs` verifies a Google ID token with
  Google's `tokeninfo` endpoint and requires `aud` to be NeoRedact's own OAuth client, and
  an address must already have an active row on the `Staff` sheet — signing in never
  creates one. Both the role and the active flag are re-read from that sheet on every
  request, so deactivating or demoting someone takes effect immediately rather than after
  the 6h session TTL. The dashboard is **admin-only**. `test/verify-auth.cjs` pins all of
  this; run it before touching the login, submit or dashboard paths.
  - **What this replaced, so nobody reintroduces it**: until 2026-09-18 this file said the
    missing signature check was "acceptable because every login still goes through the
    `Staff` whitelist server-side". That was wrong on its own terms — the Google path
    *added* any unknown address to `Staff` as an `admin`, so there was no whitelist to pass.
    The decode also ignored `aud`. NeoFeed had fixed both long before — auto-registration on
    2026-05-28 (its commit `8d49cd1`), the token check on 2026-07-12 (`4e927b9`); NeoRedact
    was built from an older copy and never received either. (This line said `4e927b9` fixed
    both until the follow-up below checked NeoFeed's history.) NeoRef's backend carries the
    same warning for the same reason. **Do not go back to decoding the token locally**, and
    do not re-add auto-registration.
  - **Password path, sheet writes, error text** (follow-up, 2026-09-18 — the rest of what
    NeoFeed's `4e927b9` and `8ca0f74` had and this copy lacked): five wrong passwords lock an
    address for 15 minutes, each attempt counted under a short script lock *before* its
    password is hashed; an address with no password behind it (unknown, Google-only,
    deactivated) gets the same answer after the same hashing, so the endpoint can't sort
    staff from strangers; passwords are stored as 3000-round HMAC-SHA256 (`v2$…`), and a row
    still on the old one-round SHA-256 is re-stored on its owner's next login; hashes are
    compared in constant time. Every cell a submission writes goes through `sheetSafe_`, so
    a value starting with `= + - @` is stored as text instead of a formula that runs when
    the sheet is opened. `doPost` never returns an exception's text — it logs it (Apps
    Script → Executions) and answers with one generic message. `test/verify-auth.cjs` and
    `test/verify-submit-input.cjs` pin all of it.
- **Phase 2 placeholder**: the Sheet has `ocr_status` / `ocr_data_json` columns reserved for
  a future Claude-vision pass over the handwritten fields — not built, gated on hospital
  approval. Nothing in this app or the backend calls any AI API today. This server-side,
  gated idea is unrelated to (and unaffected by) the on-device Tesseract.js OCR removed
  2026-07-20 — see "Local OCR removed" above; if it's ever built, it'd be the only
  automated field-extraction path left, since the client no longer has one at all.

## Known limitation: iOS Safari cache eviction

iOS can evict a PWA's Cache Storage / service worker after ~7 days of disuse. The "works
offline after install" guarantee can silently break on a phone that hasn't opened the app
in a while. `app.js`'s `swStatus` indicator (bottom of the file) already covers this
generically — it shows a "กำลังเตรียมแอปสำหรับใช้งานออฟไลน์" message until
`serviceWorker.ready` resolves, and a failure message if registration itself fails. This
used to be a bigger risk when the cache included the ~17MB Tesseract.js tier (see "Local
OCR removed" above); the app shell alone is much smaller and faster to re-cache, but the
underlying eviction behavior is unchanged, so don't assume "works offline" without
re-testing per the protocol below after a period of disuse.

## Local testing

Service workers require `http(s)://` — do not open via `file://`.

```
python -m http.server 8000
```

Then on a phone on the same LAN: `http://<dev-machine-LAN-IP>:8000/`.

**Offline test protocol (the core requirement — always run this before shipping a
change):**
1. Fresh load over Wi-Fi.
2. Run one full capture → redact → review (manually type a field) → export cycle (warms
   the SW cache).
3. Enable Airplane Mode.
4. Fully close the app from the app switcher (not just backgrounded).
5. Relaunch from the home-screen icon, still in airplane mode.
6. Run a full cycle again — capture, redact, type field values, and export must all still
   work. Also try "ถ่ายรูปเพิ่มสำหรับรหัสนี้" to capture a second photo under the same
   codename without leaving airplane mode.

Also: watch the Network tab through a full session and confirm zero outgoing requests
after the initial load.
