# Jiratchot Imman Portfolio

## Overview

This is a personal portfolio website for Jiratchot Imman, a Tech Consultant and Strategist. The site is a static, single-page application designed to showcase professional experience, achievements, skills, and contact information. It serves as a digital resume and professional landing page.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Static HTML/CSS/JavaScript Site**
- **Problem**: Need a simple, performant portfolio website without complex backend requirements
- **Solution**: Pure static site with vanilla HTML, CSS, and JavaScript
- **Rationale**: Portfolio sites don't require dynamic data; static files are fast, easy to host, and have no server dependencies
- **Pros**: Zero build step, instant loading, easy deployment, no framework overhead
- **Cons**: Manual updates required, no templating system

**Single Page Design**
- All content lives in `index.html` with section-based navigation
- Smooth scrolling between sections (About, Experience, Achievements, Skills, Contact)
- Mobile-responsive with hamburger menu for smaller screens

### Styling Approach

**CSS Custom Properties (Variables)**
- Centralized design tokens for colors, fonts, and transitions
- Makes theming and maintenance straightforward
- Color scheme: Dark navy primary with bright cyan accent

**External Dependencies for Styling**
- Google Fonts (Inter) for typography
- Font Awesome for icons

### JavaScript Functionality

**Vanilla JavaScript Only**
- Mobile navigation toggle
- Smooth scroll polyfill for Safari compatibility
- Intersection Observer API for scroll-based fade-in animations
- No framework dependencies

## External Dependencies

### CDN Resources
| Resource | Purpose | URL |
|----------|---------|-----|
| Google Fonts | Inter font family | fonts.googleapis.com |
| Font Awesome | Icon library | cdnjs.cloudflare.com |

### External Links
- LinkedIn profile integration via button link

### Assets
- `profile.jpg` - Profile image (referenced but not included in repository)

### No Backend Dependencies
- No database required
- No server-side processing
- No API integrations
- Suitable for static hosting (GitHub Pages, Netlify, Vercel, or Replit static deployments)