# Apply Autopilot

Stop filling job applications by hand.

You give it your résumé **once**. It opens the browser, finds the application form,
fills every field from your résumé, creates the account, reads the verification code
from your email, submits, and keeps a receipt — so you have proof you actually applied.

**Python · MIT license · free** — macOS, Linux, Windows.

---

## The problem

Job hunting is mostly filling forms.

Same 18 fields. A password you'll never use again. A code in your inbox. Then silence —
a rejection no human being ever typed. Some company portals take 30 minutes each, and
"Easy Apply" is one click that nobody reads.

This tool does the form part, so you can do the human part.

---

## What it does

1. You point it at your résumé, once.
2. It opens a real browser and finds the form.
3. It fills every field from your résumé.
4. If the site wants an account, it creates one — with a login you approved first.
5. It reads the verification code from your email and enters it.
6. It submits.
7. It keeps the confirmation email and a ledger row, so "did I apply there?" is never a guess.

---

## What it will NOT do

- It will **not** solve a CAPTCHA. If a form shows one, it stops and leaves the page open for you.
- It will **not** create an account unless you approved that login first.
- It will **not** touch anything it wasn't asked to. It runs on your own computer.
- This repo ships with **no personal data** — no name, email, phone, résumé, or salary. It asks for yours the first time you run it.

---

## Quick start

```bash
git clone https://github.com/karthikpalameri/apply-autopilot
cd apply-autopilot
python3 hub.py onboard   # answer a few questions, once
python3 hub.py install   # installs what it needs, guided
python3 hub.py start     # starts the browser
python3 hub.py health    # checks everything is ready
```

On Windows, double-click `setup.bat`, then `install.bat`, then `run.bat` (or use `python` instead of `python3`).

The first run with no arguments (`python3 hub.py`) detects a fresh copy and walks you
through onboarding step by step. Your details are written once to a git-ignored
`config/user.json` and never asked again.

---

## Which job sites it handles

14 application systems so far, including the big ones:

**Workday · Greenhouse · Lever · Ashby · iCIMS · SmartRecruiters · SAP SuccessFactors ·
Jobvite · Avature · Breezy · Oracle HCM · Phenom · Naukri · LinkedIn**

It also finds openings from LinkedIn, Naukri, InstaHyre, and the freehire catalogue.

---

## Proof of every application

Every submission leaves two traces: a confirmation email in your inbox, and a row in the
ledger. Run `python3 hub.py track` for an applied-vs-not-applied report.

---

## Privacy

What was stripped before this repo was made public, and how to keep your own fork clean:
see [`PRIVACY.md`](PRIVACY.md). No secrets live in this repository.

---

## For developers

Start at [`AGENTS.md`](AGENTS.md). Full setup and architecture: [`docs/INSTALL.md`](docs/INSTALL.md).
This project is a glue stack — every library and tool it builds on is credited in
[`CREDITS.md`](CREDITS.md).
