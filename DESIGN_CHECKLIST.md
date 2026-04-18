# Design Checklist & Progress Tracker

Use this checklist to track your progress through each design phase.

---

## Phase 1: Design System (Week 1-2)

### Colors & Tokens
- [ ] Create color swatches in Figma
  - [ ] Primary Blue (#1A2B47)
  - [ ] Accent Copper (#C4732F)
  - [ ] Secondary Green (#4A7C59)
  - [ ] Functional colors (success, warning, danger, info)
  - [ ] Neutral scale (white, grays, charcoal)
- [ ] Document all hex codes
- [ ] Verify WCAG AAA contrast (4.5:1 minimum)
- [ ] Create design tokens (CSS variables format)
- [ ] Set up dark mode color variations

### Typography
- [ ] Set up font families (Inter preferred)
- [ ] Create type scale (H1, H2, H3, Body Large, Body Regular, Label, Micro)
- [ ] Test font sizes on mobile (minimum 12px)
- [ ] Document line heights (minimum 1.4)
- [ ] Create typography tokens
- [ ] Verify hierarchy (size + weight distinction)

### Spacing & Grid
- [ ] Create 8px grid guide
- [ ] Establish spacing tokens (8px, 16px, 24px, 32px, 48px)
- [ ] Document safe areas (notch, home indicator)
- [ ] Create margins/padding standards
- [ ] Test on 360px, 390px, 430px widths

### Components (Base / Atomic)
- [ ] Buttons
  - [ ] Primary (default, hover, active, disabled, loading)
  - [ ] Secondary (default, hover, active, disabled)
  - [ ] Tertiary (default, hover, active)
  - [ ] Icon buttons (default, hover, active)
  - [ ] FAB (default, hover, active)
- [ ] Cards
  - [ ] Tailor discovery card
  - [ ] Job card
  - [ ] Order summary card
  - [ ] Confirmation card
- [ ] Inputs
  - [ ] Text input (default, focus, error, disabled)
  - [ ] Search input
  - [ ] Dropdown
  - [ ] Date picker
  - [ ] Quantity selector
- [ ] Navigation
  - [ ] Top app bar
  - [ ] Bottom tab navigation
  - [ ] Back button
- [ ] Modals
  - [ ] Bottom sheet
  - [ ] Alert dialog
  - [ ] Confirmation modal
- [ ] Lists & Special
  - [ ] Section headers
  - [ ] Dividers
  - [ ] Empty states
  - [ ] Rating display
  - [ ] Timeline
  - [ ] Chips/badges
  - [ ] Loading states (skeleton, spinner)

### Icons
- [ ] Create icon set (24px, 32px)
  - [ ] Navigation icons (home, search, wishlist, orders, profile)
  - [ ] Action icons (search, notifications, settings, etc.)
  - [ ] Status icons (check, pending, error, warning)
  - [ ] Special icons (star, heart, lock, etc.)
- [ ] Export @1x, @2x, @3x for iOS/Android

### Documentation
- [ ] Document color tokens with usage
- [ ] Document typography scale with examples
- [ ] Document spacing/grid system
- [ ] Document component specs (dimensions, spacing)
- [ ] Create Figma file structure
- [ ] Document naming conventions

**Progress**: ___/10 major sections complete

---

## Phase 2: Customer App (Week 2-3)

### Onboarding (4 screens)
- [ ] Welcome screen (hero, tagline, benefits, CTA)
- [ ] Sign up screen (form, social login)
- [ ] Email verification (OTP input, timer)
- [ ] Profile completion (optional, skip option)

### Discovery (3 screens)
- [ ] Home screen (sticky search, carousel, categories, tailor grid)
- [ ] Search results (filters, full-width cards, empty state)
- [ ] Tailor profile (header, rating, about, services, portfolio, reviews, sticky CTA)

### Booking (4 screens)
- [ ] Service selection (shop/home/online options)
- [ ] Date & time selection (calendar, time slots, address)
- [ ] Booking confirmation (summary, price breakdown, payment info)
- [ ] Payment screen (payment methods, card input, 50% deposit)

### Customization (1 screen)
- [ ] Chat with tailor (messages, attachments, quotes)

### Job Management (3 screens)
- [ ] Status tracking (timeline, current status, progress photos)
- [ ] Delivery options (home/shop/parcel with costs)
- [ ] Review screen (star rating, review text, photos)

### Account (3 screens)
- [ ] Orders/history (active/completed tabs, order cards)
- [ ] Wishlist (tailor grid, empty state, heart toggle)
- [ ] Profile (avatar, name, addresses, logout, settings)

### Accessibility Check
- [ ] Color contrast >= 4.5:1 on all screens
- [ ] Touch targets >= 44×44px
- [ ] Text labels with icons
- [ ] Clear error messages
- [ ] Focus states visible

**Progress**: ___/18 screens complete

---

## Phase 3: Tailor App (Week 3-4)

### Onboarding (6 screens)
- [ ] Welcome (tailor-specific, earnings focus)
- [ ] Registration (shop name, owner, email, phone)
- [ ] Shop details (address, city, experience, specialization)
- [ ] Pricing setup (base prices, service fees)
- [ ] Verification (ID & bank details upload)
- [ ] Portfolio (profile photo, work samples)

### Dashboard (1 screen)
- [ ] Main dashboard (metrics cards, active jobs, completed jobs)

### Job Management (3 screens)
- [ ] Job details (customer info, measurements, price breakdown, chat)
- [ ] Status update (modal with status options)
- [ ] Chat with customer (messages, quotes, confirmations)

### Account (4 screens)
- [ ] Settings & profile (shop info, working hours, service area, pricing)
- [ ] Earnings dashboard (metrics, breakdown chart, period selector)
- [ ] Payout history (recent payouts, withdraw button)
- [ ] Reviews & ratings (overall rating, distribution, recent reviews)

### Accessibility Check
- [ ] Color contrast >= 4.5:1 on all screens
- [ ] Touch targets >= 44×44px
- [ ] Text labels with icons
- [ ] Clear error messages
- [ ] Focus states visible

**Progress**: ___/14 screens complete

---

## Phase 4: Refinement & Dark Mode (Week 4-5)

### Dark Mode
- [ ] Convert customer app to dark mode (18 screens)
- [ ] Convert tailor app to dark mode (14 screens)
- [ ] Verify contrast in dark mode (4.5:1 minimum)
- [ ] Test readability with actual content
- [ ] Create dark mode color tokens
- [ ] Document dark mode usage rules

### Responsive Variations
- [ ] Test all screens on 360px (Android)
- [ ] Test all screens on 390px (iPhone 14)
- [ ] Test all screens on 430px (foldables)
- [ ] Document responsive behavior
- [ ] Test with actual text content
- [ ] Test with long translations (German, French)

### Animation Specifications
- [ ] Button interactions (tap, scale, timing)
- [ ] Carousel auto-advance timing
- [ ] Modal entrance animation (timing, easing)
- [ ] Loading state animations
- [ ] Status timeline checkmarks
- [ ] Success confirmation animations
- [ ] Document all timings (milliseconds)

### Error & Empty States
- [ ] Design empty states (no orders, no wishlist, no jobs)
- [ ] Design error states (network, payment failed, verification)
- [ ] Design loading states (skeleton screens, spinners)
- [ ] Design success states (payment confirmed, booking successful)
- [ ] Write copy for all states

### Accessibility Audit
- [ ] Run contrast checker on all screens
- [ ] Verify all touch targets (44×44px minimum)
- [ ] Check that color isn't the only differentiator
- [ ] Verify focus states on all interactive elements
- [ ] Test with screen reader (VoiceOver iOS, TalkBack Android)
- [ ] Document any issues and fixes

**Progress**: ___/6 major areas complete

---

## Phase 5: Prototypes & Handoff (Week 5-6)

### Interactive Prototypes
- [ ] Customer discovery flow: Home → Search → Profile → Book
- [ ] Customer payment flow: Confirmation → Payment → Success
- [ ] Customer tracking flow: Status → Delivery → Review
- [ ] Tailor acceptance flow: Dashboard → Job details → Accept
- [ ] Tailor earning flow: Dashboard → Earnings → Payout
- [ ] All interactions working (taps, scrolls, modal opens)

### Component Specifications
- [ ] Button specs (all variations, states, dimensions)
- [ ] Card specs (measurements, spacing, content)
- [ ] Input specs (sizing, states, validation)
- [ ] Navigation specs (safe areas, state management)
- [ ] Modal specs (sizing, animation, overlay)

### Screen Specifications
- [ ] Dimensions for all customer screens
- [ ] Dimensions for all tailor screens
- [ ] Spacing measurements (px values)
- [ ] Safe area notes
- [ ] Responsive behavior documented

### Asset Exports
- [ ] Icons (24px, 32px)
- [ ] Icons @2x and @3x variants
- [ ] App icon (1024px, 192px)
- [ ] Splashscreen design
- [ ] Product category images
- [ ] Onboarding illustrations (3-4)

### Developer Handoff
- [ ] Design specifications document
- [ ] Color codes (hex, RGB, RGBA)
- [ ] Typography specifications (font, size, weight, line-height)
- [ ] Spacing measurements (all padding/margins)
- [ ] Component interaction specs
- [ ] API endpoints documented
- [ ] Error handling guidelines
- [ ] Success criteria for each feature

### Documentation
- [ ] Design rationale document
- [ ] Accessibility compliance report (WCAG AAA)
- [ ] Animation timing specs
- [ ] Commission calculation example
- [ ] Payment flow diagram
- [ ] Dispute resolution process diagram
- [ ] User flow diagrams (customer & tailor)

**Progress**: ___/7 major deliverables complete

---

## Overall Progress

| Phase | Status | Completion |
|-------|--------|-----------|
| Phase 1: Design System | Not Started | 0% |
| Phase 2: Customer App | Not Started | 0% |
| Phase 3: Tailor App | Not Started | 0% |
| Phase 4: Refinement | Not Started | 0% |
| Phase 5: Handoff | Not Started | 0% |
| **TOTAL** | **Not Started** | **0%** |

---

## Success Criteria Checklist

Before final delivery, verify:

- [ ] All screens designed in both light & dark modes
- [ ] All components have all states (default, hover, active, disabled, error)
- [ ] Colors use design tokens consistently
- [ ] Typography follows scale (no arbitrary sizes)
- [ ] Spacing uses 8px grid consistently
- [ ] Touch targets minimum 44×44px
- [ ] Color contrast meets WCAG AAA (4.5:1)
- [ ] Icons are 24px or 32px (consistent)
- [ ] Interactive elements have clear feedback states
- [ ] Loading & empty states designed
- [ ] Responsive behavior documented for all breakpoints
- [ ] Prototype includes all key user flows
- [ ] Component library complete & organized
- [ ] Asset exports prepared (icons, images, app icon)
- [ ] Developer handoff specs complete (colors, typography, spacing)
- [ ] Accessibility review completed
- [ ] Dark mode color contrast verified
- [ ] Payment flow visualized & documented
- [ ] Commission breakdown examples provided
- [ ] Figma file organized & ready for handoff

**All success criteria met**: [ ]

---

## Notes & Observations

Add any findings, decisions, or notes here as you work through each phase:

```
Phase 1 Notes:
- 

Phase 2 Notes:
-

Phase 3 Notes:
-

Phase 4 Notes:
-

Phase 5 Notes:
-
```
