# Design System - Simple Element Design

## Overview

This document defines the comprehensive design system for all components in the Simple Element Design project. Every component, regardless of type, must adhere to these standards to maintain consistency, clarity, and usability.

---

## 1. Design Principles

### 1.1 Core Philosophy: Keep It Simple

All elements must prioritize **simplicity and clarity** over complexity.

| Principle | Description | Example |
|-----------|-------------|---------|
| **Simplicity** | Minimal visual clutter, one purpose per element | Button = single action |
| **Clarity** | Clear labels and obvious functionality | "Submit" not "Go" |
| **Consistency** | Uniform styling across all elements | All buttons use same style |
| **Accessibility** | WCAG AA compliance, readable for all users | High contrast, clear text |
| **Usability** | Intuitive, no training required | Standard conventions |

### 1.2 Design Process

```
1. Identify the UI Element
   └─ button, card, input, checkbox, etc.

2. Define Its Purpose
   └─ Single, clear function

3. Choose a Color
   └─ From the approved palette

4. Add a Label
   └─ Clear, descriptive text

5. Test for Clarity
   └─ Can a beginner understand it?

6. Document
   └─ Usage, variations, accessibility notes
```

---

## 2. Color Palette

### 2.1 Primary Colors

| Color Name | Hex Value | RGB | Usage |
|-----------|-----------|-----|-------|
| **Primary Blue** | `#2563EB` | 37, 99, 235 | Main actions, primary buttons |
| **Success Green** | `#10B981` | 16, 185, 129 | Success states, confirmations |
| **Warning Orange** | `#F59E0B` | 245, 158, 11 | Warnings, cautions |
| **Danger Red** | `#EF4444` | 239, 68, 68 | Errors, deletions, danger |
| **Neutral Gray** | `#6B7280` | 107, 114, 128 | Disabled, secondary text |

### 2.2 Neutral Colors

| Color Name | Hex Value | RGB | Usage |
|-----------|-----------|-----|-------|
| **White** | `#FFFFFF` | 255, 255, 255 | Backgrounds, primary text |
| **Light Gray** | `#F3F4F6` | 243, 244, 246 | Secondary backgrounds |
| **Dark Gray** | `#1F2937` | 31, 41, 55 | Primary text, headings |
| **Black** | `#000000` | 0, 0, 0 | Borders, emphasis |

### 2.3 Color Usage Guidelines

