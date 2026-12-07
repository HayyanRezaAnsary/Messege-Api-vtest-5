MESSEGE API v3.4 — link your WhatsApp (QR), send, bulk, auto-reply, admin panel
==============================================================================
Upload server.js and package.json to the top level of your GitHub repo (replace the old ones).

!! BUILD COMMAND CHANGED !!
Render -> your service -> Settings -> Build Command:   npm install      (it used to be "echo ok")
Start Command stays:   node server.js     (Node 20+; Render's default is fine)
If you forget, the site still works but the dashboard says "The WhatsApp library isn't installed".

VERIFICATION CODE NOT ARRIVING?  (read this first)
FASTEST FIX — sign in without any email:
  In Render -> Environment set  ADMIN_EMAIL = your email   and   ADMIN_PASSWORD = a strong password (8+ chars).
  Redeploy, open /login and sign in with them. No code needed. The admin account is recreated on every start, so it
  also survives Render wiping its disk. Then go to Admin panel -> Email delivery and use "Send test email to me".
WHY MAIL DOESN'T ARRIVE (most common): Brevo ACCEPTS mail from a sender it hasn't verified and then silently drops it.
  The server now checks this at startup. In Render -> Logs look for these lines:
    [EMAIL CHECK] OK ...          sender is verified, good
    [EMAIL CHECK] PROBLEM ...     tells you exactly what to fix in Brevo (add/verify contact@rangberang.in, or authenticate the domain)
    [EMAIL SENT] accepted by Brevo (id ...)   the request worked; if nothing arrives check Brevo -> Transactional -> Logs + spam
    [EMAIL FAILED] ... | Code: 123456         the request failed; the reason is in the same line
    [FIRST SIGN-UP CODE] you@x.com | Code: 123456   printed for the very first sign-up (before any admin exists) so you can't get locked out
  Codes for later users are never printed in logs.
IF A USER STILL CAN'T GET A CODE: Admin panel -> Users -> "Verify" next to their Pending account (marks the email verified
  by hand; they then sign in with the password they chose). Only do this for people you know.
Codes can be re-sent only once every 45 seconds, so wait a minute before trying again.

WHAT'S NEW IN 3.3
- No more Meta Cloud API / tokens / templates. Every person links THEIR OWN WhatsApp number, like WhatsApp Web:
    Dashboard -> Link device -> scan the QR code in WhatsApp -> Settings -> Linked devices -> Link a device.
    On the same phone? Use "Get linking code" (link with phone number) instead of the QR.
- Send message, Bulk messaging (CSV, {name} personalisation, spaced-out sending, stop button), Auto-reply
  (keyword rules + default reply, one-to-one chats only) and a per-user API key for the REST API.
- Admin panel shows who has a linked WhatsApp. Disabling a user stops their session; deleting a user unlinks and wipes it.
- Verification emails are sent from  contact@rangberang.in  by default (see "Email" below).

ROLES (unchanged)
First account to sign up and verify = ADMIN (lands on /admin). Everyone after = regular USER (dashboard only).
Set ADMIN_EMAIL to your email so only you can become the admin. Admin panel: users, disable/delete, sign-ups on/off, email test.

EMAIL — sender is contact@rangberang.in
Set BREVO_API_KEY in Render (Brevo -> SMTP & API -> API Keys). Then in Brevo:
  1. Senders, Domains & IPs -> Senders -> add contact@rangberang.in and click the verification link they send.
  2. Strongly recommended: Domains -> add rangberang.in and add the DKIM/SPF DNS records Brevo shows (stops mail landing in spam).
  3. Security -> Authorised IPs -> deactivate IP blocking (Render's IP changes).
If you previously set EMAIL_FROM in Render it still wins — delete it, or set it to:  Messege Api <contact@rangberang.in>
Check it any time: Admin panel -> Email delivery -> "Send test email to me" (shows the real reason if it fails).

SAFETY LIMITS (protect your number from WhatsApp bans)
- This uses WhatsApp's "linked devices" feature. It is NOT the official Business API, so WhatsApp can restrict
  numbers that send spam. Only message people who opted in; honour opt-outs.
- Bulk: max 100 per batch, one message at a time with a 4-9 second pause, max 10 batches/hour.
- Daily cap per user: 300 messages / 24h. Single sends: 30/minute.
- Tune with env vars: WA_DAILY_LIMIT, WA_MIN_DELAY_MS, WA_MAX_DELAY_MS, MAX_LINKED_DEVICES (default 25 users).
- Open WhatsApp on the phone at least every ~2 weeks or WhatsApp logs linked devices out (users then just relink).

REST API (Dashboard -> API & key)
Create a key, then:  curl -X POST https://YOUR-DOMAIN/api/messages -H "Authorization: Bearer mg_..." -H "Content-Type: application/json" -d '{"to":"919876543210","body":"Hello"}'
Also: POST /api/bulk, GET /api/bulk/status, POST /api/bulk/stop, GET /api/wa/status. Keys only work for these endpoints.
Keep keys server-side; never put one in public browser code.

SAVED DATA — IMPORTANT ON FREE RENDER
Accounts AND linked WhatsApp sessions are stored in files (DATA_DIR, default ./data). Render's FREE plan wipes files on
every redeploy/restart, so everyone would have to relink and the next sign-up could become admin (set ADMIN_EMAIL!).
For a real deployment add a Render Disk (paid) mounted at /var/data and set DATA_DIR=/var/data.
Linked sessions are credentials for a WhatsApp account: keep the disk private.

ENVIRONMENT VARIABLES
ADMIN_EMAIL, ADMIN_PASSWORD, BREVO_API_KEY (or RESEND_API_KEY), DATA_DIR, SESSION_SECRET (long random text)
Optional: EMAIL_FROM, ALLOWED_EMAILS, ALLOW_PUBLIC_SIGNUP, WA_DAILY_LIMIT, WA_MIN_DELAY_MS, WA_MAX_DELAY_MS, MAX_LINKED_DEVICES
No longer used: WHATSAPP_TOKEN, PHONE_NUMBER_ID, GRAPH_API_VERSION.

IF LINKING MISBEHAVES
- WhatsApp changes its protocol often. package.json uses the latest @whiskeysockets/baileys on every deploy so it stays
  compatible; if a new release ever breaks something, pin an older version in package.json and redeploy.
- Check Render -> Logs. "WhatsApp library loaded" should appear at startup.

Pages: /  /login  /app (dashboard)  /admin (admin only)  /healthz
