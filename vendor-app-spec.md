# Hyperlocal Vendor Discovery App — Product Specification

> A community-powered platform to discover informal, everyday vendors near you — pani puri, chai, momos, clothes ironing, tailoring, cigarettes, and more.

---

## 1. Product Vision

Most informal vendors in Indian cities are invisible to digital discovery. Google Maps doesn't list them. Zomato doesn't cover them. This app fills that gap by building a community-sourced, real-time directory of hyperlocal vendors with a focus on **availability** — not just existence.

The experience is built around one core question: **"What's available near me, right now?"**

---

## 2. Platform Strategy

The product ships across **four surfaces**, built on a shared React Native codebase for maximum code reuse:

| Surface | Audience | Tone |
|---|---|---|
| User Mobile App (React Native) | Customers discovering vendors | Polished, consumer-grade |
| Vendor Mobile App (React Native) | Vendors managing their listing | Light, fast, minimal friction |
| User Web App | Customers on browser | Mirrors the user app experience |
| Vendor Web App | Vendors on browser | Mirrors the vendor app, lighter |

**Framework:** React Native (shared logic for Android + Web via React Native Web)

The user app and vendor app are **separate apps** — different APKs, different web URLs, different design languages — but share backend infrastructure, auth system, and data layer.

---

## 3. User Roles

### 3.1 Customer (Primary User)
- Discovers vendors near their location
- Can browse without logging in
- Must log in (phone OTP) to contribute data or rate vendors

### 3.2 Vendor
- Gets discovered by customers
- Can self-onboard or be added by users
- Manages their own availability status
- Primarily benefits from increased discoverability — no payment required

### 3.3 Platform Admin (Internal)
- Owns the WhatsApp Business account used for vendor availability updates
- Handles moderation edge cases

---

## 4. Core Concepts

### 4.1 Vendor Listing
A vendor listing is the atomic unit of the app. It contains:

| Field | Source | Notes |
|---|---|---|
| Name / Shop name | Vendor or user | Required |
| Category | Vendor or user | From predefined list |
| Location (lat/lng) | Dropped pin | Required |
| Photo | User who adds them | For verification only, not shown as hero image publicly |
| Phone number | User who adds them | Used to notify vendor to complete onboarding |
| Availability status | System-managed | See Section 6 |
| Thumbs up / down count | Logged-in users | Simple community rating |

### 4.2 Vendor Categories (v1)
- Street Food (Pani Puri, Momos, Chai, etc.)
- Cigarettes / Pan
- Clothes Ironing
- Tailoring
- *(Expandable — architecture must support adding categories without app update)*

### 4.3 Vendor Identity & Persistence
If a vendor moves slightly (e.g., shifts 200m down the road), they are treated as the **same listing** with an updated location — not a new entry. Vendors in India often don't operate at a fixed spot all day, and the listing must accommodate this fluidity.

---

## 5. Onboarding Flows

### 5.1 Vendor Self-Onboarding (via Vendor App)
1. Download vendor app
2. Enter phone number → OTP verification
3. Add: Shop name, category, drop a pin on map
4. Listing goes live immediately
5. Vendor can toggle availability from the app

### 5.2 User-Added Vendor (via User App)
1. User taps "Add a Vendor"
2. Must be logged in (phone OTP)
3. User provides:
   - Shop name
   - Category
   - Drop a pin
   - **Photo of the vendor/stall** (mandatory — serves as verification)
   - Vendor's mobile number (optional but encouraged — used to send onboarding invite)
4. Listing goes live immediately in **Unverified** state
5. If mobile number provided → automated SMS/WhatsApp sent to vendor: *"Someone added your stall on [App Name]. Tap here to claim and manage your listing."*
6. Once vendor claims it, listing upgrades to **Verified** state

---

## 6. Availability Status System

This is a core differentiator. Every listing has one of three states:

### Status States

| Status | Color | Label | Meaning |
|---|---|---|---|
| Active | 🟢 Green | Available | Vendor confirmed open |
| Uncertain | 🟡 Yellow | Unsure | No update in a while, or community doubts |
| Unavailable | ⚫ Grey | Unavailable | Confirmed closed |

### State Transitions

```
Default on listing creation → Uncertain (Yellow)

Vendor sends START via WhatsApp → Green
Vendor sends STOP via WhatsApp → Grey

Vendor toggles ON in app → Green
Vendor toggles OFF in app → Grey

5+ users report "Not here" → Grey
  + Automated notification sent to vendor
  + Vendor can reply/update to override

No vendor update in X hours → Yellow (Uncertain)
```

### 6.1 WhatsApp Bot Integration
- Platform owns a **WhatsApp Business Account**
- Each vendor is linked to this number via their registered phone
- Vendor texts **START** → listing goes Green
- Vendor texts **STOP** → listing goes Grey
- This is **optional** — designed for vendors who don't want another app
- Bot is simple: keyword detection only (START / STOP / STATUS)

### 6.2 Community Reporting
- Any logged-in user can tap **"Not here right now"** on a listing
- At **5 reports**, the system:
  - Sets status to Grey (Unavailable)
  - Sends WhatsApp/SMS notification to vendor: *"Customers are saying you're not available. Are you open? Reply START if yes."*
- Reports reset when vendor updates their status

---

## 7. User App — Feature Spec

