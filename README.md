# JR Bath: concept conversion site

An unsolicited one-page redesign for JR Bath (North Canton, OH, founded 1976). It is not affiliated with or endorsed by JR Bath. The real site is https://www.jrbath.com.

- `index.html` is the whole site: one file, no build step, mobile-first. It has a 4-step instant quote form (project, add-ons and timing, price range with consultation slot, contact) and a sticky Call / Quote bar on phones.
- Facts on the page come from jrbath.com: founded 1976, services, materials, service regions, phone and address, and the Google rating shown there. The price ranges are **sample numbers** and are labelled that way on the page.
- The form doesn't send anything. In production it would POST to the automation webhook below.
- The page has `noindex` so it never competes with the real site in search.

## Automation plan: the second a lead submits

1. **Instant confirmation (0–60 s).** The form posts to an n8n webhook, which:
   - creates the contact and deal in the CRM, tagged with project type, add-ons, timing, estimate range and ZIP;
   - books the chosen slot on the right designer's Google Calendar, picked by ZIP;
   - texts the homeowner through Twilio, only if they ticked SMS consent (TCPA), with the range, appointment and designer name;
   - emails the same details with a calendar invite;
   - sends the owner and sales a push or SMS alert with the full lead.
2. **Speed-to-lead and follow-up.**
   - If no call is logged within 5 minutes, n8n rings the next designer, then escalates to the owner.
   - "ASAP" leads jump the queue.
   - "Just exploring" leads get a short drip by text and email on days 1, 3, 7 and 14 (photos, financing, "book your free visit"), which stops the moment they book or reply.
   - Half-finished quotes that captured a phone number get one "finish your quote" text.
3. **Missed-call text-back.**
   - The site's tracking number forwards to the office.
   - Any unanswered or after-hours call triggers an automatic text within seconds: "Sorry we missed you, this is JR Bath. Reply with the best time to call, or get your price in 60 seconds: [link]."
   - The call is logged as a lead and the team is notified.
   - Replies thread into the CRM inbox.
4. **Appointments and Google reviews.**
   - Reminders go out 24 hours and 2 hours before the consultation, and no-shows get a one-tap rebook text.
   - When the crew marks a job complete, the customer gets a thank-you text a few hours later with a direct link to JR Bath's Google review form, plus one reminder after 3 days.
   - Every customer gets the Google link. There's no filtering out unhappy ones, which Google's policy forbids.
   - Low private feedback goes to the owner for a personal call.
5. **Owner KPI dashboard.** n8n writes every event to a sheet or database that feeds a live dashboard (Looker Studio), showing:
   - leads by source;
   - median speed-to-lead;
   - quote → booked and booked → sold rates;
   - average job value and revenue in the pipeline;
   - missed calls recovered;
   - new reviews and the rating trend.

   A Monday 7 am text or email summarises last week in five numbers.
