# Contributing Guidelines

Welcome to the Simple Element Design project! This document outlines how to contribute while maintaining our design system standards.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Contribution Workflow](#contribution-workflow)
- [Design Requirements](#design-requirements)
- [Code Standards](#code-standards)
- [Documentation Requirements](#documentation-requirements)
- [Review Process](#review-process)
- [FAQ](#faq)

---

## Code of Conduct

All contributors are expected to be respectful, inclusive, and professional. We're building a beginner-friendly project, so let's maintain a supportive community.

---

## Getting Started

### 1. Fork the Repository

```bash
# Click "Fork" on GitHub to create your own copy
```

### 2. Clone Your Fork

```bash
git clone https://github.com/YOUR_USERNAME/simple-element-deign-Cognifyz.git
cd simple-element-deign-Cognifyz
```

### 3. Create a Branch

```bash
# Use descriptive branch names
git checkout -b feature/button-component
git checkout -b fix/card-padding
git checkout -b docs/update-guidelines
```

### 4. Make Your Changes

- Follow the [Design System](./DESIGN_SYSTEM.md)
- Create or update components
- Add documentation

### 5. Commit & Push

```bash
git add .
git commit -m "Add button component with documentation"
git push origin feature/button-component
```

### 6. Submit a Pull Request

- Go to GitHub and create a Pull Request
- Reference any related issues
- Provide a clear description of changes

---

## Contribution Workflow

```
1. Choose an Issue or Task
   └─ Pick from the Issues tab or suggest a new one

2. Create a Feature Branch
   └─ git checkout -b feature/your-feature-name

3. Design the Component
   └─ Follow DESIGN_SYSTEM.md standards

4. Implement the Component
   └─ Write clean, well-documented code

5. Add Documentation
   └─ Include usage guide and accessibility notes

6. Self-Review
   └─ Check all design system requirements

7. Commit & Push
   └─ With clear, descriptive commit messages

8. Submit Pull Request
   └─ Link to related issues

9. Address Feedback
   └─ Work with reviewers to refine

10. Merge & Celebrate! 🎉
    └─ Your contribution is now part of the project
```

---

## Design Requirements

**Every component MUST follow these design system rules:**

### ✅ Mandatory Requirements

1. **Follow the Design System**
   - Review [DESIGN_SYSTEM.md](./DESIGN_SYSTEM.md)
   - Use approved colors, typography, and spacing
   - Maintain consistency with existing components

2. **Use the Color Palette**
   - Primary Blue: `#2563EB`
   - Success Green: `#10B981`
   - Warning Orange: `#F59E0B`
   - Danger Red: `#EF4444`
   - Neutral Gray: `#6B7280`
   - See [DESIGN_SYSTEM.md](./DESIGN_SYSTEM.md) for complete palette

3. **Clear, Descriptive Labels**
   - Every element must have clear text
   - Labels should be concise and understandable
   - ✅ "Submit" ❌ "Go"
   - ✅ "Delete Account" ❌ "Remove"

4. **Appropriate Sizing**
   - Use 8px spacing scale (4, 8, 16, 24, 32, 48px)
   - Button height: 40px
   - Button padding: 12px vertical, 24px horizontal
   - See spacing guidelines in [DESIGN_SYSTEM.md](./DESIGN_SYSTEM.md)

5. **Component States**
   - Default (normal)
   - Hover (visual feedback)
   - Active/Focus (selected state)
   - Disabled (cannot interact)
   - Error (invalid/failure state)
   - Success (completion state)

6. **Accessibility Compliance**
   - WCAG AA standards (minimum)
   - 4.5:1 color contrast ratio
   - Keyboard navigable
   - Screen reader compatible
   - Clear focus indicators

---

## Code Standards

### File Organization

```
components/
├── buttons/
│   ├── button.html          # HTML structure
│   ├── button.css           # Styles
│   ├── button.js            # JavaScript (if needed)
│   ├── README.md            # Documentation
│   └── examples.md          # Usage examples
├── cards/
│   ├── card.html
│   ├── card.css
│   ├── README.md
│   └── examples.md
└── inputs/
    ├── input.html
    ├── input.css
    ├── README.md
    └── examples.md
```

### HTML Standards

```html
<!-- Use semantic HTML -->
<button class="btn btn-primary" aria-label="Submit form">Submit</button>

<!-- ✅ DO: Clear, semantic elements
<button> for buttons
<input> for forms
<a href="..."> for links
<label> for form labels

<!-- ❌ DON'T: Use divs for everything
<div onclick="...">Click</div>
```

### CSS Standards

```css
/* Use consistent naming conventions */
.btn {
  /* Component base styles */
}

.btn-primary {
  /* Primary variant */
}

.btn:hover {
  /* Hover state */
}

.btn:disabled {
  /* Disabled state */
}

/* ✅ DO: Use descriptive class names
.btn-submit
.btn-danger
.btn-lg

/* ❌ DON'T: Use generic or vague names
.button1
.btn-blue
.large-button
```

### JavaScript Standards

```javascript
// Use clear, descriptive function names
function handleButtonClick(event) {
  // Implementation
}

// Use comments for complex logic
// Validate form before submission
if (isFormValid()) {
  submitForm();
}

// ✅ DO: Keep functions small and focused
// ❌ DON'T: Create massive functions with multiple purposes
```

### Color Usage in Code

```css
/* Use CSS variables for consistency */
:root {
  --color-primary: #2563EB;
  --color-success: #10B981;
  --color-warning: #F59E0B;
  --color-danger: #EF4444;
  --color-gray: #6B7280;
}

.btn-primary {
  background-color: var(--color-primary);
}

/* ✅ DO: Reference color variables
/* ❌ DON'T: Hardcode colors scattered throughout
```

---

## Documentation Requirements

### Component Documentation Template

Every component must include a README.md following this structure:

```markdown
# [Component Name]

## Overview
Brief description of the component and its purpose.

## Design Specifications

### Colors
- Primary color: [color with hex]
- States: hover, active, disabled, error, success

### Sizing
- Height: [pixels]
- Padding: [measurements]
- Border radius: [pixels]

### Typography
- Font size: [pixels]
- Font weight: [weight]
- Line height: [measurement]

## HTML Structure
\`\`\`html
[Example HTML code]
\`\`\`

## CSS Classes
| Class | Purpose |
|-------|---------|
| .component-name | Base styles |
| .component-primary | Primary variant |
| etc. | |

## States & Variations

### Default State
Description and code example

### Hover State
Description and code example

### Disabled State
Description and code example

## Usage Examples

### Basic Usage
\`\`\`html
[Example code]
\`\`\`

### With Attributes
\`\`\`html
[Example code]
\`\`\`

## Accessibility

### WCAG Compliance
- ✅ AA level compliance
- ✅ 4.5:1 contrast ratio
- ✅ Keyboard navigable

### ARIA Attributes
| Attribute | Value | Purpose |
|-----------|-------|---------|
| aria-label | "[descriptive text]" | Provides accessible name |
| etc. | | |

### Keyboard Navigation
- Tab: Move to next element
- Shift+Tab: Move to previous element
- Enter/Space: Activate button
- [Other shortcuts]

## Do's and Don'ts

✅ Do
- Use for [appropriate use case]
- Maintain spacing from other elements
- Include descriptive labels

❌ Don't
- Use for [inappropriate use case]
- Override default styling
- Remove focus indicators

## Browser Support
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Questions or Issues?
Open an issue on GitHub or reach out to the team.
```

### Examples Documentation

Create an `examples.md` file showing practical usage:

```markdown
# [Component Name] - Examples

## Example 1: Basic Button
\`\`\`html
<button class="btn btn-primary">Click me</button>
\`\`\`

## Example 2: Disabled Button
\`\`\`html
<button class="btn btn-primary" disabled>Disabled</button>
\`\`\`

## Example 3: With Icon
\`\`\`html
<button class="btn btn-primary">
  <span class="icon">→</span> Submit
</button>
\`\`\`
```

---

## Review Process

### What Reviewers Check

1. **Design System Compliance**
   - ✅ Follows DESIGN_SYSTEM.md
   - ✅ Uses approved colors and typography
   - ✅ Maintains consistency

2. **Code Quality**
   - ✅ Clean, readable code
   - ✅ Follows naming conventions
   - ✅ No unnecessary complexity

3. **Documentation**
   - ✅ Clear README
   - ✅ Usage examples provided
   - ✅ Accessibility notes included

4. **Accessibility**
   - ✅ WCAG AA compliant
   - ✅ Proper color contrast
   - ✅ Keyboard navigable
   - ✅ Screen reader compatible

5. **Testing**
   - ✅ Component works as intended
   - ✅ States function correctly
   - ✅ Cross-browser compatible

### Feedback & Iteration

- Reviewers may request changes
- Address feedback constructively
- Push updates to your branch
- Automated checks will re-run
- Once approved, your PR can be merged

---

## Branch Naming Convention

Use clear, descriptive branch names:

```
feature/[component-name]          # New component
fix/[component-name]              # Bug fix
docs/[section]                    # Documentation
refactor/[component-name]         # Code improvements
```

Examples:
```
feature/button-component
fix/card-padding-issue
docs/update-accessibility-guide
refactor/input-component
```

---

## Commit Message Convention

Write clear commit messages:

```
[Type] Brief description (50 chars max)

Detailed explanation if needed (optional)
- Point 1
- Point 2

Closes #123
```

Types:
- `feat:` New feature or component
- `fix:` Bug fix
- `docs:` Documentation only
- `style:` Code style changes
- `refactor:` Code refactoring
- `test:` Test additions

Examples:
```
feat: Add button component with all states

- Implement primary, secondary, and danger button variants
- Add hover and disabled states
- Include WCAG AA accessibility compliance
- Document usage and keyboard navigation

Closes #42

fix: Correct card padding for mobile devices

docs: Update design system color palette

refactor: Simplify input component CSS
```

---

## Pull Request Template

When submitting a PR, include:

```markdown
## Description
Brief description of what this PR does.

## Type of Change
- [ ] New component
- [ ] Bug fix
- [ ] Documentation update
- [ ] Design system update

## Related Issues
Closes #[issue number]

## Changes Made
- Change 1
- Change 2
- Change 3

## Testing
How was this tested? Include any manual testing steps.

## Checklist
- [ ] I have reviewed the DESIGN_SYSTEM.md
- [ ] My component follows the design standards
- [ ] I have added documentation
- [ ] I have tested accessibility
- [ ] My code follows the code standards
- [ ] I have self-reviewed my changes
```

---

## FAQ

### Q: What if I'm new to design?
**A:** Check the [DESIGN_SYSTEM.md](./DESIGN_SYSTEM.md) and look at existing components for examples. Start with simple components like buttons. Don't hesitate to ask questions in discussions or issues!

### Q: Do I need design software?
**A:** For design contributions, yes (Figma, Sketch, or Adobe XD). For code contributions, you just need a code editor.

### Q: Can I contribute if I'm a beginner?
**A:** Absolutely! This project welcomes all skill levels. We have beginner-friendly tasks. Start with small contributions and build up.

### Q: What if my PR gets rejected?
**A:** That's okay! Feedback helps us maintain quality. Review the comments, make improvements, and resubmit. Learning is part of the process.

### Q: How long does review take?
**A:** Typically 1-3 days, depending on complexity. We aim to provide feedback quickly.

### Q: Can I work on multiple components?
**A:** Yes! One PR per component is recommended for easier review.

### Q: Where can I get help?
**A:** 
- Check existing documentation
- Review similar components
- Open an issue with your question
- Ask in discussions

---

## Recognition

Contributors will be recognized in the project! We appreciate all contributions, from bug fixes to documentation updates.

---

## Support

For questions or issues:
1. Check [DESIGN_SYSTEM.md](./DESIGN_SYSTEM.md)
2. Review existing components
3. Open an issue or discussion
4. Contact the maintainers

---

**Thank you for contributing to Simple Element Design! 🎨**

**Last Updated:** 2026-07-02
