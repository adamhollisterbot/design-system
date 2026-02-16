# Modern Style Guide

A sleek, professional design system with sophisticated light and dark modes.

## Design Philosophy

- **Typography:** Inter (modern, readable, professional)
- **Accent:** Indigo (#6366F1) - modern, trustworthy, fresh
- **Light Mode:** Off-white backgrounds, subtle borders, rich black text
- **Dark Mode:** Rich dark grays, softer contrast, easy on eyes
- **Elevation:** Layered shadows for depth
- **Corners:** Rounded (8-12px) for friendly feel
- **Spacing:** Generous whitespace

## Usage

Import the CSS:
```html
<link rel="stylesheet" href="styles.css">
```

Apply theme class to `<body>`:
- Light mode: `<body class="theme-light">`
- Dark mode: `<body class="theme-dark">`

Use CSS variables:
```css
.button {
  background: var(--color-accent);
  color: var(--color-text-inverse);
  border-radius: var(--radius-md);
}
```

## File Structure

- `tokens.json` - Design tokens (JSON)
- `styles.css` - CSS variables
- `index.html` - Visual showcase

## Credits

Inspired by: Linear, Vercel, modern SaaS aesthetics
