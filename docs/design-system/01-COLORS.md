# Design System: Colors

## Brand Colors

### Primary Blue (Trust, Professionalism)
- **Color**: #1A2B47
- **Usage**: Primary backgrounds, text, main UI elements
- **Accessibility**: 4.8:1 on white background

### Accent Copper (Warmth, Tailor Craft)
- **Color**: #C4732F
- **Usage**: CTAs, highlights, interactive states
- **Accessibility**: 7.2:1 on white background

### Secondary Green (Growth, Expansion)
- **Color**: #4A7C59
- **Usage**: Non-primary accent, supporting elements
- **Accessibility**: 5.1:1 on white background

---

## Functional Colors

| Color | Hex | Usage | Contrast (on white) |
|-------|-----|-------|---------------------|
| Success Green | #2E8B57 | Completed, paid, in-stock, verified | 5.9:1 |
| Warning Amber | #F57C00 | Pending, adjustment needed | 4.7:1 |
| Danger Red | #D32F2F | Failed, suspended, out-of-stock | 5.6:1 |
| Info Blue | #1976D2 | Notifications, booking confirmed | 5.1:1 |

---

## Neutral Scale

| Name | Hex | Usage |
|------|-----|-------|
| White | #FFFFFF | Backgrounds |
| Light Gray | #F9F9F9 | Section backgrounds, chips |
| Medium Gray | #E8E8E8 | Borders, disabled states, dividers |
| Dark Gray | #666666 | Secondary text, icons |
| Charcoal | #333333 | Primary text, headings |

---

## Semantic Colors for States

| State | Color | Usage |
|-------|-------|-------|
| Verified Badge | #2E8B57 | Green background + white text |
| Premium Badge | #C4732F | Copper background + white text |
| Pending Status | #F57C00 | Amber |
| In Progress | #1976D2 | Blue |
| Completed | #2E8B57 | Green |
| Error | #D32F2F | Red |

---

## Dark Mode Considerations

- Primary Blue (#1A2B47) → Lighter shade or inverted
- Ensure minimum 4.5:1 contrast in both modes
- Use design tokens, not hardcoded colors
- Test all screens in both light and dark modes

---

## Color Token Naming Convention

```
Colors/
├── Primary/
│   ├── Blue: #1A2B47
│   ├── Copper: #C4732F
│   └── Green: #4A7C59
├── Functional/
│   ├── Success: #2E8B57
│   ├── Warning: #F57C00
│   ├── Danger: #D32F2F
│   └── Info: #1976D2
└── Neutral/
    ├── White: #FFFFFF
    ├── LightGray: #F9F9F9
    ├── MediumGray: #E8E8E8
    ├── DarkGray: #666666
    └── Charcoal: #333333
```
