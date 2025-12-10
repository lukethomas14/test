# CLAUDE.md - AI Assistant Guide

This document provides guidance for AI assistants working with this codebase.

## Project Overview

This is a **static landing page** built with vanilla HTML, CSS, and JavaScript. No build tools, frameworks, or package managers are required.

## Tech Stack

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with Flexbox, Grid, and CSS animations
- **Vanilla JavaScript** - No dependencies or frameworks

## File Structure

```
/
├── index.html    # Main HTML document with all page sections
├── styles.css    # All styling, animations, and responsive design
├── script.js     # Interactive functionality (smooth scroll, forms, animations)
├── README.md     # User-facing documentation
└── CLAUDE.md     # This file - AI assistant guidance
```

## Architecture

### HTML Structure (`index.html`)

The page is organized into distinct sections:
1. **Navbar** - Fixed navigation with logo and anchor links
2. **Hero** (`#home`) - Gradient background with CTA buttons
3. **Features** (`#features`) - 3-column responsive grid of feature cards
4. **About** (`#about`) - Centered text content
5. **Contact** (`#contact`) - Form with name, email, and message fields
6. **Footer** - Simple copyright notice

### CSS Architecture (`styles.css`)

- **Lines 1-17**: CSS reset and base styles
- **Lines 19-57**: Navbar styling (fixed position, flexbox layout)
- **Lines 59-116**: Hero section and button styles
- **Lines 118-164**: Features section with CSS Grid
- **Lines 166-188**: About section
- **Lines 190-239**: Contact form styling
- **Lines 241-247**: Footer
- **Lines 249-259**: `@keyframes fadeInUp` animation
- **Lines 261-289**: Responsive breakpoints (`@media max-width: 768px`)

### JavaScript Functionality (`script.js`)

1. **Smooth Scrolling** (lines 1-13): Handles anchor link navigation
2. **Form Handling** (lines 15-34): Contact form validation and submission
3. **Navbar Shadow** (lines 36-50): Dynamic shadow on scroll
4. **Intersection Observer** (lines 52-73): Fade-in animations for feature cards

## Design System

### Colors

| Purpose | Value | Usage |
|---------|-------|-------|
| Primary | `#4f46e5` | Logo, links, buttons, focus states |
| Primary Dark | `#4338ca` | Button hover states |
| Gradient Start | `#667eea` | Hero background |
| Gradient End | `#764ba2` | Hero background |
| Text Dark | `#333` / `#1f2937` | Headings, body text |
| Text Muted | `#6b7280` | Secondary text |
| Background Light | `#f9fafb` | Section backgrounds |
| Border | `#d1d5db` | Form inputs |

### Typography

- **Font Stack**: `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif`
- **Line Height**: `1.6`
- **Heading Sizes**: `h1: 3rem`, `h2: 2.5rem`, `h3: 1.5rem`

### Spacing

- **Container Max Width**: `1200px`
- **Container Padding**: `0 20px`
- **Section Padding**: `80px 0`
- **Button Padding**: `12px 30px`

## Development Workflow

### Running Locally

No build step required. Simply open `index.html` in a browser:

```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve .

# Or just open directly in browser
open index.html
```

### Making Changes

1. **Content changes**: Edit `index.html` directly
2. **Style changes**: Edit `styles.css`
3. **Behavior changes**: Edit `script.js`

### Testing

- Test responsive design at 768px breakpoint
- Verify smooth scrolling works for all nav links
- Test contact form validation (all fields required)
- Check feature card animations on scroll

## Conventions

### HTML

- Use semantic HTML5 elements
- All sections have unique IDs for navigation
- Forms use `required` attribute for validation
- Keep accessibility in mind (proper heading hierarchy)

### CSS

- Use `.container` class for consistent max-width and centering
- Follow mobile-first approach for new responsive styles
- Use CSS custom properties for new color definitions if needed
- Prefer `rem` units for typography, `px` for borders/shadows
- Group related styles with comments

### JavaScript

- Use vanilla JS - no external dependencies
- Use `const` for values that don't change, `let` otherwise
- Use modern APIs (Intersection Observer, smooth scroll behavior)
- Event listeners should check for element existence before binding

## Common Tasks

### Adding a New Section

1. Add HTML section in `index.html` with unique ID
2. Add navigation link in `.nav-links` list
3. Add corresponding styles in `styles.css`
4. Add responsive styles in the `@media` block if needed

### Modifying the Color Scheme

1. Update gradient in `.hero` background
2. Update primary color `#4f46e5` across:
   - `.logo` color
   - `.nav-links a:hover` color
   - `.btn-primary` color
   - `.btn-secondary:hover` color
   - `.form-group input:focus` border-color
   - `.contact-form .btn` background

### Adding New Feature Cards

Add new `.feature-card` div inside `.feature-grid`:

```html
<div class="feature-card">
    <div class="feature-icon">EMOJI</div>
    <h3>Title</h3>
    <p>Description</p>
</div>
```

The grid automatically adjusts (`auto-fit, minmax(300px, 1fr)`).

## Browser Support

- Modern browsers (Chrome, Firefox, Safari, Edge)
- Requires JavaScript enabled for:
  - Smooth scrolling
  - Form handling
  - Scroll-triggered animations

## Notes for AI Assistants

- This is a simple static site - avoid suggesting complex build tools unless explicitly requested
- Keep changes minimal and focused
- Preserve existing code style and conventions
- Test suggestions mentally for responsive behavior
- The contact form is frontend-only (no backend) - alerts are used for demo purposes
