# Luna Bijuteri — Design System

Five references blended: Maison Margiela (achromatic gallery restraint, serif for names, tracked
uppercase micro labels), UY Studio (warm stone canvas, the photo is the card, square edges, no
ornament), Arsenijs Fabrica (whisper-thin oversized display type with negative tracking, one
chromatic note used only as punctuation, pill actions), INO jewellery (each piece floats like a
museum object in generous white space; wide-tracked uppercase micro type at one weight) and A-dam
(flat product shelf on a soft canvas; the announcement strip is the one saturated exclamation;
friendly pill controls). Luna's chromatic note is rose gold.

Mood: a jewellery atelier vitrine at golden hour. Porcelain walls, linen plinths, one rose-gold
glint. The products and the logo carry the colour; the interface stays a whisper.

## Colours

| Token | Value | Role |
|---|---|---|
| `--porcelain` | `#f7f2ee` | Page canvas (never pure white for the page) |
| `--paper` | `#fffdfb` | Raised surfaces: cart sheet, panel cards, inputs |
| `--linen` | `#ede4de` | Product photo plinth, section bands, hover fill |
| `--blush` | `#f3e1dc` | Announcement strip, selected chip, soft highlight |
| `--ink` | `#1d1817` | All text, icons, hairlines |
| `--stone` | `#7d706b` | Captions, metadata, helper text |
| `--hair` | `#ddd1ca` | 1px dividers and input borders |
| `--rose` | `#b0707a` | Rose gold: links, thin accents, price on hover, focus ring |
| `--rose-deep` | `#8e4f5a` | Filled primary action (WhatsApp order, Save). Only filled colour. |

Rules: rose gold is punctuation, never a background wash or gradient. One filled rose button per
view. Status colours (panel only) are muted pastels with dark text.

## Type

- **Display / names:** Cormorant Garamond 300–500. Hero 56–112px at weight 300, tracking -0.02em,
  line-height 0.95. Product names 18–20px weight 500, tracking -0.005em.
- **UI / body:** Jost 300–500 (Google Fonts). Body 15–16px weight 400, line-height 1.55.
- **Micro labels:** Jost 11–12px, weight 500, UPPERCASE, tracking 0.14em (categories, badges,
  section eyebrows, nav).
- No bold body text. Hierarchy from size, tracking and the serif/sans switch.

## Shape and space

- Radius 0 on images, product cards, sections. Pills (999px) only for buttons, chips and inputs in
  the storefront. Panel cards may use 4px.
- No box-shadows except the cart sheet / modal (one soft shadow `0 20px 60px rgba(29,24,23,.12)`).
- Hairline 1px `--hair` dividers instead of boxes.
- Section gap 96px desktop / 64px mobile. Grid gutter 2px between product photos on mobile,
  20px desktop. Max width 1240px.

## Components

- **Announcement strip:** `--rose-deep` fill, paper micro label, centred (A-dam's single exclamation). The only full-width colour on the page.
- **Header:** centred logo, micro-label nav, icons as 1.5px strokes.
- **Product card:** photo on `--linen` at 4:5, square edges, no border; the piece sits small in generous space (INO vitrine), never cropped edge to edge. Below: micro category,
  serif name, price in Jost. Badge (Yeni / Tükendi) as a micro label top-left on paper.
- **Primary button:** pill, `--rose-deep` fill, paper text, Jost 500 13px uppercase tracked.
- **Secondary:** pill, 1px ink border, transparent. Text links: ink with rose underline.
- **Motion:** fades and 8px rises, 500ms, ease-out. Image hover: slow 1.03 scale.
