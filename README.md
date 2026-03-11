# The Talking Pint — Landing Page

> Science lectures held in Manipal's best bars. Real experts. No gatekeeping. No syllabus.

**Live site:** https://saurabhaadeshmukh.github.io/the-talking-pint  
**Instagram:** [@thetalkingpint](https://instagram.com/thetalkingpint)  
**Founded by:** Riana & Sanika

---

## About

This is the official landing page for **The Talking Pint (TTP)** — Manipal's only science lecture series held in a bar. Built as a single HTML file with no external dependencies beyond Google Fonts.

---

## What's on the page

- Hero section with event teaser
- Upcoming events (Lecture 05 & 06)
- How It Works — 4-step format explainer
- Archive timeline of all past lectures
- Speakers grid
- Testimonials
- Newsletter signup
- pint.ai chat widget (local knowledge base, no external API)
- Footer with navigation and Instagram links

---

## Tech stack

| Layer | Detail |
|---|---|
| HTML | Single file, no framework |
| CSS | Custom, fully responsive (mobile/tablet/desktop) |
| Fonts | Bebas Neue, Fraunces, DM Sans, Space Mono via Google Fonts |
| JavaScript | Vanilla JS — no libraries |
| Chat | Hardcoded KB, rate limiting, injection protection |
| Hosting | GitHub Pages |

---

## Files in this repo

| File | Purpose |
|---|---|
| `index.html` | The entire website |
| `ttp-og-image.jpg` | Brand image used for social media link previews |
| `README.md` | This file |

---

## Deploying via GitHub Pages

1. Go to **Settings → Pages**
2. Under **Branch**, select `main` and `/ (root)`
3. Click **Save**
4. Wait 2–3 minutes — your live URL will appear at the top of the Pages settings

---

## Updating content

All content is in `index.html`. Common updates:

**Change event details** — search for `Lecture 06` or `Look at the Stars` to find the event cards and archive entry.

**Update chat widget answers** — find `const KB=[` in the script tag near the bottom. Each entry has a `rx` (keyword pattern) and `ans` (pre-written reply).

**Update testimonials** — search for `class="ttxt"` to find the three quote paragraphs.

**Update archive (Lectures 03 & 04)** — search for `class="tltitle">TBA` to find and fill in missing lecture titles.

**Change og:image or og:url** — find the `<meta property="og:` lines near the top of the file.

---

## Future improvements

- [ ] Wire newsletter to Mailchimp or ConvertKit
- [ ] Fill in Lecture 03 & 04 archive details
- [ ] Add real attendee testimonials
- [ ] Connect pint.ai to Anthropic API for live AI responses
- [ ] Custom domain (thetalkingpint.in)

---

## Security notes

- Chat widget uses `textContent` only for user input — never `innerHTML`
- 11-pattern prompt injection detection built in
- Rate limited to 6 messages per minute
- No API keys or credentials anywhere in this codebase

---

*Built with Claude (Anthropic) · March 2026*
