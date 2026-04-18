# TailorHub - Getting Started

Welcome to the TailorHub project! This document will help you navigate the project structure and understand what's what.

## Project Structure

```
tailor/
├── PROJECT_BRIEF.md                    ← Start here: Overall project overview
├── GETTING_STARTED.md                  ← You are here
├── Readme.md                           ← Original project outline
│
├── docs/
│   ├── design-system/                  ← Visual design specifications
│   │   ├── 01-COLORS.md               ← Color palette & tokens
│   │   ├── 02-TYPOGRAPHY.md           ← Font scales & usage
│   │   ├── 03-SPACING-LAYOUT.md       ← Grid system & layout grid
│   │   └── 04-COMPONENTS.md           ← UI components library
│   │
│   ├── customer-app/                   ← Customer-facing app screens
│   │   └── SCREEN_INDEX.md            ← All 4 screens overview
│   │
│   ├── tailor-app/                     ← Tailor-facing app screens
│   │   └── SCREEN_INDEX.md            ← All 14 screens overview
│   │
│   ├── business/                       ← Business logic & monetization
│   │   └── COMMISSION_MODEL.md        ← Payment flow & commission structure
│   │
│   └── implementation/                 ← Execution plan
│       └── PHASES.md                   ← 5-phase development roadmap
│
└── assets/                              ← Design assets (to be populated)
    ├── colors/                          ← Color swatches
    ├── icons/                           ← Icon set (24px, 32px)
    ├── illustrations/                   ← Onboarding illustrations
    └── images/                          ← Product images
```

## Quick Links

### For Quick Overview
1. **PROJECT_BRIEF.md** - Start here for high-level overview
2. **Design System** - Foundation for all designs
3. **Customer App** - The main user-facing product
4. **Business Model** - How you make money

### For Design Work
1. **Design System** - All colors, typography, components
2. **Customer App & Tailor App** - Screen specifications
3. **Implementation Phases** - Timeline & deliverables

### For Business Questions
1. **Commission Model** - How revenue works
2. **Payment Flow** - Customer to tailor journey
3. **Premium Features** - Additional monetization

---

## Design System (Foundation)

Start here to understand the visual language:

```
Colors                Typography           Spacing & Layout
├── Primary Brand    ├── Font Stack      ├── 8px Grid System
├── Functional       ├── Type Scale      ├── Touch Targets (44×44px)
└── Neutral          └── Usage by Screen └── Corner Radius

Components
├── Buttons (Primary, Secondary, Tertiary, Icon, FAB)
├── Cards (Tailor, Job, Order, Summary)
├── Inputs (Text, Search, Date, Quantity)
├── Navigation (Top Bar, Bottom Tabs, Back)
├── Modals (Bottom Sheet, Alert, Confirmation)
└── Lists & Special Components
```

---

## Customer App (18 screens)

### Journey: Discover → Book → Customize → Track → Review

**Onboarding** (4 screens)
- Welcome → Sign Up → Email Verify → Profile (optional)

**Discovery** (3 screens)
- Home hub → Search results → Tailor profile

**Booking** (4 screens)
- Service selection → Date & time → Confirmation → Payment

**Customization** (1 screen)
- Chat with tailor for design discussion

**Job Management** (3 screens)
- Status tracking → Delivery options → Review

**Account** (3 screens)
- Orders history → Wishlist → Profile settings

---

## Tailor App (14 screens)

### Journey: Setup → Get Jobs → Produce → Get Paid → Build Reputation

**Onboarding** (6 screens)
- Welcome → Registration → Shop details → Pricing → Verification → Portfolio

**Dashboard** (1 screen)
- Main hub with metrics, active jobs, earnings

**Job Management** (3 screens)
- Job details → Status update → Chat with customer

**Account** (4 screens)
- Settings → Earnings dashboard → Payout history → Reviews

---

## Key Features

### For Customers
✅ Find nearby tailors by specialty
✅ Book measurements (home/shop/online)
✅ Customize designs via chat
✅ Track job progress
✅ Leave reviews & ratings
✅ Secure payment (50/50 split)

### For Tailors
✅ Get consistent customer flow
✅ Manage jobs with status updates
✅ Guaranteed payments (escrow)
✅ Build reputation & ratings
✅ Premium features (optional)

### Commission Protection
✅ Platform-only payments (no direct cash)
✅ Locked chat (no external contact)
✅ Job contracts (scope locked)
✅ 3-day review window (dispute resolution)
✅ Automatic payouts (after period)

---

## Commission Structure

| Service | Price | Commission | Example |
|---------|-------|-----------|---------|
| Simple alterations | ₹300-800 | 10% | ₹300 → ₹30 |
| Standard tailoring | ₹500-1,500 | 12% | ₹1,200 → ₹144 |
| Complex garments | ₹1,500-3,500 | 15% | ₹2,500 → ₹375 |
| Premium/Bridal | ₹3,500-10,000+ | 18% | ₹5,000 → ₹900 |

**Additional Revenue**: Home visits (₹150-300), Online consults (₹100-200), Premium features (₹200-500/mo)

---

## Implementation Timeline

| Phase | Duration | What | Status |
|-------|----------|------|--------|
| 1 | Week 1-2 | Design System | Not Started |
| 2 | Week 2-3 | Customer App | Not Started |
| 3 | Week 3-4 | Tailor App | Not Started |
| 4 | Week 4-5 | Dark Mode & Refinement | Not Started |
| 5 | Week 5-6 | Prototypes & Handoff | Not Started |

---

## Design Principles

🔒 **Trust & Transparency** - Always show what everyone gets paid
🛡️ **Commission Protection** - Invisible to users but built into every flow
✨ **Simplicity** - Max 3-4 steps per major action
⚡ **Efficiency** - Quick booking, fast customization
🌱 **Community** - Ratings, reviews, reputation

---

## Next Steps

1. **Read PROJECT_BRIEF.md** for complete context
2. **Start with Design System** - Colors, typography, components
3. **Design Customer App** - Core user-facing product
4. **Design Tailor App** - Backend of the marketplace
5. **Create Dark Mode** - Accessibility & polish
6. **Build Prototypes** - Interactive flows for testing
7. **Handoff to Developers** - Specs, assets, documentation

---

## Resources

- **Figma Structure**: See section "Component Naming Convention" in PROJECT_BRIEF.md
- **Color Tokens**: See docs/design-system/01-COLORS.md
- **Typography Scale**: See docs/design-system/02-TYPOGRAPHY.md
- **All Screens**: See docs/customer-app/SCREEN_INDEX.md and docs/tailor-app/SCREEN_INDEX.md
- **Payment Flow**: See docs/business/COMMISSION_MODEL.md
- **Timeline**: See docs/implementation/PHASES.md

---

## Questions?

Refer to the detailed documentation in each `/docs/` subfolder. Each file has:
- Specifications with exact color codes, sizes, spacing
- Examples of usage
- State variations
- Accessibility guidelines
