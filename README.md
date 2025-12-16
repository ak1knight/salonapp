# Studio Salon Website

A modern, chic website for a single-stylist studio salon featuring a Gen-Z aesthetic with sophisticated design.

## 🎨 Design Features

- **Gen-Z Aesthetic**: Soft pastels (blush pink, sage green, lavender) with bold charcoal accents
- **Modern Typography**: Inter for body text, Outfit for headings
- **Responsive Design**: Mobile-first approach with smooth animations
- **Gradient Overlays**: Beautiful color transitions throughout
- **Sticky Navigation**: Always accessible menu with smooth hover states

## 🚀 Tech Stack

- **Framework**: SvelteKit
- **Styling**: Tailwind CSS v4
- **Fonts**: Google Fonts (Inter, Outfit)
- **Node.js**: v22.x required

## 📦 Getting Started

### Prerequisites

- Node.js 22.x or higher
- npm 10.x or higher

### Installation

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

The development server will run at `http://localhost:5173` (or the next available port).

## 📄 Pages Included

### ✅ Phase 1 - MVP (Complete)

1. **Homepage** (`/`)
   - Hero section with gradient background
   - Services overview cards
   - Recent transformations gallery preview
   - About section preview
   - Contact CTA

2. **About** (`/about`)
   - Stylist biography with professional details
   - Studio story and values
   - Studio photo gallery

3. **Services** (`/services`)
   - Haircuts with pricing
   - Color services with pricing
   - Styling services with pricing
   - Hair treatments with pricing
   - Booking policies

4. **Gallery** (`/gallery`)
   - Filterable portfolio grid
   - Service category filters
   - Instagram integration CTA

5. **Contact** (`/contact`)
   - Contact form (ready for EmailJS/Formspree integration)
   - Studio information and hours
   - Social media links
   - Map placeholder

6. **Booking** (`/book`)
   - Booking widget placeholder
   - What to expect section
   - Cancellation policy

## 🎯 Next Steps (Phase 2)

- [ ] Integrate booking system (Calendly, Cal.com, or Acuity)
- [ ] Connect contact form to EmailJS or Formspree
- [ ] Add real gallery images
- [ ] Integrate Google Maps
- [ ] Set up Instagram feed
- [ ] Deploy to Vercel or Netlify

## 🎨 Color Palette

- **Blush**: `#ffc5d9` (primary pink)
- **Sage**: `#a8c5a1` (secondary green)
- **Lavender**: `#d4c5f9` (accent purple)
- **Charcoal**: `#2d2d2d` (text and dark elements)

Each color has light and dark variations defined in the CSS custom properties.

## 📱 Responsive Breakpoints

- Mobile: < 640px
- Tablet: 640px - 1024px
- Desktop: > 1024px

## 🔧 Customization

### Update Studio Information

Edit the following files to customize for your salon:

1. **Navigation & Footer**: `/src/lib/components/Navigation.svelte` and `/src/lib/components/Footer.svelte`
2. **Homepage**: `/src/routes/+page.svelte`
3. **About Page**: `/src/routes/about/+page.svelte`
4. **Services & Pricing**: `/src/routes/services/+page.svelte`
5. **Contact Info**: `/src/routes/contact/+page.svelte`

### Update Colors

Modify the CSS custom properties in `/src/routes/layout.css` under the `@theme` section.

## 📝 License

This project is for Studio Salon. All rights reserved.

## 🤝 Support

For questions or support, contact the development team.
