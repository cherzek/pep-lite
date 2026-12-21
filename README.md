# Pep Lite (by Rally)

**Pep Lite** is a lightweight, privacy-first Google Workspace Add-on for Google Sheets that helps K–12 educators manage PBIS points, classroom rewards, and student requests—with **zero external databases**, **zero student email addresses**, and a **100% Restricted, unpublished Google Sheet**.

---

## Key Features

- **Pure Form-Bridge Architecture:** One-click classroom initialization creates 5 structured spreadsheet tabs (`Settings`, `Roster`, `Point_Log`, `Rewards_Menu`, `Pending_Requests`) and an automated companion Google Form (`setCollectEmail(false)`) with an installable `onFormSubmit` trigger.
- **Native `CardService` Teacher Console:** Branded Google Classroom-styled side panel inside Google Sheets for awarding points, managing the **Approval Queue**, viewing the **Top 10 Leaderboard** and **Recent Point History**, and managing the **Rewards Store Menu**.
- **Approval Fulfillment & PNG Reward Vouchers:** Approved redemptions move into a collapsible **Approved Redemptions (To Fulfill)** checklist with one-click **Mark Fulfilled** and **Voucher ↗** buttons. Vouchers render locally in the browser via HTML5 Canvas (`voucher.html`) with **Copy Image** and **Download PNG** actions—requiring zero extra OAuth scopes.
- **Google Classroom Blue Student Console (`student.html`):** Static web portal hosted on GitHub Pages that supports both individualized **Magic Links** and manual **Student ID + 5-digit PIN** sign-in.
  - First-login custom 5-digit PIN claims with a post-claim **Copy Updated Magic Link** banner (`Ctrl+D` / `Cmd+D` bookmark-ready).
  - Live reward dropdown & point balance display (auto-disabling unaffordable rewards).
  - Persistent **History** tab combining browser `localStorage` with compact `rd` recent-decision status updates (`Pending`, `Approved`, `Fulfilled`, `Denied`).

---

## Project Structure

```text
pep-lite/
├── PepLiteAddOn.gs   # Google Workspace Add-on (CardService + Form trigger bridge)
├── student.html      # Student Console (hosted on GitHub Pages)
├── voucher.html      # Local HTML5 Canvas PNG reward voucher generator
├── help.html         # Educator quick start & FAQ guide
├── privacy.html      # Privacy policy (FERPA & NY EdLaw 2-d aligned)
└── icon-128.png      # Add-on branding icon
```

---

## OAuth Scopes Used

Pep Lite strictly limits itself to three Google Apps Script scopes:

- `[https://www.googleapis.com/auth/spreadsheets](https://www.googleapis.com/auth/spreadsheets)` — Create and manage the classroom ledger tabs in the educator's own Restricted Google Sheet (including asynchronous `onFormSubmit` updates).
- `[https://www.googleapis.com/auth/forms](https://www.googleapis.com/auth/forms)` — Auto-create the private companion Google Form bridge (`setCollectEmail(false)`) during classroom initialization.
- `[https://www.googleapis.com/auth/script.scriptapp](https://www.googleapis.com/auth/script.scriptapp)` — Register the installable `onFormSubmit` trigger automatically so teachers do not need to configure triggers manually.

No Drive, Gmail, email-sending, or external database scopes are requested.

---

## Setup & Deployment

1. **GitHub Pages:** Host `student.html`, `voucher.html`, `help.html`, `privacy.html`, and `icon-128.png` at `[https://cherzek.github.io/pep-lite/](https://cherzek.github.io/pep-lite/)`.
2. **Apps Script:** Deploy `PepLiteAddOn.gs` as a Google Workspace Add-on for Google Sheets (using `onHomepage` as the homepage trigger).
3. **Classroom Use:**
   - Open a blank Google Sheet and launch **Pep Lite by Rally** from the right-hand side panel.
   - Enter your Display Name, Class Name, and Period, then click **Initialize Classroom & Open Console**.
   - Add student IDs and names to Columns A–C of `Roster`, then click **Generate Student PINs & Magic Links**.
   - Share either the **General Student Console** link or each student's individualized **Magic Link** from Column E.

---

## License & Support

© 2026 Charles Herzek. All rights reserved.  
Support & Marketplace inquiries: **cherzek@gmail.com** • [cherzek.github.io](https://cherzek.github.io)
