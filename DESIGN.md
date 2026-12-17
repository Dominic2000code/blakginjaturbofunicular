---
name: Blak Ginja Invoice Creator
description: A warm, ledger-like invoice tool for a small cocktails, juices and farm-produce business in Accra.
colors:
  ginger-root: "#D97706"
  burnt-ginger: "#A65800"
  burnt-ginger-deep: "#874600"
  garden-leaf: "#3A6B1A"
  ledger-ink: "#1C1C1C"
  field-loam: "#5A5548"
  smoke-on-ink: "#D0C8BC"
  sheet-white: "#FFFFFF"
  cream-paper: "#FAF7F2"
  counter-linen: "#F2EDE3"
  mode-track: "#F4EEE3"
  ginger-wash: "#FDF3E3"
  leaf-wash: "#EEF5E8"
  leaf-rule: "#C8DDB8"
  row-blush: "#FDFAF5"
  husk-border: "#E3D9C8"
  field-edge: "#978B77"
  pale-husk: "#EAE2D4"
  divider-linen: "#F0E9DC"
  table-rule: "#EDE8E0"
  tan-rule: "#D4B896"
typography:
  display:
    fontFamily: "'Playfair Display', Georgia, serif"
    fontSize: "38px"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "2px"
  headline:
    fontFamily: "'Playfair Display', Georgia, serif"
    fontSize: "28px"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.5px"
  title:
    fontFamily: "'Playfair Display', Georgia, serif"
    fontSize: "20px"
    fontWeight: 700
    lineHeight: 1.3
  wordmark-sm:
    fontFamily: "'Playfair Display', Georgia, serif"
    fontSize: "18px"
    fontWeight: 700
    lineHeight: 1.15
  closing:
    fontFamily: "'Playfair Display', Georgia, serif"
    fontSize: "16px"
    fontWeight: 400
    letterSpacing: "0.5px"
  item-title:
    fontFamily: "'DM Sans', Arial, sans-serif"
    fontSize: "15px"
    fontWeight: 600
  body:
    fontFamily: "'DM Sans', Arial, sans-serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: "'DM Sans', Arial, sans-serif"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.5
  field-label:
    fontFamily: "'DM Sans', Arial, sans-serif"
    fontSize: "12px"
    fontWeight: 500
  touch-input:
    fontFamily: "'DM Sans', Arial, sans-serif"
    fontSize: "16px"
    fontWeight: 400
  label:
    fontFamily: "'DM Sans', Arial, sans-serif"
    fontSize: "11px"
    fontWeight: 600
    lineHeight: 1.5
    letterSpacing: "1.6px"
  caption:
    fontFamily: "'DM Sans', Arial, sans-serif"
    fontSize: "11px"
    fontWeight: 600
    lineHeight: 1.5
    letterSpacing: "0.8px"
  marker:
    fontFamily: "'DM Sans', Arial, sans-serif"
    fontSize: "10px"
rounded:
  sm: "6px"
  md: "8px"
  lg: "10px"
  tab: "7px"
  pill: "999px"
spacing:
  xxs: "4px"
  xs: "6px"
  sm: "8px"
  md: "10px"
  lg: "12px"
  xl: "16px"
  xxl: "20px"
  sheet: "30px 44px"
