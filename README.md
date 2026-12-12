# Splitly: Expense & Split-Bill Tracker
 
A responsive, installable expense tracker with shared group bills, UPI payments and automatic payment reminders. Built with vanilla JavaScript, Supabase and Vercel. No build step and no framework.
 
**Live demo:** https://splitly-three-psi.vercel.app/
 
 
## Screenshots
 
| Dashboard | Ledger |
|---|---|
| ![Dashboard](docs/dashboard.png) | ![Ledger](docs/ledger.png) |
 
| Group bill with custom amounts | "You owe" card on a friend's phone |
|---|---|
| ![Group bill](docs/group.png) | ![You owe](docs/owe.png) |
 
## Features
 
**Personal expenses**
- Add, edit and delete expenses and income across 13 categories, including **Others**
- Editable monthly budget on the dashboard, with live "left to spend" and over-budget warning
- Category breakdown bar and a spending-by-day chart
- Search, filter (month, category, type) and sort (date, amount)
- Dark mode that follows the phone's setting
 
**Group splits**
- Create groups and add members with their mobile numbers
- Split a bill equally or with a **custom amount per person**; paise are shared out exactly and shares must add up to the total
- Pick members from phone contacts (Android Chrome) or reuse names from earlier bills
- Friends who sign up with the same number see a **"You owe"** card on their own phone
- Everyone in a bill can see who has **Paid** or is **Pending**, live and without extra alerts
 
**Payments and reminders**
- **Pay** button opens GPay, PhonePe, Paytm or any UPI app with the amount and note pre-filled
- The bill owner marks shares as paid; the payer gets a "Payment confirmed" alert
- A scheduled database job (`pg_cron`) checks every hour and sends a reminder alert to anyone unpaid for 10 hours or more, such as "Hey Priya, you owe Blessy ₹30 for Dinner"
- The owner can also send the reminder on WhatsApp or SMS in one tap
 
**App**
- Installable as a PWA (home-screen icon, full-screen, works offline for the interface)
- Email and password accounts through Supabase Auth
 
## Tech stack
 
| Area | Choice |
|---|---|
| Front end | HTML, CSS, vanilla JavaScript (single page, event delegation) |
| Database and auth | Supabase (PostgreSQL, Auth, Realtime) |
| Security | Row-Level Security policies so users only see their own groups and bills |
| Scheduling | `pg_cron` calling a PostgreSQL function every hour |
| Hosting | Vercel |
| PWA | Web manifest and service worker |
 
## How it works
 
- **Money is stored as integer paise**, never decimals, so there are no floating-point errors when splitting bills.
- **Summaries are derived**, not stored. Totals, category shares and charts are recalculated from the transactions on every draw.
- **Row-Level Security** decides who can read a bill: its owner, or anyone whose registered phone number appears on one of its shares. Only the owner can edit a bill or mark shares as paid.
- **Triggers** create alerts for new bills and confirmed payments. A scheduled function creates the 10-hour reminders.
- **Realtime** subscriptions refresh the screen when a bill, share or alert changes.
- Saved data is validated when loaded, so a corrupted local save cannot crash the app.
 
## Run it yourself
 
1. Create a free project at [supabase.com](https://supabase.com).
2. In the SQL Editor, run `setup.sql` once (creates tables, security rules, triggers and the hourly reminder job). If the last two lines fail, enable **pg_cron** under Database, Extensions and run them again.
3. In Authentication, Providers, Email, turn off **Confirm email** while testing.
4. Put your **Project URL** and **publishable key** in `config.js`. Never use the secret or service_role key in the front end.
5. Serve the folder with any static host (for example `npx serve`) or deploy it to Vercel.
 
## Known limitations
 
- Alerts appear inside the app (and as browser notifications if allowed). They are **not** SMS or push messages to a closed phone. Real push would need Web Push or an SMS provider.
- The app cannot confirm that a UPI payment succeeded. The bill owner marks shares as paid.
- The contact picker works only on Android Chrome, on a secure page that is not embedded.
- The reminder interval (10 hours) is set inside the database function, and the job runs once an hour.
- The personal expense ledger is stored on the device, while groups, bills and alerts are stored in Supabase.
 
## Possible next steps
 
- Web Push notifications through a Supabase Edge Function
- Syncing the personal ledger to the database
- Settle-up suggestions that reduce the number of payments in a group
 
## Author
 
Arul Blessy S R
 