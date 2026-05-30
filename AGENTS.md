# AGENTS.md

Brief for AI coding assistants (Codex, Claude, Cursor, etc.) working on this repo.

## Project Context

**Ulli Haus** — invitation-only Vienna dinner experience. One-page landing site for prospective guests to apply for a seat. Brand voice: ultra-restrained luxury (Hermès / Cipriani / Aesop tier), no marketing fluff, no stock photos, no growth-hack noise.

## Architecture (intentionally simple)

- **Single file:** `index.html` contains HTML + CSS + JS in one document. ~12 KB total.
- **No build step.** No bundler, no transpiler, no node_modules. Open in browser → it works.
- **No JS framework.** Vanilla JS for the RSVP modal.
- **External deps:** Only Google Fonts (Bodoni Moda + Inter) via `<link>`.
- **Backend:** [FormSubmit.co](https://formsubmit.co) — zero-signup email forwarder. No server-side code lives here.

**Why this matters for you:** Resist the urge to introduce React, a build tool, Tailwind, or any dependency. The site loads in <100 ms on 4G and renders perfectly on a 5-year-old iPhone *because* it's nothing but HTML.

## Brand System (do not redesign without explicit permission)

| Token | Value | Use |
|---|---|---|
| `--ink` | `#070504` | Background — true near-black, slight warm tint |
| `--ivory` | `#ede3d0` | Primary text — warm off-white, never pure `#fff` |
| `--ivory-dim` | `rgba(237,227,208,.55)` | Secondary text |
| `--ivory-faint` | `rgba(237,227,208,.22)` | Tertiary (footer) |
| `--hair` | `rgba(237,227,208,.20)` | Hairlines, borders |
| `--hair-soft` | `rgba(237,227,208,.10)` | Subtle dividers |

**Typography:**
- **Hero wordmark:** Bodoni Moda Roman 400, opsz 96, letter-spacing `.18em`, all-caps. The `.18em` tracking is critical — Bodoni's slim verticals need air.
- **Body/labels:** Inter 300/400, letter-spacing `.42em–.46em` for all-caps micro-text (eyebrow, CTA, footer, form labels).
- **Modal heading:** Bodoni Moda Roman 400, opsz 72, letter-spacing `.16em`, all-caps.

**Layout rule:** vertical center, single column, generous breathing room. Hairlines (1px, `var(--hair)`) separate sections. Nothing competes with the wordmark.

## Conventions

- **No emojis** anywhere in markup. Brand is wordless prose + serif typography.
- **No marketing claims** ("the best", "world-class", etc.). Tone is restrained.
- **No social proof / press logos.** This is invitation-only — exclusivity is the proof.
- **Consent default unchecked.** GDPR-friendly.
- **Required fields** are real (`required` attribute) and validated client-side. Don't auto-submit, don't skip the consent checkbox.
- **No tracking scripts** (no GA, no Pixel, no Hotjar). If host adds analytics, it's their call — don't put it in the source.
- **Accessibility:** Modal has `role="dialog"`, `aria-modal="true"`, `aria-labelledby`. Esc closes. Scrim click closes. Don't break this.

## What to change (and what not to)

**Welcome:**
- Copy edits ("Request a Seat" → "Apply" / "Reserve" etc.)
- New optional RSVP fields (follow the existing pattern: `<label>` with `.opt` span)
- Color palette swap (keep the contrast hierarchy)
- Different footer location

**Be careful:**
- Don't widen the page (keep single-column center layout)
- Don't add a navigation bar — there's nothing to navigate to
- Don't add hero photography — wordmark is the hero
- Don't change the FormSubmit pattern — it's the simplest possible backend
- Don't break the noise overlay (`body::after`) — it's the only texture in the design

**Don't do:**
- Introduce a build step
- Move to a JS framework
- Add a CMS
- Bundle the Google Font files locally (CDN is faster + cached)
- Convert to a multi-page site

## Common Codex Tasks

**Add a new RSVP field:**
```html
<label for="rcompany">Company <span class="opt">OPTIONAL</span></label>
<input type="text" id="rcompany" name="Company" autocomplete="organization" />
```

**Change the email recipient:**
Single source of truth on line 187 — `formsubmit.co/ajax/YOUR@EMAIL`.

**Change wordmark text:**
Line 176, plus update `<title>`, `og:title`, `og:site_name` to match.

**Add a second language:**
The brand is sparse enough that adding a `<html lang>` switcher would clutter it. Better: separate `index.de.html` + `index.en.html` with a manual link in the footer (`DE · EN`).

**Make the wordmark larger/smaller:**
Line 67 — `font-size: clamp(40px, 8.4vw, 96px)`. Bump the middle value to scale.

## Self-Review Before Shipping

1. Open in incognito browser at desktop + mobile widths
2. Open the RSVP modal — all fields visible without scroll on mobile?
3. Submit with junk data — confirmation state shows?
4. Check the email recipient gets the submission (after FormSubmit's one-time confirmation flow)
5. Run Lighthouse — should score 95+ on Performance + Accessibility + Best Practices + SEO

## Honest Caveat for Codex

This repo is *not* a startup landing page that wants to convert volume. It's an invitation-only personal project where each application is read by a human and most are politely declined. Don't try to optimize it for SEO/conversion-rate the way you would a SaaS landing. The whole point is restraint.

If the human owner asks for "more marketing-y" — push back gently and ask if they really want to lose the exclusivity signal.
