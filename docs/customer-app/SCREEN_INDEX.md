# Customer App: Screen Index

## Onboarding Screens (4 screens)

| Screen | Purpose | Key Elements | Notes |
|--------|---------|--------------|-------|
| [Welcome](01-ONBOARDING.md#welcome) | First impression, value prop | Logo, tagline, benefits, CTA | Optional skip to sign-in |
| [Sign Up](01-ONBOARDING.md#signup) | Account creation | Form fields, social options | Email verification required |
| [Email Verification](01-ONBOARDING.md#verification) | Confirm email | OTP input, resend timer | 2-minute resend window |
| [Profile Completion](01-ONBOARDING.md#profilecomp) | Optional profile setup | Phone, location, preferences | Can skip this step |

---

## Discovery Screens (3 screens)

| Screen | Purpose | Key Elements | Notes |
|--------|---------|--------------|-------|
| [Home Screen](02-DISCOVERY.md#home) | Main hub, discovery | Hero carousel, categories, tailor grid | Sticky search bar |
| [Search Results](02-DISCOVERY.md#search) | Find tailors | Filter chips, tailor cards, empty state | Full-width cards |
| [Tailor Profile](02-DISCOVERY.md#profile) | Tailor details | Portfolio, ratings, services, pricing | Sticky "Book Now" CTA |

---

## Booking Screens (4 screens)

| Screen | Purpose | Key Elements | Notes |
|--------|---------|--------------|-------|
| [Service Selection](03-BOOKING.md#service) | Choose visit type | Shop/Home/Online options | Radio selection |
| [Date & Time](03-BOOKING.md#datetime) | Pick appointment | Calendar, time slots, address | Address input if home visit |
| [Confirmation](03-BOOKING.md#confirm) | Review before pay | Summary card, price breakdown | Expandable commission details |
| [Payment](03-BOOKING.md#payment) | Complete payment | Payment methods, card input, security | Pay 50% deposit |

---

## Customization Screens (1 screen)

| Screen | Purpose | Key Elements | Notes |
|--------|---------|--------------|-------|
| [Chat with Tailor](04-CUSTOMIZATION.md#chat) | Design discussion | Message bubbles, attachments, price quote | Real-time response visibility |

---

## Job Management Screens (3 screens)

| Screen | Purpose | Key Elements | Notes |
|--------|---------|--------------|-------|
| [Status Tracking](05-JOB-MGMT.md#status) | Follow job progress | Timeline, status card, photos | Daily updates from tailor |
| [Delivery Options](05-JOB-MGMT.md#delivery) | Arrange pickup | Home/Shop/Parcel options | Cost variations |
| [Review Screen](05-JOB-MGMT.md#review) | Rate & review | Star rating, text input, photos | Post-delivery only |

---

## Account Screens (3 screens)

| Screen | Purpose | Key Elements | Notes |
|--------|---------|--------------|-------|
| [Orders/History](06-ACCOUNT.md#orders) | View past orders | Active/completed tabs, order cards | Quick reorder option |
| [Wishlist](06-ACCOUNT.md#wishlist) | Saved tailors | Tailor cards, heart toggle, count | Empty state if no saved |
| [Profile](06-ACCOUNT.md#profile) | User settings | Avatar, name, addresses, preferences | Logout, delete account options |

---

## Total Screens: 18 unique designs

- Onboarding: 4
- Discovery: 3
- Booking: 4
- Customization: 1
- Job Management: 3
- Account: 3

**With variants** (light + dark): 36 total designs

---

## User Flow: Customer Journey

```
Welcome Screen
    ↓
Sign Up → Email Verification → Profile Complete (optional)
    ↓
Home Screen (Discovery)
    ↓
Search Results (optional)
    ↓
Tailor Profile
    ↓
Service Selection
    ↓
Date & Time Selection
    ↓
Booking Confirmation
    ↓
Payment Screen
    ↓
Chat with Tailor (Customization)
    ↓
Status Tracking (Job Management)
    ↓
Delivery Options
    ↓
Review Screen
    ↓
Orders Screen (History)
```

---

## Quick Navigation

- [Design System](../design-system/01-COLORS.md)
- [Tailor App Screens](../tailor-app/SCREEN_INDEX.md)
- [Business Model](../business/COMMISSION_MODEL.md)
- [Implementation Phases](../implementation/PHASES.md)