- **Primary Actions:** Use Primary Blue (#2563EB)
- **Success Messages:** Use Success Green (#10B981)
- **Warnings:** Use Warning Orange (#F59E0B)
- **Errors:** Use Danger Red (#EF4444)
- **Disabled States:** Use Neutral Gray (#6B7280)
- **Text:** Use Dark Gray (#1F2937) on light backgrounds
- **Backgrounds:** Use White (#FFFFFF) or Light Gray (#F3F4F6)

---

## 3. Typography

### 3.1 Font Family

- **Primary Font:** `Segoe UI`, `Roboto`, `system-ui`, `sans-serif`
- **Fallback:** System default sans-serif fonts

### 3.2 Font Sizes & Hierarchy

| Element | Size | Weight | Line Height | Use Case |
|---------|------|--------|-------------|----------|
| **Heading 1** | 32px | 700 (Bold) | 1.2 | Page titles |
| **Heading 2** | 24px | 700 (Bold) | 1.3 | Section titles |
| **Heading 3** | 20px | 600 (Semibold) | 1.4 | Subsection titles |
| **Body Large** | 16px | 400 (Regular) | 1.5 | Main text, buttons |
| **Body Regular** | 14px | 400 (Regular) | 1.5 | Secondary text |
| **Small Text** | 12px | 400 (Regular) | 1.4 | Captions, labels |

### 3.3 Typography Guidelines

- Always use **clear, readable fonts** (sans-serif preferred)
- Minimum font size: **12px** for accessible reading
- Labels must be **bold or semibold** (600+ weight)
- Maintain consistent hierarchy across components

---

## 4. Spacing & Layout

### 4.1 Spacing Scale

Use multiples of **8px** for consistent spacing:

| Scale | Size | Usage |
|-------|------|-------|
| **xs** | 4px | Tight spacing, icon gaps |
| **sm** | 8px | Small margins, padding |
| **md** | 16px | Medium margins, component padding |
| **lg** | 24px | Large margins, section spacing |
| **xl** | 32px | Extra large spacing, section separation |
| **2xl** | 48px | Major section spacing |

### 4.2 Component Spacing

```
Button:
  - Padding: 12px (vertical) × 24px (horizontal)
  - Min height: 40px
  - Border radius: 4px

Card:
  - Padding: 16px (sm component) to 24px (lg component)
  - Border radius: 8px
  - Box shadow: 0 1px 3px rgba(0,0,0,0.1)

Input:
  - Height: 40px
  - Padding: 8px 12px
  - Border: 1px solid #E5E7EB
  - Border radius: 4px
```

---

## 5. Component Standards

### 5.1 Basic UI Elements

Every component must have:

✅ **Clear Purpose** - One primary function
✅ **Descriptive Label** - Text that explains what it does
✅ **Appropriate Color** - From the approved palette
✅ **Consistent Sizing** - Following the spacing scale
✅ **Visual Feedback** - Hover, active, disabled states
✅ **Documentation** - Usage, variations, accessibility notes

### 5.2 Component States

Every component should support these states:

| State | Description | Visual Change |
|-------|-------------|----------------|
| **Default** | Normal, inactive state | Standard styling |
| **Hover** | User hovers over element | Slight color change, cursor pointer |
| **Active/Focus** | Element is selected/focused | Border highlight, color emphasis |
| **Disabled** | Element cannot be interacted with | Gray color, opacity 0.6, cursor not-allowed |
| **Loading** | Element is processing | Spinner, disabled state |
| **Error** | Invalid input or action failure | Red border, error message, danger color |
| **Success** | Action completed successfully | Green color, success message |

### 5.3 Accessibility Requirements

All components **MUST** meet WCAG AA standards:

- ✅ **Color Contrast:** Minimum 4.5:1 ratio for text
- ��� **Keyboard Navigation:** Fully navigable with Tab key
- ✅ **Focus Indicators:** Clear visual focus state
- ✅ **ARIA Labels:** Proper semantic HTML and ARIA attributes
- ✅ **Screen Readers:** Compatible with assistive technologies
- ✅ **Text Alternatives:** Images and icons have text descriptions

---

## 6. Button Component Specifications

### 6.1 Button Types

```
PRIMARY BUTTON
┌─────────────────────┐
│   Submit  (Blue)    │  ← Clear label, Primary color
└─────────────────────┘

SECONDARY BUTTON
┌─────────────────────┐
│   Cancel  (Gray)    │  ← Gray/neutral color
└─────────────────────┘

SUCCESS BUTTON
┌─────────────────────┐
│  Confirm  (Green)   │  ← Success color
└─────────────────────┘

DANGER BUTTON
┌─────────────────────┐
│   Delete  (Red)     │  ← Danger color
└─────────────────────┘
```

### 6.2 Button Specifications

| Property | Value |
|----------|-------|
| **Height** | 40px |
| **Padding** | 12px (vertical), 24px (horizontal) |
| **Border Radius** | 4px |
| **Font Size** | 14px |
| **Font Weight** | 600 (Semibold) |
| **Cursor** | pointer |
| **Transition** | 0.2s ease |

---

## 7. Card Component Specifications

### 7.1 Card Structure

```
┌────────────────────────────────┐
│    Card Title (Optional)       │  ← Heading
├────────────────────────────────┤
│                                │
│   Card Content / Description   │  ← Body text
│                                │
├────────────────────────────────┤
│     [Button]  [Button]         │  ← Actions (Optional)
└────────────────────────────────┘
```

### 7.2 Card Specifications

| Property | Value |
|----------|-------|
| **Padding** | 16px - 24px |
| **Border Radius** | 8px |
| **Background** | White (#FFFFFF) |
| **Border** | 1px solid #E5E7EB |
| **Box Shadow** | 0 1px 3px rgba(0,0,0,0.1) |
| **Hover Shadow** | 0 4px 6px rgba(0,0,0,0.15) |

---

## 8. Input Component Specifications

### 8.1 Input Types

- Text Input
- Email Input
- Password Input
- Textarea
- Select/Dropdown
- Checkbox
- Radio Button

### 8.2 Input Specifications

| Property | Value |
|----------|-------|
| **Height** | 40px |
| **Padding** | 8px 12px |
| **Border** | 1px solid #E5E7EB |
| **Border Radius** | 4px |
| **Font Size** | 14px |
| **Focus Border** | 2px solid #2563EB |
| **Focus Outline** | None (use border) |
| **Disabled Background** | #F3F4F6 |
| **Disabled Opacity** | 0.6 |

---

## 9. Documentation Template

Every component must include documentation following this template:

```markdown
## [Component Name]

### Overview
Brief description of what this component is and its purpose.

### Visual Design
[Design specifications, colors, sizing]

### States
- Default
- Hover
- Active/Focus
- Disabled
- [Other relevant states]

### Usage
How and when to use this component.

### Examples
Code or design examples showing proper usage.

### Accessibility
WCAG compliance notes, ARIA requirements, keyboard navigation.

### Variations
Different types or styles of this component.

### Do's and Don'ts
✅ Do: Use for [purpose]
❌ Don't: Use for [incorrect usage]
```

---

## 10. Version Control & Updates

| Version | Date | Changes |
|---------|------|---------|
| **1.0.0** | 2026-07-02 | Initial design system release |

## 11. Design Tools & Resources

**Recommended Tools:**
- Figma (Collaborative design)
- Adobe XD (Professional design)
- Sketch (Mac design tool)

**Color Tools:**
- [Coolors.co](https://coolors.co) - Color palette generator
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) - WCAG compliance

**Typography:**
- [Google Fonts](https://fonts.google.com) - Free font library
- [Font Pair](https://www.fontpair.co) - Font combination suggestions

---

## 12. Enforcement & Review Process

Every contribution must:

1. ✅ Follow all design system standards
2. ✅ Include proper documentation
3. ✅ Pass design review
4. ✅ Meet accessibility requirements
5. ✅ Be tested and approved

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the full contribution process.

---

**Last Updated:** 2026-07-02
**Maintained By:** Design System Team
**Questions?** Open an issue in the repository
