# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Blak Ginja family members and staff generating client invoices quickly on a phone or laptop right after a website order request (`blakginja.com`) or a WhatsApp/phone inquiry, so they can send a clean PDF back the same day over WhatsApp or email.

## Product Purpose

`invoice.blakginja.com` is Blak Ginja's internal, browser-based invoice creator. Staff enter client details, select drinks, snacks, services, or mobile bar packages, type rates and discounts, and export a branded full-A4 PDF invoice (or print) with zero backend, zero accounts, and no data leaving the device.

## Positioning

- **Built around Blak Ginja's real order shapes.** Supports both itemized **Bulk order** invoices (drinks priced per size, snacks, services, custom lines) and guest-based **Mobile bar** invoices (packages priced per guest with included drinks, snacks, and services ticked per package).
- **Pre-loaded with Blak Ginja truth.** Ships with the house catalog, standard payment instructions, and Booking & Payment Terms built in so an invoice takes seconds to assemble.
- **Offline-capable PWA.** Installable on phone or desktop and works without an internet connection after the first visit.

## Operating Context

- **Inquiry-to-invoice workflow:** Customers request quotes on `blakginja.com` or message on WhatsApp/phone; staff open the invoice creator, fill in items and rates, export the PDF, and send it back to the client.
- **Zero-backend privacy & planned access gate:** Everything runs locally in the browser. Currently hosted on GitHub Pages (`Dominic2000code`), with planned migration to Cloudflare Pages protected by Cloudflare Access (Zero Trust) for private staff use.
- **Offline service worker:** `sw.js` precaches the app shell and caches `html2pdf.js` on first PDF download. Every code change must bump `CACHE_VERSION` in `sw.js` and keep `APP_SHELL` current.
- **Linked legal terms:** Invoice terms point clients to Blak Ginja's full terms at `https://blakginja.com/terms`.

## Capabilities and Constraints

- **Zero-build ES modules:** Plain `index.html`, modular ES files in `js/` (`config.js`, `state.js`, `calc.js`, `actions.js`, `storage.js`, `pdf.js`, `events.js`, `render/`), and modular CSS in `css/` (`base.css`, `components.css`, `responsive.css`, `print.css`). No bundler or backend server.
- **Single currency & no tax/VAT:** All amounts use Ghana cedis (`₵`, GHS) with fixed-amount or percentage discounts. No tax or VAT lines.
- **Manual per-invoice pricing:** There is no fixed price list; rates are entered per invoice because prices vary with season and order size.
- **No cloud accounts or saved invoice history:** Only the last issued invoice number and active mode persist in `localStorage` under `blakginja_last_invoice_no` and `blakginja_mode` (keys must never be renamed so users keep their counter).
- **Catalog (`js/config.js`):**
  - Drinks: Sobolo, Lamugin, Aliha, Ginger, Pineapple & Ginger, Pineapple Juice, Pineapple & Mint, Tropical (mango, orange, and pineapple), Beetroot, Watermelon & Beetroot, Mint Drink in `350ml`, `1L`, `1.5L`, `5L`, `25L`.
  - Snacks: Poolo, Dzowee, Agbelikaklo, Kulikuli, Nkatie cake.
  - Services: Transport, Service charge (plus Bar setup and Cups, plates & straws in Mobile bar mode), plus custom line items and custom sizes/packages.
- **Payment defaults:** Editable fields pre-filled for Mary Bluawofogbe (`+233 55 518 1595` Mobile Money, `CAL Bank` account `1400009574281`).
- **Fixed Booking & Payment Terms on every invoice:**
  1. **Lead Time & Deposit:** 50+ bottles require at least 5 days' notice; mobile bar bookings for 50+ guests require at least 10 days' notice; non-refundable 50% deposit required to confirm and begin sourcing/preparation.
  2. **Balance Payment:** Remaining 50% due on delivery day for bulk orders, or one day before the event date for event bookings, with final settlement completed within 3 days after the event date.
  3. **Rush Orders:** Orders with less than required notice are subject to availability and attract an additional rush fee.
  4. **Rescheduling:** Deposits are non-refundable; bookings may be rescheduled once with advance notice, subject to availability.
  5. **Acceptance:** Deposit payment or written confirmation constitutes acceptance of invoice terms and `blakginja.com/terms`.
- **Full-A4 PDF requirement:** Exported PDFs must always capture the full `794px` A4 layout (`html2canvas`: `scrollX: 0, scrollY: 0, windowWidth: 794, x: 0` in `js/pdf.js`), never the phone preview layout, and keep typical 1–3 item and single-package Mobile bar invoices on one A4 page.

## Brand Commitments

- **Blak Ginja** ("Cocktails · Juices · Farm"), based in Accra, Ghana (`+233 55 518 1595`, `blakginja@gmail.com`).
- Brand assets live at root: `logo.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `site.webmanifest`.
- Tone is plain, direct, and consistent with `blakginja.com`.

## Evidence on Hand

- Real product catalog (`js/config.js`), real logo (`logo.png`) and PWA icons, real business contact and payment details (`js/state.js`), and real Booking & Payment Terms (`index.html`).
- No sample customer records, fake invoices, or fabricated fixed prices.

## Product Principles

1. **Fast from inquiry to PDF.** Staff should go from opening the page on a phone or laptop to downloading a client-ready PDF in seconds.
2. **Private and zero-maintenance.** No login database or server dependency; data stays on the device and works offline in Accra on flaky connections.
3. **One invoice, always A4.** Mobile preview adapts for reading and editing, while PDF and print output always deliver a consistent A4 document.
4. **Flexible rates, firm terms.** Line-item rates stay manual per quote, while payment instructions and Booking & Payment Terms are always clear and consistent.

## Accessibility & Inclusion

- Minimum 44px touch targets and 16px input font size on coarse-pointer (phone) screens to prevent iOS Safari zoom-on-focus.
- Visible keyboard focus indicators and reduced-motion support (`prefers-reduced-motion`).
