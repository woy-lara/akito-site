# Akito

This file gives Claude (web/mobile) context when working on this repo.

> **Important:** the folder is named `asistencia-escolar/` locally for historical reasons (the project started under that working title). The product is named **Akito**. Treat them as synonyms in this repo.

## What Akito is

**Akito** is a real-time presence platform. Users (students, employees, guests, attendees) check in via **QR or NFC**, and the system instantly notifies the people who need to know (parents, supervisors, hosts).

The product is built around a single insight: **"aquí toy"** (Panamanian/Caribbean colloquial for "I'm here") is the speech act the brand performs on behalf of whoever just arrived.

**Akito** = "Aki toy" compressed into 4 letters + the elegance of a Spanish-feel coined word.

## Positioning

- **Not** "carnet digital" (that's the commodity competitors sell).
- **Yes** real-time communication platform between an arrival and an interested receiver.
- Arranca con **colegios privados de Panamá gama media-alta** as pilot vertical.
- Escala a oficina (RRHH), gym, eventos, hospedaje (← connects back to GuestGuide Pro in the same studio).

## Core flow (school MVP)

1. **Entrada al colegio**: student passes QR/NFC at the door → parent gets email + SMS in <5s.
2. **Asistencia en clase**: teacher opens roll on phone, student confirms presence on theirs → parent notified.
3. **Salida**: student passes QR/NFC on exit → parent notified.
4. **Ausencia proactiva**: if no check-in by 8:00 AM, system alerts parent.

## Competitor mapped

[carnet.plus](https://carnet.plus/) (Venezuela, +350 schools, +3 years). Sells QR-based attendance + reports. Does NOT have: NFC, parent notifications, in-class attendance, student-side confirmation, proactive absence alerts, parent app. Those gaps are Akito's wedge.

## Visual identity (decided 2026-05-24)

**Tech Matte — Azul Eléctrico:**

| Color | Hex | Role |
|---|---|---|
| Midnight | `#050B1F` | Primary background, near-black |
| Cobalt | `#1A2B5C` | Secondary surfaces, gradients |
| Electric blue | `#4D8AFF` | Single accent — CTAs, glow, links |
| Light surface | `#F5F7FA` | Light mode backgrounds |

- **Typography:** Space Grotesk (logo/headings) + JetBrains Mono (UI/data)
- **Logo glyph:** the "o" in "akito" rendered as a lit sensor (blue ring with glow)
- **Reference vibes:** Linear, Stripe, Arc, Vercel
- **Differentiation vs carnet.plus:** same blue family but Akito is much darker (midnight vs corporate blue) and the accent is more saturated (electric vs cyan). Differentiation by depth/sophistication, not color family.

## Current state

- ✅ `pitch.html` — one-pager positioning deck (sage palette — pending repaint to azul eléctrico)
- ✅ `moodboard.html` — 4 brand directions evaluated, decision documented
- ⏳ **MVP prototype** — single-file HTML simulating the 3-moment flow (parent view + supervisor view + student check-in). NOT YET BUILT — this is the next big work item.
- ⏳ Domains, trademark (DIGERPI Panamá), social handles — Carlos's manual tasks

## Backend considerations (when MVP validates)

- Real SMS/email sending: Twilio / SendGrid / Resend
- Data of minors → Panama's Ley 81 de protección de datos. Explicit parental consent required.
- Security checklist must precede any business logic. RLS, auth, PII handling.

## Stack

Single-file HTML, no build system. Will stay that way through MVP validation. Backend introduced only after first pilot school commits.

## Conventions

- Spanish for user-facing copy (LatAm target).
- Auto-mode blocks direct push to `main` — create PRs.
- Carlos: Spanish-speaking founder, visual designer, prefers small batches and propuesta al final.

## Where things live

- `pitch.html` — positioning one-pager (open in browser)
- `moodboard.html` — visual identity directions
- `CLAUDE.md` — this file
- `README.md` — public-facing repo description
