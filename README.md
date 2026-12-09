# Honeypot — a two-person shared budget planner

Honeypot is a small self-hosted web app for exactly two people who share a household and want
to split shared costs **proportionally to net salaries** instead of 50/50. (The name is a
deliberate red herring — this is not a security honeypot.)

One month at a time: plan at the start of the month, track spending during the month, close
the month with a summary and a settle-up line, then each person logs what they did with their
leftover money. Nothing rolls over — every month starts fresh.

## The money model

- There is no shared pot: each person pays their share of the shared costs from their own
  salary, fairly — the same % of their own salary. Shared costs (fixed like rent/utilities +
  variable like groceries) are split by salary share: `share(P) = salary(P) / (salaryA + salaryB)`.
  Each shared item can also override the split per cost (its own A%/B%, kept in sync to 100;
  blank = salary split).
- If someone fronted a bill personally, they mark it as payer; the settle-up is the balance
  equation over the **sum** of all fronted amounts — whoever chipped in more gets paid back,
  and an even balance says so. The two settle lines always add up exactly.
- Personal expenses (installments, meds, therapy) stay personal — they only reduce
  their owner's leftover. Optionally, any personal item can say "partner chips in X%", shown as
  its own money line ("personal support") at close, never silently changing the split.
- Two leftover lines per person, both their own money: **after shared costs** (salary − fixed
  share − share of spending so far, live) and **after personal costs** (that minus personal
  spending).
- All amounts are integer cents; splits always sum exactly. Full rules: R1–R16 in
  `specs/001-honeypot-app/app-spec.md`.

## Features

- **One screen, everything on it:** header (profile switch, month, New month, panels, close),
  a center column with the month plan, live figures, and the spending log, and mirrored side
  panels with each partner's name and personal expenses list. Every field is editable by either
  partner at any time; plan edits autosave live (figures recompute on every keystroke), and
  expenses can be edited in place or deleted (with a confirm).
- Profile pick remembered per browser — a convenience, not a login (the app is LAN-only, no
  passwords, by design).
- Month close: contributions vs actually paid, leftovers after shared/personal costs, the
  settle-up balance line, and the personal-support breakdown; the month locks and appears in
  read-only History.
- Leftover log (most recently closed month), settings in labeled sections — Your profile
  (name, theme presets, light/dark — per profile only), App (currency, language), Expense
  categories — with a single Save button.
- **Per-profile theme presets** picked from Settings (six families: paper, ink, sunrise, berry,
  ocean, contrast — each with a light AND a dark mode, changing colors, fonts, radii, density and
  shadows together) via the `data-theme` + `data-mode` attributes — styles only, the layout is
  identical for both partners. Dark mode is the mode toggle, not a separate preset.
- English UI with a language switch; modern accessible frontend built per Google's Modern Web
  Guidance (see `.vibe/skills/modern-web-guidance`) with a deliberate, non-generic art direction.

## Quick start (Docker Compose, Portainer)

The app is a single container. CI publishes the image to the GitHub Container Registry
(pull `ghcr.io/nobodycs/honeypot:latest`, or pin a `:sha-<commit>` tag); if the package is
private, `docker login ghcr.io` with a `read:packages` token. The SQLite file lives on a
volume, never in the repo:

```yaml
services:
  honeypot:
    image: ghcr.io/nobodycs/honeypot:latest   # published by CI from this repo
    restart: unless-stopped
    ports:
      - "8080:8080"                # your nginx reverse proxy points here; LAN only
    environment:
      HONEYPOT_DB_PATH: /data/honeypot.db
    volumes:
      - honeypot-data:/data
volumes:
  honeypot-data:
```

Point your reverse proxy (TLS, local DNS, VPN-only access) at the container — that part is
managed outside the app.

## Configuration

Runtime settings live in the database (created on first run): profile names, per-profile theme
colors and light/dark mode, ISO 4217 currency code, expense categories, UI language.
Environment: `HONEYPOT_DB_PATH` (default `/data/honeypot.db`), `PORT` (default `8080`).

## Development

Spec-driven (GitHub Spec Kit): constitution in `.specify/memory/constitution.md`, feature docs
in `specs/001-honeypot-app/` (app-spec, spec, research, data-model, contracts, quickstart,
plan, tasks). Zero-dependency Node.js 22+ (`node:http` + `node:sqlite`); run with
`node src/server.js`, test with `node --test`.

The end-user guide — what every feature does today, written for the two people who use the app
and kept as the baseline for describing changes — is `docs/user-guide.md`.

## Screenshots

Added after the first working build, using generic demo data only (anonymization rule A4).

## License

MIT
