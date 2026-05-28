# Social Spark Media — AI Receptionist for Roofing Companies

Internal operations + onboarding documentation for the `ai-receptionist.virtuallaunch.pro` marketing site.

> This is an internal document. It is honest about what is automated vs. what the Social Spark team must do by hand. Do not treat it as marketing copy.

---

## 1. Project Overview

| | |
|---|---|
| **App name** | Social Spark Media — AI Receptionist for Roofing Companies |
| **Live URL** | https://ai-receptionist.virtuallaunch.pro |
| **What it is** | A single-page marketing + interactive demo site that sells AI receptionist services to roofing companies |
| **Tech** | Single static HTML file. No build step. No dependencies beyond the Google Fonts CDN. |
| **Hosting** | GitHub Pages (or Cloudflare Pages) — push to `main` and it ships |
| **Phone** | (310) 640-5690 |
| **Contact** | office@socialspark.com |

### Key on-page features

- **Interactive multi-turn call demo** — 4 scripted call scenarios (storm damage, free estimate, emergency leak, insurance question) with the "Martina" avatar
- **AI chatbot** — keyword-matched, client-side replies via `botReply()`
- **Voice capture** — Web Speech API mic button (currently logs to console only)
- **Toast notifications** — rotating industry stats from a hardcoded `toastData` array (12 stats)
- **Exit-intent popup** — desktop: mouseout off the top of the viewport; mobile: ~45s of inactivity
- **Pricing animations** — count-up counters, scale-in cards, scroll reveals
- **Wave dividers** — animated SVG dividers between sections

---

## 2. Architecture

Everything lives in **one file**: `index.html`.

- All CSS is inline in a `<style>` block at the top of the document
- All JS is inline in a `<script>` block at the bottom
- No backend yet — form submissions and voice captures currently `console.log` only
- No bundler, no framework, no package manager

### HeyGen avatar integration (planned)

The avatar column currently renders a CSS-only `<div class="av-circle">` with the letter "M". To plug in real HeyGen-rendered Martina clips (Office Front look), replace that placeholder with a `<video>` tag pointing to MP4 clips per scenario:

```html
<video class="av-video" autoplay muted playsinline>
  <source src="clips/welcome.mp4" type="video/mp4">
</video>
```

Swap the `src` per scenario when `startCall()` fires.

### Chatbot

`botReply()` does client-side keyword matching. No API calls. All responses are hardcoded in the function body. To upgrade: POST the user input to an LLM endpoint and stream the response into the chat bubble.

### Toast notifications

The `toastData` array holds 12 industry-stat strings. A timer rotates through them. Purely cosmetic — they do not pull live data.

### Exit intent

- **Desktop:** listens for `mouseout` events where the cursor leaves the top of the viewport
- **Mobile:** fires after ~45 seconds of inactivity (no scroll/touch events)
- Shows a lead-capture form. Submission currently `console.log`s the payload.

---

## 3. Pricing Tiers — What the Customer Gets

Reproduced exactly from `index.html`.

### Starter — $229/mo
*Solo roofers & small crews. 100 minutes included.*

- 24/7 AI answering — 0.8s pickup
- 1 local phone number
- SMS lead alerts
- Calendar booking
- Basic CRM (HubSpot)
- Recordings + transcripts
- Custom greeting

**Overage:** $0.17/min

### Storm Chaser — $459/mo *(Most Popular)*
*Growing companies. 500 minutes included.*

Everything in Starter, plus:

- Storm damage triage
- Insurance carrier ID
- Emergency cell routing
- Bilingual EN/ES
- JobNimbus / AccuLynx integration
- Custom call scripts
- Zip code dispatch
- 3 phone numbers
- Priority support

**Overage:** $0.14/min

### Enterprise — $919/mo
*Multi-location. Unlimited minutes.*

Everything in Storm Chaser, plus:

- Unlimited minutes
- Multi-location routing
- White-label branding
- API + webhooks
- Account manager
- Custom AI training
- Unlimited numbers
- 99.9% SLA

**Overage:** None

---

## 4. Client Onboarding — Step by Step

### Shared onboarding steps (all tiers)

1. **Signup** — client signs up via the site or by phone
2. **Onboarding call** (30 min, or self-serve wizard if available) to collect:
   - Company name, services offered, service area (zip codes)
   - Business hours, after-hours behavior preference
   - Greeting script preferences
   - Calendar platform (Google / Outlook / Cal.com)
   - CRM platform (HubSpot / JobNimbus / AccuLynx / Salesforce)
   - Crew phone numbers for SMS alerts
   - Escalation contact (owner cell for emergencies)
   - FAQ answers — pricing ranges, license number, service area boundaries
3. **Phone number provisioning** — forward existing number, or provision a new local DID via Twilio
4. **AI agent configuration** — greeting, voice (male/female, tone, accent), call scripts, business-hours vs. after-hours routing
5. **Verification calls** — 3 test calls with the client on the line. Verify:
   - Greeting sounds right
   - Calendar booking works
   - SMS alerts arrive
   - CRM record is created
