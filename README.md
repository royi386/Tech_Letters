# Technical Section · Letter Monitoring — Electric Loco Shed, Erode

A four-page portal for tracking letters that come to the Technical Section from the tech
sections, through drafting and signature, until they are dispatched.

**Tech 8 - Warranty** letters use a separate workflow: received, draft preparation, officer submission
and signature, portal upload, then portal acceptance or rejection. Rejection returns the letter to
portal upload for resubmission. Acceptance moves the letter directly to dispatched without requiring
a portal screenshot or signed-letter PDF.

- **`index.html` — status board.** Shows locomotive population by model and the separate manually recorded total video count, plus letter counts by current stage; select a stage to see its letters.
- **`admin.html` — admin console.** The register: enter letters, move them, dispatch them, and manage locomotive population and the separate video total.
- **`management.html` — Management.** Maintains the list of sections and administrator-managed user accounts.
- **`section.html` — Section portal.** Section users submit letters and view/download only letters for their assigned section.

The admin console, Management page, and Section portal use server-side username/password
authentication and a server-verified captcha. Letter records, settings, account data, and uploaded
source documents are stored in SQLite. No npm packages or internet connection are required; use
Node.js 24 or newer.

## Running it

Double-clicking `index.html` usually works, but browsers treat local files inconsistently.
The reliable way is the bundled server:

```bash
node serve.js
```

Then open <http://127.0.0.1:5173>. The admin console is at `/admin.html` and section management
at `/management.html`.

The initial Main admin login is username `roy`, password `asdfasdf`. Change this password
immediately after signing in from Management → Accounts. The Main admin can create administrator
accounts or section-user accounts, each bound to one active section. Section users sign in at
`/section.html`, submit letters into the admin register at **Received**, and see all sections’
letters and movement histories on the status board. The Section portal lists dispatched letters
from all sections and provides the final signed PDF when available. Original source documents remain
limited to the assigned section. A section user can submit,
edit, or delete only their own letters for their assigned section. Each submission can optionally
include a signed letter (PDF, JPG, or PNG) and a Word document (DOCX), up to 8 MB per file.
Administrators can upload or replace a source PDF (up to 8 MB) when creating a letter or editing its details.
They can also upload or replace an additional Word, Excel, or PowerPoint document (DOC/DOCX, XLS/XLSX, or PPT/PPTX, up to 8 MB) alongside the source PDF.
Administrators and section users can change their own passwords after signing in. The Main admin can
also continue managing account credentials from Management.

The Admin console's **Activity log** records page views, searches and filter changes, letter views,
downloads, sign-ins, and portal changes with the acting account and timestamp. Search text and
passwords are not recorded. Events are stored in SQLite and are visible to administrators; they are
not included in the letter-register ZIP backup.

For other computers, set `HOST=0.0.0.0` and `COOKIE_SECURE=1`, then place the server behind a
trusted HTTPS reverse proxy. Do not send passwords over plain HTTP on a shared network.

## Docker Compose (version 0.1)

Requires Docker Engine with the Compose plugin. From this directory, build and start the portal:

```bash
docker compose up -d --build
```

The portal listens on `127.0.0.1:5173` by default, suitable for a host-based HTTPS reverse proxy.
Set `PORT_BIND_ADDRESS=0.0.0.0` only when intentionally exposing the port on the host network.
Keep `COOKIE_SECURE=1` behind HTTPS; for local HTTP-only testing, run
`COOKIE_SECURE=0 docker compose up -d --build`.

SQLite data and the generated encryption key persist in the `portal_data` Docker volume. Back up
that volume regularly and keep the key together with the database. To stop the service without
deleting data, run `docker compose down`; do not use `docker compose down -v` unless you intend to
delete the database and key.

## Signing in

Usernames are indexed by a keyed HMAC and stored encrypted for display; they are not stored as
plain text in SQLite. Passwords use salted PBKDF2 hashes. Sessions are held server-side and use an
HttpOnly cookie. The Main admin can create additional administrator accounts and manage their
usernames/passwords from Management. Other administrators can manage letters, sections, and portal
settings, but cannot create or manage accounts.

## Sections

The portal ships with the Technical Section's sections:

Tech 1 - General · Tech 2 - Amrith Bharath · Tech 4 - Inspection Reports · Tech 6 - Failure
reports · Tech 7 - Audit · Tech 8 - Warranty · Tech 10A - E3TM · Tech 10B - E3AUX ·
Tech 10C - E4A & E4B · Tech 10D - E5A · Tech 10E - E5B1 & E5B2 · Tech 11 - Mechanical ·
Tech 12 - Pneumatic · Tech 13 - Safety Audit · Tech 14 - PCDO · Tech 18 - MIP · Tech 19 - MSG ·
Tech 27 - FAM · Tech 31 - CLW BLW PLW · Tech 33 - Other Shed Attention · Tech 35 - POH & MTR ·
Tech 36 - MW & FAB · Tech 37 - Training · Tech 38 - FRPCPY · Tech 40 - MCDO · Tech 41 - SIV ·
Tech 43 - 3 Phase Locos · Tech 44 - MOM · Tech 45 - PPIO · Tech 46 - Maintenance Instruction ·
Tech 47 - Material & Stores · Tech 48 - KAVACH · Tech 49 - CMT Lab