components:
  button-primary:
    backgroundColor: "{colors.burnt-ginger}"
    textColor: "{colors.sheet-white}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: "13px 16px"
  button-primary-hover:
    backgroundColor: "{colors.burnt-ginger-deep}"
    textColor: "{colors.sheet-white}"
  button-add:
    backgroundColor: "{colors.burnt-ginger}"
    textColor: "{colors.sheet-white}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.sm}"
    padding: "8px 14px"
  button-secondary:
    backgroundColor: "{colors.sheet-white}"
    textColor: "{colors.ledger-ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.sm}"
    padding: "7px 12px"
  button-secondary-hover:
    backgroundColor: "{colors.ginger-wash}"
    textColor: "{colors.ledger-ink}"
  chip:
    backgroundColor: "{colors.sheet-white}"
    textColor: "{colors.ledger-ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.pill}"
    padding: "5px 12px"
  chip-hover:
    backgroundColor: "{colors.ginger-wash}"
    textColor: "{colors.burnt-ginger}"
  chip-selected:
    backgroundColor: "{colors.leaf-wash}"
    textColor: "{colors.garden-leaf}"
    rounded: "{rounded.pill}"
  input:
    backgroundColor: "{colors.sheet-white}"
    textColor: "{colors.ledger-ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.sm}"
    padding: "8px 10px"
  mode-tab-active:
    backgroundColor: "{colors.burnt-ginger}"
    textColor: "{colors.sheet-white}"
    rounded: "{rounded.tab}"
    padding: "9px 10px"
  invoice-sheet:
    backgroundColor: "{colors.sheet-white}"
    textColor: "{colors.ledger-ink}"
    padding: "{spacing.sheet}"
    width: "794px"
  table-header:
    backgroundColor: "{colors.ledger-ink}"
    textColor: "{colors.sheet-white}"
    typography: "{typography.label}"
    padding: "13px 16px"
---

# Design System: Blak Ginja Invoice Creator

<!-- impeccable:design-map -->
Name: Blak Ginja Invoice Creator
Colors: primary: ginger-root #D97706; secondary: garden-leaf #3A6B1A; neutral: ledger-ink #1C1C1C; primary: burnt-ginger #A65800; primary: burnt-ginger-deep #874600; neutral: field-loam #5A5548 (+15 more in the sidecar)
Fonts: Playfair Display (display, headline, title, wordmark-sm, closing); DM Sans (item-title, body, body-sm, field-label, touch-input, label, caption, marker)
Type sizes: display 38px, headline 28px, title 20px, wordmark-sm 18px, closing 16px, item-title 15px, body 14px, body-sm 13px, field-label 12px, touch-input 16px, label 11px, caption 11px, marker 10px
Spacing: xxs 4px, xs 6px, sm 8px, md 10px, lg 12px, xl 16px, xxl 20px, sheet 30px 44px
Radius: sm 6px, md 8px, lg 10px, tab 7px, pill 999px
North Star: "The Market Ledger"
Rules:
- The Readable Ginger Rule. Orange text smaller than 24px (or 18.7px bold) is always Burnt Ginger.
- The Warm Neutral Rule. Every neutral leans warm (yellow-brown hue, low chroma).
- The Two Voices Rule. Ginger marks action and money; Garden Leaf marks grouping, discounts and selection.
- The Serif Is the Signature Rule. Playfair appears only on brand and document moments: the wordmark, INVOICE, the client name, the Total and the thank-you line.
- The 11px Floor Rule. No functional text is smaller than 11px.
- The Small Caps Ledger Rule. Organize content with uppercase, letter-spaced 10–11px labels rather than larger headings or extra dividers.
- (+3 more)
Elevation:
- Paper lift: 0 8px 40px rgba(60,45,20,0.14)
- Table set-in: 0 2px 16px rgba(0,0,0,0.08)
- Docked bar: 0 -4px 20px rgba(60,45,20,0.12)
- Ginger hover: 0 2px 8px rgba(232,130,12,0.25)
- Active tab: 0 2px 6px rgba(232,130,12,0.35)
- Focus halo: 0 0 0 3px rgba(232,130,12,0.14)
Don't:
- Don't introduce corporate SaaS blue or cool-gray chrome.
- Don't go loud: no neon, saturated gradients or glows beyond the existing soft ginger halos.
- Don't drain the palette to cold black, white and gray monochrome; the warmth is the brand.
- Don't put Playfair Display on buttons, inputs or labels; it belongs to the brand and the document.
- Don't add shadows to editor cards or controls at rest; only the invoice sheet is lifted.
- Don't add a third accent color, or swap the ginger and leaf roles.
- Don't restyle invoice content with viewport media queries; use the `#preview-wrap` container query (see The PDF Stays A4 Rule).
- Don't set functional text below 11px.
Components (12): Buttons, Chips, Navigation (Mode toggle), Primary Button, Secondary Button, Text Input, Catalog Chip, Include Chip (selected), Mode Toggle, Line-item Card, Invoice Totals, Invoice Table (compact)
Map: css/base.css
Full: .impeccable/design-full.md (read a section when you need its detail)
