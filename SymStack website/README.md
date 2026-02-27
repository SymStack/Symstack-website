
# SYMSTACK - Web Design Studio

A modern, professional website for SYMSTACK with an impressive intro animation and beautifully blended homepage.

## 📁 Project Structure

```
SymStack website/
├── index.html                 # Main homepage
├── assets/
│   ├── css/
│   │   └── styles.css        # All styling and animations
│   └── js/
│       └── script.js         # JavaScript for interactivity
└── pages/
    ├── templates.html        # Templates page (placeholder)
    ├── services.html         # Services page (placeholder)
    ├── about-us.html         # About Us page (placeholder)
    └── contact-us.html       # Contact Us page (placeholder)
```

## ✨ Features

### Intro Animation (Comp 1)
- **Duration:** ~3 seconds
- **Effect:** Animated logo with pulsing symbol and text reveal
- Animated bars creating a dynamic loading effect
- **Blending:** Smoothly fades into the homepage content
- **Timing:** Synchronized with all content animations

### Homepage
- **Hero Section** with animated text:
  - "Web Design Studio · Building Tomorrow"
  - "Beautiful websites."
  - "Real results."
  - Full company description with smooth animations
- **Animated Text:** Each element appears with staggered delays
- **Background Effects:** Floating gradient orbs with smooth animations
- **Call-to-Action:** "Start Your Project" button with hover effects

### Navigation
- **5-Page Menu:**
  - Home (index.html)
  - Templates (pages/templates.html)
  - Services (pages/services.html)
  - About Us (pages/about-us.html)
  - Contact Us (pages/contact-us.html)
- **Mobile Responsive:** Hamburger menu for smaller screens
- **Active Link Indicator:** Glowing underline on current page
- **Smooth Transitions:** All navigation links are functional

### Design Elements
- **Color Scheme:** Dark theme with cyan/blue accents (#00d4ff, #00f0ff)
- **Typography:** Modern, clean fonts with excellent readability
- **Responsive Design:** Works seamlessly on mobile, tablet, and desktop
- **Performance:** Optimized animations with smooth 60fps performance

## 🎯 Animation Timeline

```
0s - 2.8s   → Intro animation plays (Comp 1)
2.8s - 3s   → Intro fades out / Navigation fades in
3s          → Hero content begins to appear
3.2s        → Title slides up
3.4s        → Subtitle slides up
3.6s        → Description fades in
3.8s        → Call-to-action button appears
```

## 🚀 Getting Started

### Quick Start
1. Open `index.html` in your web browser
2. Watch the stunning intro animation play automatically
3. Navigate through the pages using the menu

### File Paths
- **CSS Styling:** `assets/css/styles.css`
- **JavaScript:** `assets/js/script.js`
- **Homepage:** `index.html`
- **Other Pages:** `pages/` folder

## 📱 Responsive Breakpoints

- **Desktop:** Full navigation menu with optimized spacing
- **Tablet (768px and below):** Hamburger menu enabled
- **Mobile (480px and below):** Optimized touch targets and text sizes

## 🎨 Customization

### Change Company Name
Edit `SYMSTACK` in:
- `index.html` (logo and footer)
- `pages/` (all page files)

### Modify Hero Text
Update the text content in the hero section of `index.html`:
```html
<h1 class="animated-title">
    <span class="text-line">Your Custom Title</span>
</h1>
```

### Adjust Animation Colors
Primary color variables in `styles.css`:
- Main Cyan: `#00d4ff`
- Light Cyan: `#00f0ff`
- Background: `#0f0f1e`

### Change Animation Timing
Adjust animation delays in CSS `animation-delay` properties in `styles.css`.

## 🔧 Features to Implement Later

- [ ] Contact form functionality
- [ ] Template showcase gallery
- [ ] Services detailed pages
- [ ] Team member profiles
- [ ] Blog section
- [ ] Email notifications
- [ ] Backend integration

## 📜 Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 💡 Developer Notes

### Mobile Menu
The hamburger menu is controlled by JavaScript in `script.js`. It:
- Toggles on hamburger click
- Closes when a link is clicked
- Closes when clicking outside the menu
- Supports keyboard (Esc key to close)

### Animation Performance
All animations use CSS `animation` property for optimal performance:
- GPU-accelerated transforms
- Smooth 60fps performance
- Minimal JavaScript involvement

### Accessibility
- Semantic HTML structure
- Color contrast meets WCAG standards
- Keyboard navigation support
- Focus states for interactive elements

## 📺 Live Preview

To view the website:
1. Simply double-click `index.html` to open in default browser
2. Or use VS Code Live Server extension for real-time updates

---

**Built with ❤️ for SYMSTACK**
