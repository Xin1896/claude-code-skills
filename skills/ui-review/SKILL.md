---
name: ui-review
description: Review UI/UX design for accessibility, usability, visual hierarchy, and best practices. Use when user asks to check or audit a web interface.
allowed-tools: Read, Glob, Grep
---

# UI/UX Review Skill

Perform comprehensive UI/UX audits on web interfaces.

## Review Checklist

### 1. Visual Hierarchy
- [ ] Clear focal points and call-to-actions
- [ ] Consistent heading sizes (h1 > h2 > h3)
- [ ] Proper use of whitespace
- [ ] Logical reading flow (F-pattern or Z-pattern)

### 2. Color & Contrast
- [ ] WCAG AA contrast ratio (4.5:1 for text)
- [ ] Color not sole indicator of meaning
- [ ] Consistent color palette
- [ ] Hover/focus states visible

### 3. Typography
- [ ] Readable font sizes (min 16px body)
- [ ] Line height 1.4-1.6 for body text
- [ ] Max line width 60-80 characters
- [ ] Font pairing harmony

### 4. Layout & Spacing
- [ ] Consistent spacing system (8px grid)
- [ ] Responsive breakpoints
- [ ] Mobile-first approach
- [ ] No horizontal scroll on mobile

### 5. Accessibility (a11y)
- [ ] Alt text for images
- [ ] ARIA labels where needed
- [ ] Keyboard navigation works
- [ ] Focus indicators visible
- [ ] Skip links for navigation
- [ ] Form labels associated with inputs

### 6. Interaction Design
- [ ] Clickable areas large enough (44x44px touch)
- [ ] Loading states present
- [ ] Error states clear and helpful
- [ ] Success feedback provided
- [ ] Animations not excessive

### 7. Performance Indicators
- [ ] Images optimized (WebP, lazy loading)
- [ ] CSS not bloated
- [ ] No render-blocking resources
- [ ] Critical CSS inlined

## Output Format

Provide findings as:

```
## UI Review Report

### Critical Issues (Must Fix)
- Issue description
- Location in code
- Recommended fix

### Warnings (Should Fix)
- Issue description
- Impact on UX
- Suggested improvement

### Suggestions (Nice to Have)
- Enhancement idea
- Expected benefit
```
