# Free Booking Automation

Personalized confirmation emails + Google Calendar events every time someone books on your Cal.com page. Automated. Free. No coding required.

Built with Cal.com + Gmail + Google Apps Script. No Zapier. No paid tools. Costs $0 to run.

---

## The Problem

Every free scheduling tool — Calendly, Cal.com, Google Calendar — sends the same generic confirmation email. The paid tiers charge $10-20/month to unlock custom emails.

That is a recurring fee for something you can build once and own forever.

This tool builds it for you.

---

## What It Does

Run the builder. Answer a few questions about your session types and what you want each email to say. It generates:

- A ready-to-paste Google Apps Script (`.gs` file)
- A step-by-step setup guide

Paste the script into Google Apps Script, connect your Cal.com webhook, done. Every booking triggers the right personalized email and adds the appointment to your Google Calendar — within seconds.

---

## What You Need (All Free)

| Tool | Cost | Link |
|------|------|------|
| Cal.com | Free | cal.com |
| Gmail | Free | gmail.com |
| Google Apps Script | Free | script.google.com |
| Google Calendar | Free | calendar.google.com |
| Python 3 | Free | python.org |

---

## Quickstart

```bash
# 1. Download or clone this repo
git clone https://github.com/ssiarules/free-booking-automation.git
cd free-booking-automation

# 2. Run the builder
python3 builder.py

# 3. Follow the prompts — takes about 5 minutes

# 4. Paste the generated .gs file into script.google.com
# 5. Follow the setup guide to deploy and connect Cal.com
# 6. Book a test appointment — email arrives within seconds
```

---

## How It Works

```
Client books on Cal.com
        ↓
Cal.com fires a webhook (BOOKING_CREATED)
        ↓
Google Apps Script receives it
        ↓
Script reads the event type name
        ↓
Routes to the correct email template
        ↓
Gmail sends personalized confirmation   ← client inbox within seconds
        ↓
Google Calendar event created           ← booking logged to your calendar
```

---

## Example Output

The builder generates a script like this (simplified):

```javascript
function doPost(e) {
  const payload = JSON.parse(e.postData.contents);
  const eventTitle = payload.payload.title.toLowerCase();
  const name = payload.payload.attendees[0].name;
  const email = payload.payload.attendees[0].email;

  if (eventTitle.includes('discovery call')) {
    sendDiscoveryCallConfirmation(email, name, date, time);
  } else if (eventTitle.includes('strategy session')) {
    sendStrategySessionConfirmation(email, name, date, time);
  }
}
```

Each email function is fully customized with your content, your name, and your sender label.

---

## Building on Top of It

The generated setup guide covers all of these. Short version:

**Add a new session type**
Add a new function + one routing line in `doPost()`. Re-deploy.

**Add a Google Drive link**
One line in the email body. Re-deploy.

**Send from a custom domain**
Change the `from` field to `you@yourdomain.com` (requires Google Workspace).

**Log bookings to a Google Sheet**
Two lines in `doPost()` using `SpreadsheetApp`. Tracks every booking automatically.

**Add SMS alerts to yourself**
Use `UrlFetchApp` to hit a Twilio or Pushover endpoint after each booking.

Full instructions in the generated `setup-guide-[yourname].md`.

---

## Roadmap

Features planned for future versions:

- **SMS confirmation to client** — text the client a confirmation immediately after booking (Twilio)
- **SMS alert to you** — get notified on your phone every time someone books
- **Automated reminders** — 24-hour and 1-hour reminder emails sent automatically before the session
- **Cancellation handling** — custom email when a booking is cancelled or rescheduled
- **Booking log to Google Sheets** — every booking appended to a spreadsheet automatically
- **Multi-host routing** — different confirmation emails depending on which team member was booked
- **HTML email support** — styled emails instead of plain text

Follow updates: [johnsonjoseph2.substack.com](https://johnsonjoseph2.substack.com)

---

## Re-Running the Builder

If you want to update your emails, edit your saved config file and re-run:

```bash
python3 builder.py --config config-yourname.json
```

Regenerates both the script and setup guide. Re-deploy in Google Apps Script.

---

## FAQ

**Does this work with Calendly?**
No. Calendly's webhook is on paid plans only. Cal.com is free and open source — use that instead.

**Can I use this with a non-Gmail email?**
The script uses Gmail's API via Google Apps Script. If you have Google Workspace, you can send from a custom domain email. Personal Gmail works out of the box.

**What if I have more than 5 session types?**
No limit. Add as many as you want. The builder handles any number.

**Is this really free?**
Yes. Cal.com free tier, Gmail free tier, Google Apps Script free tier. No API keys. No subscriptions.

**What happens if Cal.com changes their webhook format?**
The script reads `payload.payload.title` and `payload.payload.attendees[0]`. If Cal.com changes this, update those field names. The setup guide notes where to look.

---

## Files

```
builder.py          — run this to generate your script + guide
README.md           — this file
```

After running the builder, you will also have:

```
booking-automation-[yourname].gs    — paste into Google Apps Script
setup-guide-[yourname].md           — follow to go live
config-[yourname].json              — saved config, edit and re-run any time
```

---

Built by Johnson Joseph
Follow the build: [johnsonjoseph2.substack.com](https://johnsonjoseph2.substack.com)
