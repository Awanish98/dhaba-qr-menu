<div align="center">

# 🔥 Dhaba QR Menu & Table Ordering

**A zero-backend, mobile-first QR menu and WhatsApp table-ordering system built for local dhabas, cafes, and food stalls.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Open_Menu-ff6b1a?style=for-the-badge)](https://awanish98.github.io/dhaba-qr-menu/)
[![Table 5 Demo](https://img.shields.io/badge/Try_Table_5-%3Ftable%3D5-ffb800?style=for-the-badge)](https://awanish98.github.io/dhaba-qr-menu/?table=5)
[![Stack](https://img.shields.io/badge/HTML%20%7C%20CSS%20%7C%20JS-Single%20File-22c55e?style=for-the-badge)](#project-structure)

</div>

---

## Why I Built This

Most QR menu tools charge monthly subscriptions, force customers to sign up, or break on slow mobile data. I wanted something a small dhaba or restaurant owner can actually run **for free**:

- Customers scan the QR code on their table, pick dishes, and send a formatted order straight to the kitchen's **WhatsApp**.
- The shop owner updates dishes, prices, or stock from a **Google Sheet** on their phone — no code edits needed.
- While waiting for food, couples and friends can play quick **2-player games** on the same phone.

---

## What's Inside

- **Automatic Table Detection**: Open `?table=5` and the header locks onto `Table 5`. Open the base link without params and it defaults to `Takeaway`.
- **WhatsApp Order Formatting**: Tapping **Order on WhatsApp** opens `wa.me` with a clean itemized bill:
  ```text
  *NEW ORDER - TABLE 5*

  1x Paneer Tikka - ₹220
  2x Butter Naan - ₹100

  Total: ₹320
  ```
- **No-Code Google Sheets Sync**: Link any public Google Sheet. Works both with standard headers (`category, name, price, veg, desc, available`) and simple two-column sheets (`chicken do pyaza | rs - 300`), automatically inferring category and Veg/Non-Veg status.
- **Fast Search & Veg-Only Filter**: Live search bar, Veg-only toggle switch, and category tabs (`Starters`, `Main Course`, `Breads`, `Beverages`).
- **2-Player Table Games (Pass & Play)**:
  - **Tic-Tac-Toe** with live scoreboard
  - **Stone Paper Scissors** (secret turn-by-turn pass-and-play)
  - **Dhaba Spin Wheel** with fun table prompts
- **Google Review Prompt**: Built-in review card and post-order nudge to collect 5-star reviews.
- **Print-Ready QR Sheet**: Includes `qr-print-sheet.html` and pre-generated PNGs for `Takeaway` + `Table 1` to `Table 10`.

---

## Project Structure

```text
dhaba-qr-menu/
├── index.html             # Complete single-file web app (UI, cart, games, sheet sync)
├── menu-template.csv      # Ready-to-import Google Sheets menu template
├── qr-print-sheet.html    # Printable A4 sheet with all Table QR tent cards
├── qr-codes/              # Generated QR PNGs (takeaway.png, table-1.png ... table-10.png)
└── jordan-crown-logo.png  # Footer emblem
```

---

## Quick Setup (2 Minutes)

1. **Clone or fork this repo** and enable **GitHub Pages** (`Settings → Pages → main / root`).
2. **Set your WhatsApp number** in `index.html`:
   ```js
   const WHATSAPP_NUMBER = "919415848436";
   ```
3. **Connect your Google Sheet (optional)**:
   - Import `menu-template.csv` into Google Sheets (or just list `Dish Name | Price`).
   - Set **Share → Anyone with the link (Viewer)**.
   - Paste the sheet URL into `GOOGLE_SHEET_URL` in `index.html`.
4. **Add your Google Review link** in `GOOGLE_REVIEW_URL` inside `index.html`.
5. **Print QR codes**: Open `qr-print-sheet.html` in Chrome and hit `Ctrl + P` → Save as PDF or Print.

---

<div align="center">

Made with ❤️ by <a href="https://jordan9.netlify.app/"><strong>Awanish Kumar</strong></a>

</div>
