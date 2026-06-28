# WINCAN Windows & Doors — Premium Website Content Brief

## Company Info
- **Name:** WINCAN Windows & Doors
- **Tagline:** Best Choice for Value & Quality
- **Phone:** (905) 889-9883
- **Email:** info@wincanwindows.com
- **Address:** 30 West Pearce St #2, Richmond Hill, ON
- **Service Area:** Greater Toronto Area, Ontario, Canada
- **Experience:** 20+ years, 150,000+ vinyl windows installed
- **Affiliated with:** Crystal Windows

## Design Direction
Apple.com-inspired premium design:
- Dark theme (charcoal #1d1d1f backgrounds) with white text
- Large cinematic hero sections with parallax scrolling
- Fluid CSS animations (fade-in on scroll, staggered reveals)
- Glass morphism cards with backdrop-blur
- Smooth scroll snapping between sections
- Large typography (SF Pro Display style — use Inter or system-ui)
- Minimal, spacious layouts with generous whitespace
- Product cards that float with subtle shadows
- Intersection Observer for scroll-triggered animations
- Sticky navigation that transitions from transparent to solid on scroll

## Navigation
- WINCAN logo (left)
- Windows | Patio Doors | Our Process | Contact
- CTA: "Get a Free Quote" button (accent color)

## Sections to Build

### 1. Hero Section
- Full-viewport cinematic hero
- Background: `assets/images/hero-window.jpg` with overlay gradient
- Large headline: "Windows Crafted for Canadian Climates"
- Subhead: "Premium vinyl windows and doors. Factory direct pricing. 25-year warranty."
- Two CTAs: "Explore Windows" (primary) | "Get a Free Quote" (outline)
- Subtle parallax effect on the background image
- Text fade-in animation on load

### 2. Stats Bar (horizontal strip)
- 150,000+ Windows Installed
- 20+ Years Experience
- 25-Year Warranty
- 30+ Years Industry Experience
- Animated counter that counts up on scroll into view

### 3. Product Showcase — Windows
- Section title: "Engineered for Performance"
- Sub: "The Rhema 4500 Series® — our most advanced vinyl window"
- 4 product cards in a grid, each with image, title, short desc:
  1. **Casement Windows** — image: `assets/images/casement-product.jpg` — Hinged at the side, opens outward with a crank. Maximum ventilation and an airtight seal.
  2. **Hung Windows** — image: `assets/images/hung-window.jpg` — Classic double-hung design with tilt-in sashes for easy cleaning. Traditional elegance meets modern engineering.
  3. **Awning Windows** — image: `assets/images/awning-window.jpg` — Hinged at the top, opens outward from the bottom. Lets in fresh air even during rain.
  4. **Slider Windows** — image: `assets/images/patio-door.jpg` — Smooth horizontal gliding operation. Perfect for wider openings and modern aesthetics.
- Cards: glass-morphism effect, hover scale + shadow lift
- Each card has a "Learn More →" link

### 4. Technology Deep Dive
- Split layout: left image `assets/images/cross-section.jpg` (the window cross-section), right text
- Title: "Built to Last. Built to Save."
- 3 feature blocks with icons (use SVG inline icons):
  1. **Multi-Chamber Frame** — nano uPVC material with multi-chamber construction traps air for superior insulation
  2. **Fusion-Welded Corners** — welded at the molecular level for extreme durability against Canadian winters
  3. **Triple Weather Stripping** — three layers of protection minimize drafts and maximize energy efficiency
- Animate text blocks sliding in from right as you scroll

### 5. Energy Efficiency Section
- Background: subtle blue-gray gradient (no image)
- Title: "Energy Savings, 24/7"
- 3 vertical feature cards:
  1. **Cardinal LoĒ² 272 Glass** — Minimizes infrared and UV light. Rejects solar heat in summer, reflects warmth back inside in winter.
  2. **Argon Gas Insulation** — Argon gas between double-pane glass acts as a natural insulator, reducing energy transfer.
  3. **ENERGY STAR® Certified** — All products meet or exceed Canadian ENERGY STAR standards for energy efficiency.
- Cards: dark glass-morphism on dark bg, subtle glow borders on hover

### 6. Lifestyle Section
- Full-width parallax image: `assets/images/bay-window-interior.jpg`
- Overlay text: "Transform Your Living Space"
- Sub: "Premium windows don't just perform better — they make every room feel extraordinary."

### 7. Patio Doors Section
- Title: "Patio Doors That Open Possibilities"
- Sub: "From standard 5' to oversize 9' — or custom sized for your space."
- Feature grid with `assets/images/patio-door.jpg`
- Features: Fusion-welded construction, Triple-point locking, Cardinal LoĒ-180 glass, Optional built-in blinds, 10°C inside when -30° outside
- Sizes available: 5', 6', 8', 9', Custom

### 8. Process Section
- Title: "The WINCAN Experience"
- Horizontal timeline/steps (numbered 1-4):
  1. **Consult** — Our in-house product experts help you choose the perfect windows for your home.
  2. **Manufacture** — Every window is custom made-to-order at our factory for the highest quality.
  3. **Install** — Dedicated in-house installation teams with 30+ years of experience.
  4. **Service** — In-house service team for prompt after-installation support. Always.
- Animated path connecting steps, each step reveals on scroll

### 9. Testimonials
- Title: "Trusted by Homeowners Across the GTA"
- 3 testimonial cards with quotes:
  1. "Justin's quote is reasonable and service is great. They did my window last year. One of the best contractor I work with! Win-Can deserve 5 stars." — Tina, Markham
  2. "Contract Signed on May 16. Perfect job finished on May 24. Quick and efficient. All are cleaned and sealed very well. Highly recommended!" — Alex
  3. "Installers were on time, professional and they finished everything in less than a day. If you are looking for good quality windows and doors this is the place to go." — Fernando Delgado
- Cards: dark glass with subtle star rating visual, auto-rotate carousel or static grid

### 10. CTA / Contact Section
- Full-width section with `assets/images/aerial-home.jpg` as background with dark overlay
- Headline: "Ready to Transform Your Home?"
- Sub: "Schedule your free in-home, no-obligation quote today."
- Contact form: Name, Email, Phone, Message, Submit button
- Contact info: Phone, Email, Address
- Form submits to nowhere (just a demo)

### 11. Footer
- WINCAN logo and copyright
- Quick links: Windows, Patio Doors, Our Process, Contact
- Social placeholder icons
- "Serving the Greater Toronto Area for over 20 years"

## Technical Requirements
- Single `index.html` file with embedded CSS and JS (no build tools)
- All images referenced from `assets/images/` (relative paths)
- CSS: Custom properties, grid/flexbox, smooth scroll, scroll-snap sections
- JS: Intersection Observer for scroll animations, counter animation, smooth nav, parallax
- Responsive: mobile-first, works on all screen sizes
- Use system-ui font stack or Google Fonts Inter
- No external JS frameworks — vanilla only
- All content from this brief — don't use Lorem ipsum