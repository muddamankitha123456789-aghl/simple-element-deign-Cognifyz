# Component Design Template & Library

This document provides design templates and starter code for creating UI components following the Simple Element Design system.

---

## 📐 Table of Contents

1. [Component Template](#component-template)
2. [Button Component Library](#button-component-library)
3. [Card Component Library](#card-component-library)
4. [Input Component Library](#input-component-library)
5. [Design Export Checklist](#design-export-checklist)

---

## Component Template

Use this template as a starting point for every new component.

### Template Structure

```
components/
├── [component-name]/
│   ├── index.html              # Main component file
│   ├── styles.css              # Component styles
│   ├── script.js               # JavaScript (if needed)
│   ├── README.md               # Documentation
│   ├── examples.md             # Usage examples
│   └── accessibility.md        # WCAG compliance notes
```

### README Template

Every component needs a README.md:

```markdown
# [Component Name]

## 🎯 Overview
What this component does and when to use it.

## 📋 Specifications

### Visual Properties
- **Height:** [pixels]
- **Padding:** [measurements]
- **Border Radius:** [pixels]
- **Colors:** [list colors]
- **Typography:** [font size, weight]

### States
- Default (normal)
- Hover
- Active/Focus
- Disabled
- Error
- Success

## 💻 HTML Structure

\`\`\`html
<!-- Basic example -->
\`\`\`

## 🎨 CSS Classes

| Class | Purpose |
|-------|---------|

## ♿ Accessibility

- WCAG Level: AA
- Keyboard: Fully navigable
- Screen Reader: Compatible

## 📖 Usage

[Examples and usage patterns]

## ⚠️ Do's and Don'ts

✅ Do
- [Appropriate use]

❌ Don't
- [Inappropriate use]
```

---

## Button Component Library

### Template: Button Component

```markdown
# Button Component

## Overview
A clickable element that triggers an action or navigation.

## Specifications

### Base Button
- **Height:** 40px
- **Padding:** 12px (vertical) × 24px (horizontal)
- **Border Radius:** 4px
- **Font Size:** 14px
- **Font Weight:** 600 (Semibold)
- **Min Width:** 120px
- **Cursor:** pointer

### Color Variants

| Variant | Background | Text Color | Hover Background | Usage |
|---------|------------|-----------|-----------------|-------|
| Primary | #2563EB | #FFFFFF | #1D4ED8 | Main actions |
| Secondary | #E5E7EB | #1F2937 | #D1D5DB | Alternative actions |
| Success | #10B981 | #FFFFFF | #059669 | Confirm actions |
| Danger | #EF4444 | #FFFFFF | #DC2626 | Delete/destructive |

## HTML

\`\`\`html
<!-- Primary Button -->
<button class="btn btn-primary" type="button">Submit</button>

<!-- Secondary Button -->
<button class="btn btn-secondary" type="button">Cancel</button>

<!-- Success Button -->
<button class="btn btn-success" type="button">Confirm</button>

<!-- Danger Button -->
<button class="btn btn-danger" type="button">Delete</button>

<!-- Disabled Button -->
<button class="btn btn-primary" disabled>Disabled</button>

<!-- Loading Button -->
<button class="btn btn-primary is-loading" disabled>
  <span class="spinner"></span> Loading...
</button>
\`\`\`

## CSS

\`\`\`css
/* Base button styles */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 40px;
  padding: 12px 24px;
  border-radius: 4px;
  border: none;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
  text-decoration: none;
  min-width: 120px;
}

/* Primary variant */
.btn-primary {
  background-color: #2563EB;
  color: #FFFFFF;
}

.btn-primary:hover:not(:disabled) {
  background-color: #1D4ED8;
  box-shadow: 0 4px 6px rgba(37, 99, 235, 0.2);
}

.btn-primary:active:not(:disabled) {
  background-color: #1E40AF;
}

/* Secondary variant */
.btn-secondary {
  background-color: #E5E7EB;
  color: #1F2937;
  border: 1px solid #D1D5DB;
}

.btn-secondary:hover:not(:disabled) {
  background-color: #D1D5DB;
}

/* Success variant */
.btn-success {
  background-color: #10B981;
  color: #FFFFFF;
}

.btn-success:hover:not(:disabled) {
  background-color: #059669;
}

/* Danger variant */
.btn-danger {
  background-color: #EF4444;
  color: #FFFFFF;
}

.btn-danger:hover:not(:disabled) {
  background-color: #DC2626;
}

/* Disabled state */
.btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

/* Focus state for accessibility */
.btn:focus {
  outline: 2px solid #2563EB;
  outline-offset: 2px;
}

/* Size variants */
.btn-sm {
  height: 32px;
  padding: 8px 16px;
  font-size: 12px;
}

.btn-lg {
  height: 48px;
  padding: 16px 32px;
  font-size: 16px;
}

/* Full width button */
.btn-block {
  width: 100%;
}

/* Loading state */
.btn.is-loading {
  pointer-events: none;
}

.spinner {
  display: inline-block;
  width: 14px;
  height: 14px;
  border: 2px solid rgba(255, 255, 255, 0.3);
  border-top-color: #FFFFFF;
  border-radius: 50%;
  animation: spin 0.6s linear infinite;
  margin-right: 8px;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}
\`\`\`

## Accessibility

- ✅ WCAG AA compliant
- ✅ Keyboard navigable (Tab, Enter, Space)
- ✅ Focus indicators visible
- ✅ Semantic HTML (<button>)
- ✅ Proper color contrast (4.5:1)
- ✅ Screen reader compatible
- ✅ ARIA labels for icon-only buttons

## Examples

### Form Submission
\`\`\`html
<form>
  <input type="text" placeholder="Enter name" required>
  <button class="btn btn-primary" type="submit">Submit</button>
</form>
\`\`\`

### Action Buttons
\`\`\`html
<div class="button-group">
  <button class="btn btn-primary">Save</button>
  <button class="btn btn-secondary">Cancel</button>
</div>
\`\`\`

### Confirmation Dialog
\`\`\`html
<div class="dialog">
  <p>Are you sure?</p>
  <button class="btn btn-danger">Delete</button>
  <button class="btn btn-secondary">Cancel</button>
</div>
\`\`\`

## Do's and Don'ts

✅ **Do:**
- Use clear, action-oriented labels ("Submit", "Delete", "Confirm")
- Provide visual feedback on all states
- Use appropriate colors for the action (danger=red)
- Ensure sufficient spacing around buttons
- Use aria-labels for icon-only buttons

❌ **Don't:**
- Use vague labels ("Click here", "Go", "Do it")
- Disable buttons without explanation
- Use too many different button styles
- Make buttons too large or too small
- Forget focus indicators
\`\`\`

---

## Card Component Library

### Template: Card Component

```markdown
# Card Component

## Overview
A container for grouping related content with a consistent visual treatment.

## Specifications

### Base Card
- **Padding:** 16px (small) or 24px (large)
- **Border Radius:** 8px
- **Background:** #FFFFFF
- **Border:** 1px solid #E5E7EB
- **Box Shadow:** 0 1px 3px rgba(0, 0, 0, 0.1)
- **Hover Shadow:** 0 4px 6px rgba(0, 0, 0, 0.15)

## HTML

\`\`\`html
<!-- Basic Card -->
<div class="card">
  <div class="card-body">
    <p>Card content goes here</p>
  </div>
</div>

<!-- Card with Title -->
<div class="card">
  <div class="card-header">
    <h3 class="card-title">Card Title</h3>
  </div>
  <div class="card-body">
    <p>Card content goes here</p>
  </div>
</div>

<!-- Card with Actions -->
<div class="card">
  <div class="card-header">
    <h3 class="card-title">Card Title</h3>
  </div>
  <div class="card-body">
    <p>Card content goes here</p>
  </div>
  <div class="card-footer">
    <button class="btn btn-primary">Action</button>
    <button class="btn btn-secondary">Cancel</button>
  </div>
</div>
\`\`\`

## CSS

\`\`\`css
.card {
  background-color: #FFFFFF;
  border: 1px solid #E5E7EB;
  border-radius: 8px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  transition: box-shadow 0.2s ease;
  overflow: hidden;
}

.card:hover {
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.15);
}

.card-header {
  padding: 16px 24px;
  border-bottom: 1px solid #E5E7EB;
}

.card-title {
  margin: 0;
  font-size: 18px;
  font-weight: 600;
  color: #1F2937;
}

.card-body {
  padding: 16px 24px;
}

.card-body p {
  margin: 0;
  color: #4B5563;
  line-height: 1.6;
}

.card-footer {
  padding: 16px 24px;
  border-top: 1px solid #E5E7EB;
  display: flex;
  gap: 8px;
  justify-content: flex-end;
}
\`\`\`

## Accessibility

- ✅ Semantic structure (headings, sections)
- ✅ Proper heading hierarchy
- ✅ WCAG AA compliant
- ✅ Screen reader friendly

## Do's and Don'ts

✅ Do:
- Keep content organized and scannable
- Use clear headings
- Limit content to related items

❌ Don't:
- Overcrowd cards with information
- Use poor color contrast
- Forget section headings
\`\`\`

---

## Input Component Library

### Template: Input Component

```markdown
# Input Component

## Overview
Form input elements for collecting user data.

## Specifications

### Text Input
- **Height:** 40px
- **Padding:** 8px 12px
- **Border:** 1px solid #E5E7EB
- **Border Radius:** 4px
- **Font Size:** 14px
- **Focus Border:** 2px solid #2563EB

## HTML

\`\`\`html
<!-- Text Input -->
<input type="text" class="input" placeholder="Enter text">

<!-- Email Input -->
<input type="email" class="input" placeholder="Enter email">

<!-- Password Input -->
<input type="password" class="input" placeholder="Enter password">

<!-- With Label -->
<label class="input-label" for="username">Username</label>
<input type="text" class="input" id="username" placeholder="Enter username">

<!-- Disabled Input -->
<input type="text" class="input" disabled value="Disabled">

<!-- Error State -->
<input type="text" class="input is-error" value="Invalid input">
<span class="error-message">This field is required</span>

<!-- Success State -->
<input type="text" class="input is-success" value="Valid input">
\`\`\`

## CSS

\`\`\`css
.input {
  height: 40px;
  padding: 8px 12px;
  border: 1px solid #E5E7EB;
  border-radius: 4px;
  font-size: 14px;
  font-family: inherit;
  transition: all 0.2s ease;
}

.input:hover {
  border-color: #D1D5DB;
}

.input:focus {
  outline: none;
  border-color: #2563EB;
  box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1);
}

.input:disabled {
  background-color: #F3F4F6;
  color: #9CA3AF;
  cursor: not-allowed;
  opacity: 0.6;
}

.input.is-error {
  border-color: #EF4444;
}

.input.is-error:focus {
  box-shadow: 0 0 0 3px rgba(239, 68, 68, 0.1);
}

.input.is-success {
  border-color: #10B981;
}

.input.is-success:focus {
  box-shadow: 0 0 0 3px rgba(16, 185, 129, 0.1);
}

.input-label {
  display: block;
  margin-bottom: 8px;
  font-size: 14px;
  font-weight: 600;
  color: #1F2937;
}

.error-message {
  display: block;
  margin-top: 4px;
  color: #EF4444;
  font-size: 12px;
}
\`\`\`

## Accessibility

- ✅ Associated labels (<label for="id">)
- ✅ Proper ARIA attributes
- ✅ Error messages linked to inputs
- ✅ Keyboard navigable
- ✅ Clear focus indicators

## Do's and Don'ts

✅ Do:
- Always provide labels
- Show error messages clearly
- Validate on submit
- Provide helpful placeholders

❌ Don't:
- Rely only on placeholders
- Disable inputs without reason
- Use poor contrast colors
- Forget focus styles
\`\`\`

---

## Design Export Checklist

Use this checklist when exporting designs from Figma, Sketch, or Adobe XD:

### Before Export

- [ ] Component follows DESIGN_SYSTEM.md
- [ ] All colors match the approved palette
- [ ] Typography matches the specification
- [ ] Spacing uses 8px scale
- [ ] All states are included (hover, focus, disabled, etc.)
- [ ] Component has a clear, descriptive name
- [ ] Accessibility guidelines are met

### Export Settings

- [ ] Export as PNG or SVG (vector preferred)
- [ ] Include all variations/states in separate files
- [ ] Use consistent naming convention
- [ ] Include design specifications document
- [ ] Add usage guidelines

### Documentation

- [ ] README.md created with specifications
- [ ] Examples provided
- [ ] Accessibility notes documented
- [ ] Do's and Don'ts listed
- [ ] Color hex values documented

### Submission

- [ ] All files organized in component folder
- [ ] Code samples included
- [ ] Ready for review process

---

## Quick Start: Creating a New Component

### Step 1: Define Purpose
- What is this component for?
- When should it be used?

### Step 2: Design Phase
1. Sketch basic layout
2. Apply design system colors
3. Define all states
4. Create documentation

### Step 3: Development Phase
1. Write semantic HTML
2. Add CSS with design system values
3. Implement states (hover, focus, etc.)
4. Add accessibility attributes

### Step 4: Documentation
1. Create README.md
2. Add HTML/CSS examples
3. Document accessibility
4. List do's and don'ts

### Step 5: Testing
1. Test keyboard navigation
2. Test with screen readers
3. Verify color contrast
4. Test in multiple browsers

### Step 6: Review
1. Self-review against DESIGN_SYSTEM.md
2. Submit for peer review
3. Address feedback
4. Merge!

---

## Resources

- **Color Tools:** [Coolors.co](https://coolors.co), [Contrast Checker](https://webaim.org/resources/contrastchecker/)
- **Typography:** [Google Fonts](https://fonts.google.com)
- **Accessibility:** [WCAG Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- **Design Tools:** Figma, Sketch, Adobe XD

---

**Last Updated:** 2026-07-02

For questions or issues, please open an issue in the repository.
