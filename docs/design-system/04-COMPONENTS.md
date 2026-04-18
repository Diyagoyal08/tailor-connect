# Design System: Components

## Buttons

### Primary Button
- **States**: Default, Hover, Active, Disabled, Loading
- **Dimensions**: Full-width or fit content, 48px height
- **Background**: Accent Copper (#C4732F)
- **Text**: White, 14px, 500 weight
- **Border Radius**: 8px
- **Padding**: 12px horizontal, 12px vertical
- **Touch Target**: Minimum 44×44px

#### Interactive States
- **Hover**: Scale 1.02, shadow increase (0px 2px 8px)
- **Active**: Scale 0.98 (pressed effect)
- **Disabled**: Opacity 50%, cursor not-allowed
- **Loading**: Spinner inside, text hidden

#### Usage
- "Book Now" (discovery to booking CTA)
- "Confirm & Pay" (payment action)
- "Accept Job" (tailor job acceptance)

---

### Secondary Button
- **Dimensions**: 48px height
- **Border**: 2px solid Accent Copper (#C4732F)
- **Background**: Transparent
- **Text**: Accent Copper, 14px, 500 weight
- **Hover**: Light tint background (accent color at 8% opacity)

#### Usage
- "Cancel" (dismissals)
- "Decline" (tailor rejection)
- Filters, secondary actions

---

### Tertiary Button
- **Background**: None
- **Text**: Accent Copper, 14px, underline on hover
- **Active**: Bold text
- **Minimum height**: 48px (can be text-only)

#### Usage
- "Skip", "Learn more"
- Text-only actions

---

### Icon Button
- **Dimensions**: 44×44px minimum
- **Background**: None (or subtle on hover, 8% opacity)
- **Icon**: 24px, centered
- **Active**: Background at 12% opacity

---

### Floating Action Button (FAB)
- **Dimensions**: 56×56px circular
- **Background**: Accent Copper (#C4732F)
- **Icon**: White, 24px
- **Shadow**: 0px 4px 12px rgba(0,0,0,0.15)
- **Interactions**: Scale 1.05 on hover/active

---

## Cards

### Tailor Card (Discovery/List)
- **Dimensions**: Full-width or 2-column grid, 280px height
- **Image**: 120px tall, 16:9 aspect ratio
- **Content**: 160px below image
- **Corner Radius**: 8px
- **Shadow**: 0px 2px 8px rgba(0,0,0,0.08)

#### Content
- Tailor name (16px, bold)
- Rating: "4.8 ⭐" (14px, accent color)
- Distance: "2.3 km away" (12px, secondary)
- Specialization tags: "Sarees, Suits, Bridal" (11px, gray chip)
- Price range: "₹500-2,000" (14px, bold)
- Availability badge: "Available today" (12px, green)

---

### Job Card (Tailor Dashboard)
- **Dimensions**: Full-width, 120px height
- **Layout**: Image left (80×80px), info right (120px)
- **Corner Radius**: 8px

#### Content
- Customer name + location (14px, bold)
- Garment type (12px, secondary)
- Appointment date (12px, secondary)
- Total job value (16px, bold, accent color)
- Status badge (green/amber/blue)

---

### Order Summary Card
- **Dimensions**: Full-width, 160px height
- **Expandable**: Tap to see commission breakdown

#### Content
- Tailoring Base: ₹1,200 (14px)
- Customization: +₹400 (12px, secondary)
- Service fee: +₹200 (12px, secondary)
- **Total**: ₹1,800 (18px, bold, accent color)
- **Expandable**:
  - Platform fee (12%): ₹216 (11px)
  - Tailor receives: ₹1,584 (11px)

---

## Input Fields

### Text Input
- **Height**: 48px minimum
- **Padding**: 12px horizontal, 12px vertical
- **Border**: 1px solid #CCCCCC
- **Corner Radius**: 8px
- **Font**: 14px, regular

#### States
- **Default**: Border #CCCCCC
- **Focus**: Border accent color (#C4732F), 2px, shadow 0px 2px 8px
- **Error**: Border red (#D32F2F), 2px, error text below
- **Disabled**: Background light gray, opacity 50%

---

### Search Input
- **Height**: 48px
- **Width**: Full-width
- **Corner Radius**: 24px (pill-shaped)
- **Layout**: Magnifying glass left (20px), clear (×) button right

---

### Date/Time Picker
- **Height**: 48px
- **Icon**: Calendar or clock (left side)
- **Interaction**: Tap → Modal calendar or time selector

---

### Quantity Selector
- **Height**: 44px
- **Width**: 120px total
- **Layout**: [−40px] | [number 40px] | [+40px]
- **Border**: 1px around group

---

## Chips & Badges

### Active Chip
- **Height**: 32px
- **Background**: Accent Copper (#C4732F)
- **Text**: White, 12px, 500 weight
- **Corner Radius**: 8px
- **Padding**: 6px horizontal, 8px vertical
- **Optional**: × icon to remove

### Status Badge
- **Height**: 24px
- **Corner Radius**: 12px (pill-shaped)
- **Font**: 11px, 500 weight, white text
- **Colors**:
  - Verified: Green (#2E8B57)
  - Premium: Copper (#C4732F)
  - Pending: Amber (#F57C00)
  - Completed: Green (#2E8B57)

---

## Navigation

### Bottom Tab Navigation
- **Height**: 56px
- **Width**: Full-width
- **Items**: 5 tabs (Home, Search, Wishlist/Jobs, Orders, Profile)
- **Active state**: Icon + label in accent color with highlight
- **Inactive state**: Icon + label in dark gray

### Top App Bar
- **Height**: 56px
- **Layout**: Title/logo left, action icons right (search, notifications, profile)
- **Shadow**: Subtle 0px 1px 4px rgba(0,0,0,0.08)
- **Background**: White

### Back Button
- **Dimensions**: 44×44px
- **Icon**: Chevron left or back arrow (20px)
- **Position**: Top-left

---

## Modals & Sheets

### Bottom Sheet
- **Width**: Full-width
- **Height**: Variable (50-90% of screen)
- **Top corners**: Rounded 12-16px
- **Drag handle**: Gray line (2px × 32px, centered at top)
- **Content padding**: 16px
- **Overlay**: Dim (rgba(0,0,0,0.4))

### Alert Dialog
- **Width**: 90% (max 320px), centered
- **Corner Radius**: 12px
- **Padding**: 16px
- **Title**: 18px, bold
- **Message**: 14px, secondary text
- **Buttons**: 2 buttons or 1 full-width

---

## Lists & Sections

### Section Header
- **Title**: 18px, bold, left-aligned
- **Spacing**: 24px before, 12px after
- **Optional**: "See all" link right-aligned

### Divider
- **Height**: 1px
- **Color**: Light gray (#E8E8E8)
- **Spacing**: 12px before/after

### Empty State
- **Icon**: 64-80px, light gray
- **Title**: 16px, bold
- **Message**: 14px, secondary
- **CTA Button**: Primary or secondary below
- **Spacing**: 24px between elements
