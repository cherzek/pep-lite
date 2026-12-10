# 📣 Pep Lite (by Rally)

**Pep Lite** turns any Google Sheet into a lightweight, real-time Positive Behavioral Interventions and Supports (PBIS) point tracker and classroom rewards store—built for teachers, co-teaching pairs, and Chromebook classrooms.

---

## ✨ Key Features

* **Teacher-Owned Data:** All student rosters, point logs, and reward menus remain exclusively inside your own Google Sheet.
* **Built for Co-Teaching:** Multiple educators can award points simultaneously from phones, tablets, or laptops using a shared **Teacher PIN**.
* **Zero Student OAuth Friction:** Students sign in using their **Roster Name + 4-digit PIN** rather than Google OAuth credentials, avoiding district login blocks.
* **Student Store & Self-Claims:** Students browse available classroom rewards, redeem earned points, submit self-claims for positive contributions, and view their activity alongside a privacy-safe Top 5 leaderboard.

---

## 🚀 Quick-Start Setup for Educators

1. **Install the Add-on:** Install **Pep Lite by Rally** from the Google Workspace Marketplace.
2. **Initialize Your Sheet:** Open a blank Google Sheet and click **Extensions > Pep Lite by Rally > Format Sheet & Get Links**. This generates your `Settings`, `Roster`, `Point_Log`, `Rewards_Menu`, and `Pending_Requests` tabs with live `SUMIFS` balance formulas.
3. **Add Your Roster:** Enter your students' **Student ID**, **First Name**, **Last Name**, and a **4-digit Student PIN** in Columns A–D of the `Roster` tab (leave Columns E–G untouched—they calculate automatically).
4. **Share Your Links:**
   * Bookmark the **Teacher Portal Link** on your phone or classroom computer and sign in with your **Teacher PIN** (found in the `Settings` tab).
   * Post the **Student Portal Link** to Google Classroom so students can check balances and redeem rewards.

---

## 📂 Repository Files

* `teacher.html` — Mobile- and desktop-friendly portal for awarding points, approving student requests, and managing store inventory.
* `student.html` — Student-facing rewards store, point-claim form, transaction history, and Top 5 leaderboard.
* `privacy.html` — Privacy policy and Google API Services User Data compliance documentation.

---

© 2026 Charles Herzek. All rights reserved. • Built for the Bronx & Westchester Educational Community
