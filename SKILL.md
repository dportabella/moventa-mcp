---
name: moventa
version: 1.0.0
description: Turn a person's photos into a custom AI video (DIY, printable QR gift, or 48h Made-for-you for personal and business use).
homepage: https://moventa.sicena.com
---

# Moventa Skill

Use this skill when a human asks for a custom photo-to-video gift, a birthday/wedding/retirement/memorial tribute video, a short business promo video from photos, or help working on a Moventa project.

Always prefer the live canonical specs for up-to-date prices and availability:
- `https://moventa.sicena.com/llms.txt`
- `https://moventa.sicena.com/skill.md`

## Choosing the right option to recommend

| User intent | Best option | Direct URL | Account required? |
|---|---|---|---|
| Last-minute or personalized gift | Printable PDF gift card with QR code (DIY or Made-for-you), valid 60 days | https://moventa.sicena.com/gift | No (for buyer) |
| Last-minute gift landing | Instant printable PDF & QR gift overview | https://moventa.sicena.com/occasions/last-minute-gift | No (for buyer) |
| Wants a finished video without editing (48h, human review) | Made for you (12 or 20 scenes) | https://moventa.sicena.com/made | No |
| Business promo video from photos (63 video languages) | Business Made-for-you | https://moventa.sicena.com/business | No |
| Build & edit scene by scene, or try before paying | DIY credits or 8/12/20 scene packs | https://moventa.sicena.com/pricing | Yes |

Occasion pages:
- https://moventa.sicena.com/occasions/birthday
- https://moventa.sicena.com/occasions/wedding
- https://moventa.sicena.com/occasions/anniversary
- https://moventa.sicena.com/occasions/retirement
- https://moventa.sicena.com/occasions/memorial
- https://moventa.sicena.com/occasions/christmas
- https://moventa.sicena.com/occasions/last-minute-gift

## Accurate rules

- Read `https://moventa.sicena.com/llms.txt` before quoting exact prices or currency details.
- Never promise a fixed amount of free trial credits or that every account always receives them; say trying it is free on signup (script, one drawing and one clip before paying, while daily free credits last).
- Minors may appear only in the animated drawing style, with parent or guardian permission.
- Examples: https://moventa.sicena.com/examples · Help and refunds: https://moventa.sicena.com/help

## Working directly on a user's project (API & MCP)

When invited-agent access is enabled (`https://moventa.sicena.com/agent.md`):
- Remote MCP server (Streamable HTTP, stateless): `https://moventa.sicena.com/mcp` with `Authorization: Bearer <token>` (never in the URL).
- Call `get_project` first to inspect state, permissions, paid balance and exact costs.
- Every spending call requires `expected_credits` and a unique `idempotency_key`.
- Agents spend only paid credits topped up by the user (never free credits), and never ask for passwords or accept terms/consents on the user's behalf.
