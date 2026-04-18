# Design System: Typography

## Font Stack

- **Headings**: Inter, Outfit, or SF Pro Display (preferred: Inter 600-700)
- **Body**: Inter, Roboto, or SF Pro Text (preferred: Inter 400-500)
- **Monospace** (prices, codes): SF Mono or Courier New

---

## Type Scale

| Name | Size | Weight | Line-Height | Usage |
|------|------|--------|-------------|-------|
| **H1** | 32-36px | 700 | 1.2 | Hero titles, app name, main page titles |
| **H2** | 24-28px | 600 | 1.3 | Section headers, modal titles |
| **H3** | 18-20px | 600 | 1.4 | Subsection titles, card titles |
| **Body Large** | 16px | 500 | 1.5 | Card titles, emphasis text |
| **Body Regular** | 14px | 400 | 1.5 | Description text, default body copy |
| **Label** | 12px | 500 | 1.4 | Input labels, captions, button text |
| **Micro** | 11px | 400 | 1.4 | Tags, badges, hints, secondary info |

---

## Typography Examples

### H1: "TailorHub"
```
Font: Inter
Size: 36px
Weight: 700
Line-height: 1.2
Color: #1A2B47
```

### H2: "Popular Tailors Near You"
```
Font: Inter
Size: 28px
Weight: 600
Line-height: 1.3
Color: #333333
```

### H3: "Saree Blouse Tailoring"
```
Font: Inter
Size: 20px
Weight: 600
Line-height: 1.4
Color: #333333
```

### Body Regular: Description text
```
Font: Inter
Size: 14px
Weight: 400
Line-height: 1.5
Color: #666666
```

---

## Typography Tokens for Figma

```
Typography/
├── H1: Inter/36px/700/1.2
├── H2: Inter/28px/600/1.3
├── H3: Inter/20px/600/1.4
├── BodyLarge: Inter/16px/500/1.5
├── BodyRegular: Inter/14px/400/1.5
├── Label: Inter/12px/500/1.4
└── Micro: Inter/11px/400/1.4
```

---

## Accessibility Guidelines

- **Minimum font size**: 12px (only for micro text/captions)
- **Line-height minimum**: 1.4 for readability
- **Visual hierarchy**: Use size + weight for distinction, not color alone
- **High contrast**: Dark text on light backgrounds (minimum 4.5:1)

---

## Usage by Screen Component

| Component | Typography | Example |
|-----------|------------|---------|
| App title | H1 | "TailorHub" |
| Section header | H2 | "Popular Tailors" |
| Card title | Body Large (16px) | "Raj's Tailoring Shop" |
| Description | Body Regular (14px) | "Specializing in sarees..." |
| Input label | Label (12px) | "Select service type" |
| Badge/tag | Micro (11px) | "Available today" |
| Button text | Label (12px) | "Book Now" |