### 7.1 Browse Without Login
- User opens app → sees list of vendors near current GPS location
- Default: Top 10 closest vendors across all categories
- No login required to view

### 7.2 Search
- User types a category or item (e.g., "momos", "chai")
- Returns top 10 closest matching vendors
- Sorted by distance (v1)
- *(Rating-weighted sort — future)*

### 7.3 Vendor Card (List Item)
Each vendor in the list shows:
- Name
- Category
- Distance (e.g., "320m away")
- Availability status badge (Green / Yellow / Grey)
- Thumbs up count

### 7.4 Vendor Detail Page
Tapping a vendor card opens:
- Full name and category
- Availability status (prominent)
- Distance + "Get Directions" button → opens Google Maps with vendor coordinates
- Thumbs up / Thumbs down (requires login)
- "Not here right now" report button (requires login)
- User-submitted photo (verification photo, shown here)

### 7.5 Add a Vendor
- Requires login
- Form: Name, Category (dropdown), Pin on map, Photo upload, Vendor phone (optional)
- Submits and goes live immediately

### 7.6 Authentication
- Phone number → OTP
- No email, no social login (v1)
- Session persists — user stays logged in

---

## 8. Vendor App — Feature Spec

### Design Philosophy
Light, fast, single-purpose. Vendors are not power users. Every screen should have one clear action.

### 8.1 Onboarding
- Phone OTP login
- 3-field form: Shop name, Category, Drop a pin
- Done — listing is live

### 8.2 Home Screen
- Single toggle: **I'm Open / I'm Closed**
- Visual status indicator (large, color-coded)
- Last updated timestamp

### 8.3 Edit Listing
- Update name, category, location
- One tap to move pin if vendor has shifted spots

### 8.4 Notifications
- "5 users say you're not here" alert
- "Someone added your stall — claim it" invite

---

## 9. Data Architecture (Conceptual)

### 9.1 Entities

**Vendor**
```
id, name, category, lat, lng, phone, status, 
verified (bool), created_by (user_id or 'self'), 
last_status_update, report_count, created_at
```

**User**
```
id, phone, created_at, contributions_count
```

**Report**
```
id, vendor_id, user_id, type ('not_here'), created_at
```

**Vote**
```
id, vendor_id, user_id, type ('up' | 'down'), created_at
```

**VendorPhoto**
```
id, vendor_id, uploaded_by, url, created_at
```

### 9.2 Key Backend Logic
- **Proximity query:** Geospatial index on (lat, lng) — returns vendors within radius sorted by distance
- **Status automation:** Cron job checks last_status_update; after threshold, sets status to Uncertain
- **Report threshold:** On each report write, check if count ≥ 5 → trigger status change + notification
- **WhatsApp webhook:** Inbound message from vendor phone → parse keyword → update vendor status

---

## 10. Tech Stack (Recommended)

| Layer | Technology | Rationale |
|---|---|---|
| Mobile + Web | React Native + React Native Web | Single codebase, Android + web |
| Backend | Node.js (Express or Fastify) | Fast to build, good ecosystem |
| Database | PostgreSQL + PostGIS | Native geospatial queries |
| Auth | Firebase Auth (Phone OTP) | Handles OTP out of the box |
| File Storage | Firebase Storage or AWS S3 | Vendor photos |
| WhatsApp Bot | Twilio WhatsApp API or Meta Cloud API | Inbound message handling |
| Maps | Google Maps SDK (navigation handoff) | Standard in India |
| Notifications | Firebase Cloud Messaging | For vendor alerts |
| Hosting | Railway / Render / AWS | Flexible, scalable |

---

## 11. Screens Inventory

### User App
1. Splash / Location Permission
2. Home (Vendor List — near me)
3. Search Results
4. Vendor Detail
5. Add a Vendor
6. Login (Phone OTP)
7. OTP Verification

### Vendor App
1. Splash / Onboarding
2. Login (Phone OTP)
3. OTP Verification
4. Onboarding Form (Name, Category, Location)
5. Home (Status Toggle)
6. Edit Listing

---

## 12. Status & Moderation Rules Summary

| Trigger | Action |
|---|---|
| Vendor self-onboards | Listing = Verified, status = Uncertain |
| User adds vendor | Listing = Unverified, status = Uncertain |
| Vendor taps "I'm Open" or sends START | Status → Green |
| Vendor taps "I'm Closed" or sends STOP | Status → Grey |
| No vendor update for [X hours] | Status → Yellow |
| 5 users report "Not here" | Status → Grey + notify vendor |
| Vendor responds after grey | Status → Green (if START) |

---

## 13. Out of Scope for v1

- Star ratings (thumbs up/down only)
- Push notifications to users
- Search by neighborhood / area name
- Price range or dietary filters
- In-app navigation (handoff to Google Maps)
- Monetization
- Web scraping or auto-population of vendors
- Admin dashboard (manual moderation only)
- Vendor analytics (views, clicks)

---

## 14. Open Questions / Future Decisions

- What is the exact timeout before status auto-downgrades to Uncertain? (Suggested: 8–12 hours)
- WhatsApp Business API requires Meta approval — fallback to SMS for v1?
- App name and brand identity
- How to handle duplicate listings (same vendor added twice by two users)?
- iOS support timeline (React Native makes this straightforward when ready)

---

*Document version: v1.0 — Pre-development spec*
*Last updated: May 2026*
