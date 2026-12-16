# Farraj Agenda

Phone app for Farraj Transport's daily entries (events, checks, diesel, trips, odometer, start / parking, absences, maintenance).
Data is stored in the Farraj Supabase project and read by the Daily Registers Excel file (Data → Refresh All).

- One static page (`index.html`), installable on the phone (Add to Home Screen).
- Sign-in: staff accounts created in Supabase Authentication (`<firstname>@farraj.app`), linked in table `app_users`.
- The key in the page is the public "publishable" key; access is controlled by the database's row-level security.
