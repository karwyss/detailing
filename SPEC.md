# Smart Detail - Premium Detailing Website Specification

## 1. Project Overview

**Project Name:** Smart Detail - Auto & Moto Detailing
**Type:** Premium Landing Page (Single Page Website)
**Core Functionality:** Showcase premium car/motorcycle detailing services, build trust, drive conversions
**Target Users:** Car and motorcycle owners in Wadowice area seeking premium detailing services

---

## 2. UI/UX Specification

### Layout Structure

**Page Sections (in order):**
1. Sticky Header
2. Hero Section
3. About / Why Smart Detail
4. Services
5. Featured Realization
6. Statistics Counters
7. Gallery
8. Why Choose Us
9. Testimonials
10. FAQ
11. Contact
12. Footer

**Responsive Breakpoints:**
- Desktop: 1200px+
- Tablet: 768px - 1199px
- Mobile: < 768px

### Visual Design

**Color Palette:**
- Primary Background: `#0a0a0a` (deep black)
- Secondary Background: `#141414` (dark charcoal)
- Card Background: `#1a1a1a` (elevated dark)
- Primary Text: `#ffffff` (white)
- Secondary Text: `#a0a0a0` (muted gray)
- Accent Primary: `#00d4aa` (premium teal/green)
- Accent Secondary: `#c0a060` (gold/metallic)
- Border/Divider: `#2a2a2a`

**Typography:**
- Headings: "Outfit" (Google Fonts) - weights 600, 700
- Body: "Outfit" - weights 300, 400, 500
- Hero Title: 72px desktop / 42px mobile
- Section Titles: 48px desktop / 32px mobile
- Body Text: 18px desktop / 16px mobile
- Small Text: 14px

**Spacing System:**
- Section Padding: 120px vertical desktop / 80px mobile
- Container Max Width: 1400px
- Card Padding: 40px
- Element Gap: 24px
- Small Gap: 12px

**Visual Effects:**
- Subtle gradient overlays on images
- Glass-morphism on header (backdrop-filter: blur)
- Box shadows with colored glow on hover
- Smooth transitions (0.4s ease)
- Parallax effect on hero background

### Components

**Sticky Header:**
- Height: 80px
- Background: rgba(10,10,10,0.9) with blur
- Logo (left), Navigation (center), CTA button (right)
- Active state: underline on current section

**Hero Section:**
- Full viewport height (100vh)
- Background: high-quality car image with dark gradient overlay
- Animated text reveal on load
- Two CTA buttons with hover glow effect

**Service Cards:**
- Dark card with subtle border
- Icon (SVG), Title, Description
- Hover: border glow, slight lift, icon color change

**Statistics Counter:**
- Large numbers with counting animation
- Label below each number
- Staggered reveal on scroll

**Gallery:**
- Grid layout (3 columns desktop / 2 tablet / 1 mobile)
- Hover: zoom effect, overlay with "Zobacz" text
- Lightbox on click

**Testimonial Cards:**
- Quote styling with large quotation mark
- Client photo, name, car model
- Star rating

**FAQ Accordion:**
- Question with plus/minus toggle
- Smooth expand/collapse animation

**Contact Form:**
- Dark inputs with accent border on focus
- Floating labels
- Submit button with loading state

**Buttons:**
- Primary: Accent color background, dark text
- Secondary: Transparent with accent border
- Hover: Glow effect, slight scale

---

## 3. Functionality Specification

### Core Features

1. **Smooth Scroll Navigation** - Click nav links to scroll to sections
2. **Sticky Header** - Header becomes solid on scroll
3. **Animated Counters** - Numbers count up when visible
4. **Scroll Animations** - Elements fade/slide in on scroll
5. **Gallery Lightbox** - Click image to open fullscreen view
6. **FAQ Accordion** - Click to expand/collapse questions
7. **Contact Form** - Client-side validation, submit handling
8. **Mobile Menu** - Hamburger toggle for mobile navigation

### User Interactions

- Header links: smooth scroll to section
- CTA buttons: scroll to contact section
- Service cards: hover effects
- Gallery images: click opens lightbox
- FAQ items: click toggles answer
- Form: validation on submit

### Animations

- Hero: Fade-in title (staggered), buttons slide up
- Sections: Fade-up on scroll intersection
- Counters: Count from 0 to target value
- Cards: Scale and glow on hover
- Gallery: Zoom overlay on hover

---

## 4. Acceptance Criteria

- [ ] Page loads without errors
- [ ] All sections are present and correctly ordered
- [ ] Responsive design works on all breakpoints
- [ ] Sticky header functions correctly
- [ ] Smooth scroll works for all navigation links
- [ ] Animations trigger on scroll
- [ ] Counter animation works
- [ ] Gallery lightbox opens images
- [ ] FAQ accordion expands/collapses
- [ ] Contact form validates input
- [ ] Mobile menu toggles correctly
- [ ] All hover effects work
- [ ] Color scheme matches specification
- [ ] Typography is consistent throughout