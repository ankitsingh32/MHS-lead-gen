# MHS Lead Generator — The Powerful Ads

A production-grade lead generation landing page for **My Haul Store (MHS)** — capturing clients for UGC videos, ad shoot videos, influencer marketing, and performance marketing.

**Live preview once deployed:** `https://YOUR-GITHUB-USERNAME.github.io/mhs-lead-gen/`

---

## What's Inside

| Feature | Details |
|---|---|
| Multi-step lead form | Service → Brand → Contact → AI Score (4 steps) |
| AI Lead Scoring | Claude AI generates sales insight per lead |
| Geo Detection | Auto-detects city/country via ipapi.co (free, no key needed) |
| Email Alerts | EmailJS — get notified on every submission (free, 200/mo) |
| Google Sheets CRM | SheetDB — auto-save leads to a Sheet (optional, free tier) |
| Local Lead Store | All leads saved to browser localStorage as backup |
| Proof of Work | Links to @mhsinfluencers Instagram + YouTube channel |
| Testimonials | Amazon, Flipkart, Mamaearth, GlowRoad, and more |
| Fully Responsive | Works on mobile, tablet, desktop |

---

## Step 1 — Upload to GitHub

1. Go to **github.com** → click **New repository**
2. Name it: `mhs-lead-gen`
3. Set to **Public** (required for free GitHub Pages)
4. Click **Create repository**
5. On the next page, click **"uploading an existing file"**
6. Drag and drop `index.html` → click **Commit changes**

---

## Step 2 — Enable GitHub Pages

1. Go to your repository → click **Settings** (top tab)
2. Scroll down to **Pages** (left sidebar)
3. Under **Source**, select **Deploy from a branch**
4. Branch: `main` → Folder: `/ (root)`
5. Click **Save**
6. Wait 2–3 minutes → your site will be live at:
   ```
   https://YOUR-USERNAME.github.io/mhs-lead-gen/
   ```

---

## Step 3 — Set Up EmailJS (Free Email Alerts)

Get an email every time someone submits the form.

1. Go to **https://emailjs.com** → Sign up free
2. **Email Services** → Add Service → choose **Gmail**
   - Connect your Gmail (e.g. `contact@myhaulstore.com`)
   - Note the **Service ID** (e.g. `service_abc123`)
3. **Email Templates** → Create Template → paste this template:

   **Subject:** `🔥 New MHS Lead — {{lead_name}} ({{tier}})`

   **Body:**
   ```
   New lead from the MHS Lead Generator!

   Name: {{lead_name}}
   Email: {{lead_email}}
   Phone: {{lead_phone}}
   Company: {{company}}
   Service: {{service}}
   Budget: {{budget}}
   Industry: {{industry}}
   Lead Score: {{score}}/100
   Tier: {{tier}}
   City: {{city}}
   Goal: {{goal}}
   Timestamp: {{timestamp}}
   ```

   - Note the **Template ID** (e.g. `template_xyz789`)

4. **Account** → **General** → copy your **Public Key**

5. Open `index.html` → find these 3 lines near the top of the `<script>` section and replace:

   ```js
   const EMAILJS_SERVICE_ID  = 'service_abc123';   // ← your service ID
   const EMAILJS_TEMPLATE_ID = 'template_xyz789';  // ← your template ID
   const EMAILJS_PUBLIC_KEY  = 'aBcDeFgHiJkL';     // ← your public key
   ```

6. Save and push the updated file to GitHub — done!

---

## Step 4 (Optional) — Google Sheets CRM via SheetDB

Auto-save every lead into a Google Sheet as a live CRM.

1. Create a Google Sheet with these column headers in row 1:
   ```
   Timestamp | Name | Email | Phone | Company | Industry | Service | Budget | Revenue | Score | Tier | City | Source | Goal
   ```
2. Go to **https://sheetdb.io** → sign up free → **New API**
3. Paste your Google Sheet URL → click **Create**
4. Copy the API URL (looks like `https://sheetdb.io/api/v1/abc123`)
5. In `index.html`, find and replace:
   ```js
   const SHEETDB_API_URL = 'https://sheetdb.io/api/v1/abc123';
   ```
6. Push the update to GitHub.

Now every lead is automatically saved to your Sheet in real time.

---

## Step 5 — Share Your Lead Page

Once GitHub Pages is live, share the URL:

- **Instagram Bio:** Add to your link-in-bio tool (Linktree, etc.)
- **WhatsApp Broadcast:** Send to your existing network
- **Google Ads landing page:** Use the URL as a destination
- **Email signature:** Add as "Get a Free Strategy Call"
- **LinkedIn:** Post about it with your link

---

## Free APIs Used

| API | Purpose | Cost |
|---|---|---|
| ipapi.co | Visitor geo-detection (city, country) | Free — 30k req/month |
| Claude AI (Anthropic) | AI lead scoring & sales insight | Powered by Claude.ai |
| EmailJS | Email notification on every lead | Free — 200 emails/month |
| SheetDB | Google Sheets CRM sync | Free — 500 req/month |
| GitHub Pages | Hosting | Free — forever |

---

## Company Info

- **Website:** https://www.myhaulstore.com/
- **Instagram:** https://www.instagram.com/mhsinfluencers/
- **YouTube:** https://www.youtube.com/@myhaulstore146/videos
- **WhatsApp:** +91 8904989995
- **Email:** contact@myhaulstore.com
- **Address:** Gold Hill Square, Hosur Road, Bengaluru, Karnataka 560068

---

© 2026 My Haul Store — The Powerful Ads
