# Design System: Spacing & Layout

## 8px Grid System

All spacing must be multiples of 8px for consistency and perfect pixel alignment.

| Name | Pixels | Units | Usage |
|------|--------|-------|-------|
| **xs** | 8px | 1 | Component gaps, small padding |
| **sm** | 16px | 2 | Standard padding, small spacing |
| **md** | 24px | 3 | Section spacing, moderate gaps |
| **lg** | 32px | 4 | Large spacing between sections |
| **xl** | 48px | 6 | Extra large spacing, hero sections |

---

## Layout Standards

| Element | Spacing | Notes |
|---------|---------|-------|
| Standard Padding (Cards, Inputs) | 16px (2 units) | Inside components |
| Section Spacing (Between major sections) | 24px (3 units) | Vertical spacing |
| Card Padding (Content inside cards) | 16px | Consistent internal spacing |
| Gutter (Horizontal margins) | 16px | Between content & screen edges |
| Component Gap (Between elements) | 8px or 16px | Depends on hierarchy |
| Top/Bottom Safe Area | 16px minimum | Account for notch & home indicator |

---

## Touch Target Minimums

- **Interactive Elements**: Minimum 44×44px
- **Minimum Spacing**: 8px between touch targets
- **Button Height**: 48px (includes padding)
- **Icon Size**: 24px (centered in 44×44px minimum target)

---

## Corner Radius

| Element | Radius | Notes |
|---------|--------|-------|
| Standard Components | 8px | Buttons, cards, inputs |
| Large Elements | 12-16px | Modals, bottom sheets |
| Pill-shaped | 20px | Badges, tags, search bars |
| Circular | 50% (full circle) | Avatars, FAB |

---

## Shadows & Elevation

| Level | Usage | CSS |
|-------|-------|-----|
| **Card Shadow (Default)** | Cards at rest | No shadow, subtle border only: 1px solid #E8E8E8 |
| **Card Shadow (Hover)** | Cards, interactive elements | `0px 2px 8px rgba(0,0,0,0.08)` |
| **Button Shadow (Active)** | Button press, active state | `0px 4px 12px rgba(0,0,0,0.12)` |
| **Modal Shadow** | Bottom sheets, modals | `0px 8px 24px rgba(0,0,0,0.15)` |

---

## Responsive Design

### Primary Breakpoint
- **iPhone 14/15**: 390px width
- **Secondary**: Android standard (360px width)
- **Foldables**: Maximum 430px width

### Safe Areas
```
┌─────────────────────────┐
│  [Top App Bar]          │  56px
├─────────────────────────┤
│                         │
│  [Main Content]         │  Full width - 32px gutter
│  (with safe padding)    │  (16px left + 16px right)
│                         │
├─────────────────────────┤
│  [Bottom Tab Nav]       │  56px + safe area
└─────────────────────────┘
```

### Screen Structure (All Screens)
1. **Status bar**: Dark content, white background
2. **App bar**: 56px height with title/logo and actions
3. **Content area**: Full-width, scrollable, 16px horizontal gutter
4. **Bottom navigation**: 56px + safe area inset

---

## Spacing Tokens

```
Spacing/
├── $spacing-xs: 8px
├── $spacing-sm: 16px
├── $spacing-md: 24px
├── $spacing-lg: 32px
└── $spacing-xl: 48px
```

---

## Grid Visualization

```
8px grid applied to all screens:
- 360px width = 45 units (360 ÷ 8)
- 390px width = 48.75 units (390 ÷ 8)
- 430px width = 53.75 units (430 ÷ 8)

Standard layout:
[16px gutter] [326px content] [16px gutter] = 360px total
```
