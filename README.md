# Global-Village-Apartments-
GLOBAL VILLAGE WEBSITE

website/   upload the CONTENTS of this folder to your web host (often public_html).
           index.html, booking.html and the images folder must stay together.
database/  do NOT upload to the web host. These are for Supabase.

TO COPY CODE: open a file in a plain text editor (VS Code, or TextEdit in plain text mode), Select All, Copy.

PUBLISH
1. Back up your current website first. Check whether it uses its own database or management system.
2. Delete the sample guests (see below).
3. Upload, then test on a phone and a computer: photos, language button, Book now, logins.

CONNECT SUPABASE (logins, rooms, bills, booking requests)
1. Create a project. In SQL Editor run, in order: setup.sql, guests.sql, bills.sql, bookings.sql.
2. Turn off public sign-ups. Add users under Authentication, then give each a role (last lines of setup.sql).
3. Put the project URL and public anon key into SB_URL and SB_KEY in BOTH index.html and booking.html.
   Never put the service_role key in these files.
4. Email/SMS: deploy notify.ts as an Edge Function named notify, JWT verification off.
   Add secrets HOOK_SECRET, RESEND_KEY, MAIL_FROM, AT_USER, AT_KEY.
   Add a Database Webhook on UPDATE of bookings that calls it with header x-hook-secret.

DELETE THE SAMPLE GUESTS before publishing (index.html)
- In loadGuests: remove everything from "const names=" up to the next "try{guests=".
- In loadBills: remove everything from "const t=" up to the next "try{charges=".
- In the line starting "if(!db){booked=", change the list of rooms to {}.
