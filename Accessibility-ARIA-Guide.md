**Last Updated:** December 22, 2025  
**Compliance Target:** WCAG 2.1 Level AA
**Author:** Thai Tran (I literally just learned about this, so please update as needed)
---

## Menu

- [Overview](#overview)
- [ARIA Implementation](#aria-implementation)
- [Quick Code Patterns](#quick-code-patterns)
- [Components Reference](#components-reference)
- [Testing Guide](#testing-guide)
- [Developer Checklist](#developer-checklist)

---

## Overview

This guide provides a comprehensive reference for implementing and maintaining accessibility in our Event-Radar app. All code includes ARIA labels, semantic HTML, alt text, and keyboard navigation support.

### Why Accessibility Matters

 **Legal Compliance** - WCAG 2.1 Level AA standards  
 **Inclusive Design** - Serves users with disabilities  
 **Better UX** - Improves usability for everyone  
 **SEO Benefits** - Semantic HTML helps search engines  

---

## ARIA Implementation

### What is ARIA?

ARIA (Accessible Rich Internet Applications) provides semantics that help assistive technologies (screen readers) understand dynamic content and complex interfaces.

### ARIA Attributes Reference

| Attribute | Purpose | Common Use |
|-----------|---------|------------|
| `aria-label` | Provides accessible name | Icon buttons, unlabeled inputs |
| `aria-labelledby` | References heading ID | Groups of related content |
| `aria-describedby` | Extended description | Form hints, error messages |
| `aria-pressed` | Toggle button state | Save/favorites, filters |
| `aria-expanded` | Expanded/collapsed state | Menus, accordions, dropdowns |
| `aria-current="page"` | Current page indicator | Navigation links |
| `aria-hidden="true"` | Hide from screen readers | Decorative icons, overlays |
| `aria-live="polite"` | Announce changes | Loading, success messages |
| `aria-busy="true"` | Loading indicator | Skeleton loaders |
| `role` | Element semantics | Custom interactive elements |

---

## Quick Code Patterns

### 1. Icon-Only Buttons
```tsx
//  DON'T - No label
<button onClick={save}>
  <Heart />
</button>

//  DO - Has aria-label
<button 
  onClick={save} 
  aria-label="Save event"
>
  <Heart aria-hidden="true" />
</button>

//  BETTER - Has aria-label + aria-pressed
<button 
  onClick={save}
  aria-label={isSaved ? "Unsave event" : "Save event"}
  aria-pressed={isSaved}
>
  <Heart aria-hidden="true" />
</button>
```

### 2. Search Inputs
```tsx
//  Properly labeled search
<div className="relative">
  <Search aria-hidden="true" className="absolute left-3" />
  <Input
    type="search"
    placeholder="Search events..."
    aria-label="Search events by title or keyword"
  />
</div>
```

### 3. Filter Groups
```tsx
//  Semantic grouping with labels
<div role="group" aria-labelledby="filter-title">
  <h3 id="filter-title">Categories</h3>
  {categories.map(cat => (
    <button
      key={cat}
      aria-pressed={isSelected(cat)}
      aria-label={`Filter by ${cat}`}
    >
      {cat}
    </button>
  ))}
</div>
```

### 4. Modal Dialogs
```tsx
// Proper modal with grouping
<Dialog>
  <DialogContent aria-label="Event details">
    <DialogTitle>Event Name</DialogTitle>
    
    {/* Categories section */}
    <div role="group" aria-label="Event categories">
      {tags.map(tag => <Badge>{tag}</Badge>)}
    </div>
    
    {/* Details section */}
    <div role="group" aria-label="Event details">
      <div><strong>Date:</strong> {date}</div>
      <div><strong>Time:</strong> {time}</div>
    </div>
    
    {/* Actions section */}
    <div role="group" aria-label="Event actions">
      <button aria-label="Open location in Google Maps">
        Maps
      </button>
    </div>
  </DialogContent>
</Dialog>
```

### 5. Status Messages
```tsx
// Announce loading/errors
<div role="status" aria-live="polite" aria-label="Loading events">
  {/* Skeleton loaders */}
</div>

<div role="status" aria-live="polite">
  Error: Could not load events. Please try again.
</div>
```

### 6. Navigation Links
```tsx
// AVOID - Vague link text
<Link href="/events/123">Click here</Link>

// DO - Descriptive link text
<Link href="/events/123">Learn more about React Workshop</Link>

// Current page indicator
<Link 
  href="/events"
  aria-current={pathname === "/events" ? "page" : undefined}
>
  Events
</Link>
```

### 7. Images
```tsx
// Descriptive alt text
<Image 
  src={event.image_url} 
  alt="Banner for React Workshop event"
/>

// Placeholder
<Image 
  src="/placeholder.png" 
  alt="Placeholder for event with no image"
/>

// Decorative (skip from screen readers)
<div aria-hidden="true">✨</div>
```


## Testing Guide

### Quick Setup

#### Required Tools
- **NVDA** (Windows) - [Download](https://www.nvaccess.org/)
- **VoiceOver** (macOS) - Press Cmd+F5
- **Chrome DevTools** - Press F12
- **Axe DevTools** - [Browser Extension](https://www.deque.com/axe/devtools/)

### Keyboard Navigation Testing

Use **Tab** key to navigate. Expected behavior:

```
+ Tab focuses interactive elements in order
+ Shift+Tab goes backward
+ Enter/Space activates buttons
+ Escape closes modals/menus
+ Focus visible on all elements
+ No keyboard traps
```

### Screen Reader Testing (NVDA)

1. Enable NVDA (Insert+Home = menu)
2. Use Insert+Down to read all content
3. Use Insert+Right Arrow to navigate by element
4. Verify:
   -  All buttons have labels
   -  Images have alt text
   -  Links are descriptive
   -  Form inputs are labeled
   -  Status changes announced


### Common Issues to Check

| Issue | How to Test | Fix |
|-------|------------|-----|
| Missing labels | Inspect with screen reader | Add `aria-label` or `<label>` |
| No focus indicator | Tab through page | Ensure `:focus-visible` styles |
| Broken alt text | Inspect images | Write descriptive alt text |
| Keyboard traps | Tab repeatedly in modal | Ensure Escape closes modal |

---

## Developer Checklist

### Before Submitting Code

- [ ] **ARIA Labels**
  - [ ] All buttons have labels (visible or aria-label)
  - [ ] All form inputs are labeled
  - [ ] Icons are either aria-hidden or aria-label'd
  - [ ] Groups use role="group" + aria-labelledby

- [ ] **Semantic HTML**
  - [ ] Used `<header>`, `<nav>`, `<main>`, `<footer>`, `<section>`
  - [ ] Used `<button>` for buttons, not `<div>`
  - [ ] Used `<a>` for links, not `<span>`
  - [ ] Headings in logical order (h1, h2, h3...)

- [ ] **Alt Text**
  - [ ] All `<img>` tags have alt text
  - [ ] Alt text is descriptive (not "image" or "photo")
  - [ ] Decorative images have alt="" or aria-hidden

- [ ] **Keyboard Navigation**
  - [ ] All interactive elements reachable via Tab
  - [ ] Tab order follows visual order
  - [ ] Modals close with Escape
  - [ ] No keyboard traps

- [ ] **Colors & Contrast**
  - [ ] Text on background has 4.5:1 contrast ratio
  - [ ] Large text (18pt+) has 3:1 ratio
  - [ ] Color not used alone to convey info

- [ ] **Testing**
  - [ ] Tested with keyboard only
  - [ ] Tested with NVDA or VoiceOver
  - [ ] Axe scan shows no violations
  - [ ] Lighthouse accessibility ≥ 95

### When Adding New Components

1. **Add semantic HTML**
   ```tsx
   <section>, <article>, <nav>, etc.
   ```

2. **Add ARIA labels**
   ```tsx
   aria-label, aria-labelledby, role, aria-pressed, etc.
   ```

3. **Add alt text**
   ```tsx
   alt="Descriptive text for images"
   ```

4. **Add keyboard support**
   ```tsx
   onKeyDown={(e) => {
     if (e.key === 'Escape') handleClose();
   }}
   ```

5. **Test with screen reader**
   ```bash
   NVDA + Tab + Arrow keys
   ```

---

## Common Patterns Used in Event-Radar

### Skip Link (Root Layout)
```tsx
<a href="#main-content" className="sr-only focus:not-sr-only">
  Skip to main content
</a>
<main id="main-content">
  {/* Content */}
</main>
```

### Live Region (Status Updates)
```tsx
<div role="status" aria-live="polite">
  Event saved successfully!
</div>
```

### Toggle Button (Save/Favorite)
```tsx
<button
  aria-pressed={isSaved}
  aria-label={isSaved ? "Unsave" : "Save"}
>
  <Heart aria-hidden="true" />
</button>
```

### Landmark Navigation
```tsx
<header role="banner">Navigation</header>
<nav aria-label="Main navigation">Links</nav>
<main id="main-content">Content</main>
<footer role="contentinfo">Footer</footer>
```

---

## Resources & References

### WCAG & Standards
- [WCAG 2.1 Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)

### Testing Tools
- [NVDA Screen Reader](https://www.nvaccess.org/)
- [Axe DevTools](https://www.deque.com/axe/devtools/)
- [WAVE Browser Extension](https://wave.webaim.org/extension/)
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
