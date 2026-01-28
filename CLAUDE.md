# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-page restaurant website template for a restaurant in Warsaw, Poland. The site is a self-contained HTML file with embedded CSS and JavaScript - no build process or external dependencies required. All content uses placeholder/dummy data.

**Specialty:** Traditional Polish cuisine with modern twist

## Technology Stack

- **Pure HTML5** - Single file architecture (index.html)
- **Vanilla JavaScript** - No frameworks or libraries
- **CSS3** - Embedded styles with CSS custom properties (variables)
- **Google Fonts:** Montserrat (headings), Lora (body text)
- **No build tools** - Static site, directly editable

## Design Philosophy

**High-End Hunting Lodge Aesthetic** - The design bridges 1979 tradition with modern minimalism. It should feel like an expensive, quiet hunting lodge with:
- Warm, natural color palette (forest greens, oak browns, warm linens)
- Clean geometric lines matching the deer logo
- Subtle textures and patterns (wood grain, stone, geometric accents)
- Generous white space and refined typography

## Development Commands

Since this is a static HTML site with no build process:

- **Open locally:** Simply open `index.html` in any web browser
- **Local server (optional):** Use any static server like:
  - `python -m http.server 8000` (Python 3)
  - `python -m SimpleHTTPServer 8000` (Python 2)
  - VS Code Live Server extension

## Architecture & Code Structure

### Single-File Design
All code (HTML, CSS, JS) is in `index.html`. The file follows this structure:

1. **`<head>` (lines 3-1208):** Meta tags, Google Fonts, and embedded CSS
2. **`<body>` (lines 1209-1655):** All page content and embedded JavaScript
3. **Logo:** Uses inline SVG (geometric deer design) - no external image files needed

### CSS Architecture

**Color System (lines 11-18):** CSS custom properties define the hunting lodge palette:
- Primary: `--forest-green: #2D3930` - Deep forest green for headers, footers, primary elements
- Background: `--warm-linen: #F5F2ED` - Warm off-white main background (not harsh white)
- Accent: `--oak-leather: #BC8A5F` - Muted oak/leather for hover states, borders, icons
- Text: `--charcoal: #1A1A1A` - Soft charcoal instead of pure black for body text
- Supporting: `--moss-green`, `--light-oak`, `--stone-grey` - Variations for depth

**Key Design Patterns:**
- **Geometric Accents:** Subtle triangle patterns in corners of sections (CSS ::before pseudo-elements)
- **Texture Overlays:** SVG patterns for wood grain and geometric grids in backgrounds
- **Ghost Buttons:** Transparent buttons with borders that fill on hover
- **Subtle Shadows:** Soft, realistic shadows instead of harsh outlines

**Typography:**
- Headings: `Montserrat` (sans-serif, light weight, uppercase, heavily spaced)
- Body: `Lora` (serif) - Classic, readable, suggests storytelling
- All text uses generous letter-spacing to match the logo's airy feel

### JavaScript Features (lines 1572-1653)

The site implements several interactive features:

1. **Sticky Navigation with Scroll Effect (lines 1573-1577):** Adds `.scrolled` class to navbar after 50px scroll
2. **Mobile Navigation (lines 1579-1601):** Slide-in menu with overlay
3. **Multi-language Support (lines 1603-1616):** Switches between Polish (PL), English (EN), and Ukrainian (UA) using `data-lang` attributes
4. **Menu Tabs (lines 1618-1631):** Switches between three menu categories
5. **Intersection Observer Animations (lines 1633-1640):** Reveals elements on scroll
6. **Smooth Scroll (lines 1642-1652):** For anchor navigation

### Multi-language Implementation

Language switching works via `data-lang` attributes:
- Default language: Polish (`pl`)
- All text content has three versions wrapped in `<span data-lang="pl/en/ua">`
- CSS controls visibility (lines 1194-1206)
- JavaScript toggles which language is displayed

### Responsive Design

Breakpoints:
- **1024px:** Switches to single column layouts for about, events, contact
- **768px:** Activates mobile navigation, adjusts hero frame padding, single-column gallery

### Page Sections

1. **Hero (lines 1261-1288):** Framed logo with tagline and CTA button
2. **About (lines 1290-1346):** Two-column layout with framed logo image and restaurant history
3. **Menu (lines 1348-1454):** Three tabbed categories (Hunter's Specials, Traditional, Eastern)
4. **Events (lines 1456-1488):** Three event types (weddings, baptisms, communions)
5. **Gallery (lines 1490-1521):** Grid layout with SVG placeholders (ready for real images)
6. **Contact (lines 1523-1558):** Info panel + embedded Google Maps
7. **Footer (lines 1560-1570):** Simple centered footer with links

## Making Changes

### To Edit Menu Items:
Menu items are structured in three categories within lines 1361-1452. Each item follows this pattern:
```html
<div class="menu-item">
    <div class="menu-item-header">
        <span class="menu-item-name"><span data-lang="pl">Polish</span><span data-lang="en">English</span><span data-lang="ua">Ukrainian</span></span>
        <span class="menu-item-price">XX zł</span>
    </div>
    <p class="menu-item-desc"><span data-lang="pl">Polish</span><span data-lang="en">English</span><span data-lang="ua">Ukrainian</span></p>
</div>
```

### To Add Real Images:
Replace SVG placeholders in the gallery section (lines 1499-1518), about section (line 1295), and hero section (line 1263). Currently all sections use SVG graphics as placeholders.

### To Change Colors:
Modify CSS custom properties in `:root` (lines 11-25). The entire color scheme cascades from these variables.

### To Update Contact Info:
- Address: line 1532
- Phone: lines 1226, 1251, 1271, 1537
- Email: line 1541
- Hours: lines 1544-1548
- Google Maps embed: line 1555 (update coordinates in iframe src)
- Social links: lines 1550-1551

## Contact Information (Placeholder Data)

- **Phone:** +48 123 456 789
- **Email:** kontakt@restauracja.pl
- **Address:** ul. Przykładowa 123, 00-000 Warszawa
- **Facebook:** https://www.facebook.com/
- **Instagram:** https://www.instagram.com/

## Hours
- Monday-Friday: 11:00-19:00
- Saturday: 11:00-18:00
- Sunday: Closed
