# Tailor App: Screen Index

## Onboarding Screens (6 screens)

| Screen | Purpose | Key Elements | Notes |
|--------|---------|--------------|-------|
| [Welcome](01-ONBOARDING.md#welcome) | Tailor-specific intro | "Grow your business", benefits | Call to action focused on earnings |
| [Registration](01-ONBOARDING.md#register) | Basic info | Shop name, owner, email, phone | Form validation required |
| [Shop Details](01-ONBOARDING.md#shop) | Shop info & specialization | Address, city, experience, services | Multi-select specializations |
| [Pricing Setup](01-ONBOARDING.md#pricing) | Base prices | Prices per garment type, fees | Easy to update later |
| [Verification](01-ONBOARDING.md#verify) | ID & bank details | Documents upload, PAN/account | "Under review" status after submit |
| [Portfolio Upload](01-ONBOARDING.md#portfolio) | Photo gallery | Profile photo, work samples | 5-10 portfolio images |

---

## Dashboard Screen (1 screen)

| Screen | Purpose | Key Elements | Notes |
|--------|---------|--------------|-------|
| [Main Dashboard](02-DASHBOARD.md#dash) | At-a-glance view | Metrics (earnings, jobs, rating, response time), active jobs carousel, completed jobs | Jump-off point for all actions |

---

## Job Management Screens (3 screens)

| Screen | Purpose | Key Elements | Notes |
|--------|---------|--------------|-------|
| [Job Details](03-JOB-MGMT.md#details) | Full job info | Customer info, measurements, price breakdown, chat, status timeline | What tailor sees when job assigned |
| [Status Update](03-JOB-MGMT.md#update) | Change job status | Status options (measurement → in progress → fitting → adjustments → ready), reasons | Modal dialog |
| [Chat with Customer](03-JOB-MGMT.md#chat) | Design discussion | Message bubbles, price quotes, design confirmations | One-way from tailor perspective |

---

## Account Screens (4 screens)

| Screen | Purpose | Key Elements | Notes |
|--------|---------|--------------|-------|
| [Settings & Profile](04-ACCOUNT.md#settings) | Edit shop info | Shop name, address, working hours, service area, pricing | Update anytime |
| [Earnings Dashboard](04-ACCOUNT.md#earnings) | Financial overview | Total earnings, jobs completed, average, breakdown chart | Period selector (week/month/year) |
| [Payout History](04-ACCOUNT.md#payouts) | Payment transactions | Recent payouts, status, amounts | Withdraw button if balance > ₹500 |
| [Reviews & Ratings](04-ACCOUNT.md#reviews) | Reputation view | Overall rating, distribution bars, recent reviews, reply option | Build credibility |

---

## Total Screens: 14 unique designs

- Onboarding: 6
- Dashboard: 1
- Job Management: 3
- Account: 4

**With variants** (light + dark): 28 total designs

---

## Tailor User Flow

```
Welcome Screen
    ↓
Registration Form
    ↓
Shop Details & Specialization
    ↓
Pricing Setup
    ↓
ID & Bank Verification
    ↓
Portfolio Upload
    ↓
Dashboard (Main Hub)
    ↓
    ├─ New Job Notification
    │   ↓
    │   Job Details
    │   ↓
    │   Accept/Decline Job
    │   ↓
    │   Chat with Customer
    │   ↓
    │   Update Job Status
    │   ↓
    │   Get Paid (after 3-day window)
    │
    └─ View Earnings
        ↓
        Earnings Dashboard
        ↓
        Request Payout
        ↓
        View Reviews
```

---

## Key Differences from Customer App

| Aspect | Customer | Tailor |
|--------|----------|--------|
| Primary goal | Find & book services | Get jobs & earn |
| Main screens | Discovery, booking, review | Dashboard, job management, earnings |
| Payment focus | How much to pay | How much to earn |
| Critical path | Home → Search → Book → Pay | Dashboard → Accept job → Get paid |
| Longer flow | Booking is multi-step (4 screens) | Job acceptance is simpler (1 screen) |
| Customization | Chat for design discussion | Chat for clarification |
| Review | Rate tailor after delivery | See ratings, reply to reviews |

---

## Success Indicators for Tailor

- [ ] Fast onboarding (< 5 minutes)
- [ ] Verified badge quickly (< 24 hours)
- [ ] Consistent job flow visible
- [ ] Clear earnings shown always
- [ ] Easy status updates
- [ ] Quick payment releases (after 3 days)
- [ ] High average rating (> 4.5 ⭐)

---

## Quick Navigation

- [Design System](../design-system/01-COLORS.md)
- [Customer App Screens](../customer-app/SCREEN_INDEX.md)
- [Business Model](../business/COMMISSION_MODEL.md)
- [Implementation Phases](../implementation/PHASES.md)