6. **Go live**

### Tier-specific additions

#### Starter
- Basic CRM = **HubSpot free tier only**
- 1 phone number
- No storm triage script — general intake only
- No bilingual support
- Email support only

#### Storm Chaser (adds to Starter)
- **Storm damage qualification script** — triage flow (when, what damage, carrier, address), lead tagging (Hot / Warm / Cold)
- **Insurance carrier identification** enabled
- **Emergency routing** — if caller describes active leak → transfer to owner's on-call cell
- **Bilingual EN/ES auto-detect** enabled
- **Advanced CRM connection** — JobNimbus, AccuLynx, or Salesforce. Requires client to provide API credentials or OAuth.
- **Custom multi-branch call scripts** — requires a script review call with the client
- **Zip code routing** for multi-crew dispatch — requires crew-to-zip mapping from client
- Up to **3 phone numbers** provisioned
- **Priority support** — 4hr response SLA

#### Enterprise (adds to Storm Chaser)
- **Multi-location setup** — each location gets its own greeting, scripts, calendar, routing rules
- **White-label** — remove Social Spark branding from any client-facing touchpoints
- **API access + webhooks** — provide client with API key and webhook endpoint documentation
- **Dedicated account manager** assigned
- **Custom AI training** — fine-tune conversation model on client's specific services, terminology, pricing
- **Unlimited phone numbers** provisioned
- **SLA** — 99.9% uptime commitment
- **Quarterly call script optimization** — review call recordings, identify conversion patterns, update scripts

---

## 5. Manual Work Required Per Tier

The critical section. Every task below requires human effort from the Social Spark team — none of it is automated yet.

| Task | Starter | Storm Chaser | Enterprise | Frequency | Time Est. |
|------|---------|--------------|------------|-----------|-----------|
| Onboarding call | 30 min | 45 min | 60–90 min | Once | Per client |
| Twilio number provisioning | 1 number | Up to 3 | Unlimited | Once | 5 min each |
| AI agent configuration (greeting, voice, scripts) | Basic script | Multi-branch scripts | Multi-location + custom training | Once + updates | 30–60 min |
| CRM connection setup | HubSpot free (simple) | JobNimbus / AccuLynx (OAuth / API) | Same + custom webhooks | Once | 15–45 min |
| Calendar integration | Google / Outlook link | Same | Same per location | Once | 10 min |
| Storm triage script configuration | N/A | Configure decision tree | Same + per-location variants | Once + quarterly | 30 min |
| Bilingual setup | N/A | Enable EN/ES toggle | Same | Once | 5 min |
| Emergency routing setup | N/A | Configure on-call cell | Same per location | Once | 10 min |
| Zip code routing map | N/A | Build crew-to-zip map | Same per location | Once + updates | 20 min |
| Multi-location config | N/A | N/A | Full setup per location | Once | 45 min / location |
| White-label removal | N/A | N/A | Remove SS branding | Once | 30 min |
| API key + webhook docs | N/A | N/A | Provision + document | Once | 30 min |
| Dedicated account manager | N/A | N/A | Assign + brief AM | Ongoing | 2 hrs / mo |
| Quarterly script optimization | N/A | N/A | Review recordings, update scripts | Quarterly | 2–3 hrs |
| Monthly reporting | Auto-generated | Auto-generated | Auto + AM review | Monthly | 0 / 0 / 30 min |
| Support tickets | Email, 24hr | Priority, 4hr | Dedicated AM | Ongoing | Varies |

---

## 6. Backend Requirements (Not Yet Built)

The site is currently a static demo. To make it fully functional, the following backend pieces need to be built:

- **Lead submission endpoint** — for the exit-intent popup (and any hero form added later). Needs a `POST /v1/leads` endpoint or a Zapier webhook.
- **Voice capture storage** — Web Speech API transcription needs to POST to a backend or CRM instead of `console.log`.
- **Chatbot escalation** — the "Schedule a demo" flow needs to connect to a Cal.com or Calendly booking link.
- **HeyGen video integration** — replace the avatar placeholder with rendered MP4 clips.
- **Twilio provisioning automation** — currently manual; could be API-driven.
- **CRM integration layer** — OAuth flows for JobNimbus, AccuLynx, Salesforce.
- **Billing / Stripe** — subscription management for the three tiers.
- **Client dashboard** — call logs, recordings, transcripts, performance metrics.

---

## 7. File Structure

```
ai-receptionist.virtuallaunch.pro/
├── index.html          # Complete site — all CSS/JS inline
├── README.md           # This file
└── (future) clips/     # HeyGen Martina video clips
    ├── welcome.mp4
    ├── storm.mp4
    ├── estimate.mp4
    ├── emergency.mp4
    └── insurance.mp4
```
