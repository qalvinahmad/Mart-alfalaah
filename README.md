<p align="center"><img src="media/icon.png" width="112" alt="Mart Roudhotul Jannah icon"></p>

<h1 align="center">Mart Roudhotul Jannah</h1>

<p align="center">A point-of-sale web app for a boarding school's mini mart. Students pay with their pocket-money wallet by face scan, with a phone code, or in cash.</p>

<p align="center"><img src="media/promo.gif" width="720" alt="Tour of the cashier, payment, products and sales screens"></p>

> This is a public showcase. The source code is kept in a private repository.

## What it does

The mart shares one database with the school's other apps (management, classes, permits and more). A camera at the mart door recognizes students as they walk in. Each student then appears in the cashier's queue with their class and wallet balance.

- **Cashier:** a queue of students who have entered, a product grid with barcode-scanner input, a cart with stock checks, and a running total.
- **Four ways to pay:**
  - face scan against the student's wallet;
  - an 8-character code from the student's phone app;
  - cash, with quick amounts and change;
  - manual charge, for managers only.
- **Door screen:** a camera view and a welcome message with the student's name and balance. The message disappears after a few seconds so it does not stay on a public screen. Students can hide their balance; the server then never sends it to this app.
- **Products:** prices, barcodes, categories, stock adjustments with a reason, and items that are not counted.
- **Daily sales:** totals split into wallet and cash in the drawer, and voids with a reason, which return the wallet money and the stock.
- **Roles:** cashier, administration office, principal, foundation, admin and superadmin. Only managers can edit products or charge manually.

## Screenshots

All names, products and amounts below are **sample data**. The interface is in Indonesian.

| | |
|---|---|
| ![Cashier with the student queue and cart](media/previews/01-cashier.png) | ![Cash payment with change](media/previews/02-cash-payment.png) |
| ![Product list with stock](media/previews/03-products.png) | ![Daily sales](media/previews/04-daily-sales.png) |
| ![Cashier on a phone](media/previews/05-mobile.png) | ![Sign in](media/previews/06-sign-in.png) |

A short video is also available: [media/promo.mp4](media/promo.mp4).

## Tech stack

| Part | Stack |
|---|---|
| Front end | React 18, React Router, Tailwind CSS, Vite |
| Backend | Supabase (Postgres functions, row-level security, auth) |
| Face recognition | face-api.js (MIT) in the browser for detection and descriptors; matching happens in the database |
| Hosting | Vercel |

## Privacy

Face matching runs against descriptors stored by the school, not against photos. Student balances that are marked hidden are never sent to the mart app. The door screen clears each greeting after a few seconds.