**Management** lists them with a count of letters in each, allows adding a new section, and
removing one (with a confirmation that names any letters already recorded under it). Administrators
also use this page to manage user and administrator accounts. Removing a
section only takes it out of the pickers for future entries — existing letters keep the name and
stay in the register, and the board filters still offer every section that appears in a record.

## How a letter moves

The standard workflow below applies to all sections except **Tech 8 - Warranty**.

| Stage | Shown on the board as | Next action in the console |
| --- | --- | --- |
| Received from a section | Received from sections | **Start draft preparation** |
| Draft being prepared | Draft preparation | **Submit to officer** |
| Submitted to ADEE-1 / ADEE-2 / DEE / Sr.DEE | Submitted for signature (officer named) | **Record signature** directly, **Send draft via e-office** (optional), **Send to Sr.DEE** (from ADEE-1 / ADEE-2 / DEE), or **Return for revision** |
| Draft sent in e-office | Draft sent in e-office (officer named) | **Return to With officer**, **Send to Sr.DEE** (from ADEE-1 / ADEE-2 / DEE), **Record signature**, or **Return for revision** |
| Signed by the officer | Signed — to dispatch | **Record dispatch** or **Return to With officer** if the signature workflow was started by mistake |
| Sent by E-Office / Email / Telegram / Post | Dispatched · last 48 hrs | — |

- **Return for revision** sends the draft back to Draft preparation and can include the officer's
  observation in the letter's movement history.
- While a letter is with ADEE-1, ADEE-2, or DEE, **Send to Sr.DEE** forwards it to Sr.DEE for
  signature; it remains available for return to Draft preparation if revision is required.
- **Draft sent in e-office** is optional; the signature can be recorded directly while the letter is with the officer.
- **Return to With officer** moves an e-office draft back to the named officer and retains the e-office movement in history.
- **Return to With officer** clears the current signature date but retains the prior signature event in the movement history.
- **Record dispatch** asks for the route, the date and time, a signed letter PDF, and an optional
  dispatch reference.
- **48-hour rule:** a dispatched letter leaves the status board exactly 48 hours after the
  dispatch date and time entered. It is not deleted — the admin console keeps it, and ticking
  **Show archive (over 48 hrs)** shows it there. Searching the board also includes archived
  dispatches. **Reopen (undo dispatch)** corrects a mistake.

Workflow actions are appended to the letter's movement history with the date, time, and the
signed-in user's username. The default recorded-by name in Settings is only a fallback. Existing
movement history retains the name originally recorded. Editing letter details does not add a
movement-history event.
Administrators can use **Edit details** to adjust the received date and time, current-stage
timer, and individual movement timestamps. Signature and dispatch event edits also update
their corresponding register dates.

### Tech 8 - Warranty

1. Receive the letter from the section and start draft preparation.
2. Submit the draft to an officer and record the signature.
3. Record the signed letter's upload to the portal.
4. Record the portal decision.
   - Rejection stays in **Uploaded to portal** and can be uploaded again.
   - Acceptance records the dispatch date and moves the letter directly to **Dispatched**.
5. No portal screenshot or signed-letter PDF upload is required for Tech 8 dispatch.

## Settings and backup

Settings covers the shed and section names, the default recorded-by name, the letter reference prefix,
the officers, the dispatch routes (including **Handed Over**), the number of days after which a
pending letter is marked delayed, and a backup panel. In the admin console, **Locomotive population**
manages model names, population figures, and PNG/JPG thumbnails. **Videos uploaded** separately manages
one manually entered overall video count; it is not associated with individual models. These records
are part of settings and are included in ZIP backups.

## Where the data lives — read this before real use

Records, settings, account hashes, sessions, and uploaded letter files are stored in `data/portal.sqlite`. The generated
`data/app.key` encrypts usernames and keys their HMAC lookup values; keep it private and back it up
with the database. If the key is lost, encrypted usernames cannot be recovered. The server must be
running for sign-in and database-backed changes.

Use **Settings → Download backup** regularly. It downloads a ZIP containing all letter records,
settings, source documents, additional Word/Excel/PowerPoint documents, signed PDFs, and Tech 8 portal screenshots.
**Restore backup** accepts that ZIP and replaces the current letters and settings, including their
attachments; sign-in credentials are not included. Older JSON backups can restore records only and
do not include attachment files. The register can also be exported as CSV.

## Files

```
index.html          status board
admin.html          admin console
management.html     section list maintenance
section.html        sign-in and letter submission for section users
assets/styles.css   styles and print layout
assets/app.js       store, workflow, views, sign-in, captcha, backup
serve.js            SQLite API and static server
Dockerfile          Node 24 container image
docker-compose.yml  portal service and persistent database volume
.dockerignore       excludes local data and repository files from image builds
data/portal.sqlite  database (generated on first run)
data/app.key        encryption/HMAC key (generated on first run; keep private)
```
