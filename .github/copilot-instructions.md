# Studio Salon Website - Project Requirements

## Project Overview
A modern, chic website for a single-stylist studio salon featuring booking capabilities, schedule management, and future ecommerce integration. The design should appeal to Gen-Z aesthetics with a sophisticated, trendy vibe.

## Tech Stack

### Frontend
- **Framework**: Svelte + SvelteKit (for routing & SSR)
- **Styling**: Tailwind CSS
- **Hosting**: Vercel or Netlify (free tier)

### Backend
- **Runtime**: Node.js or Python
- **Database**: Supabase (PostgreSQL, free tier) or Firebase
- **Authentication**: Firebase Auth or Auth0 (free tier)

### Third-Party Services
- **Booking System**: Calendly (free tier), Cal.com (open source), or Acuity Scheduling
- **Email**: EmailJS or Formspree (free tier)
- **Analytics**: Google Analytics or Plausible
- **Payments** (Phase 2): Stripe

## Design Direction

### Visual Style: Chic & Gen-Z
- **Aesthetic**: Clean, minimal, trendy, Instagram-worthy
- **Color Palette**: 
  - Soft pastels with bold accent colors
  - Consider: blush pink, sage green, or lavender with black/charcoal accents
  - High contrast for readability
  - Gradient overlays and glass-morphism effects
- **Typography**:
  - Modern sans-serif fonts (e.g., Inter, Outfit, Satoshi, DM Sans)
  - Mix of weights for hierarchy
  - Large, bold headlines
- **Layout**:
  - Asymmetric grid layouts
  - Generous white space
  - Full-bleed images
  - Sticky/floating navigation
  - Micro-interactions and smooth animations
- **Elements**:
  - Rounded corners on buttons and cards
  - Subtle shadows and depth
  - Animated gradient backgrounds
  - Playful hover states
  - Mobile-first responsive design

### UI Components Style
- **Buttons**: Pill-shaped or rounded, gradient fills, hover animations
- **Cards**: Soft shadows, subtle borders, hover lift effects
- **Forms**: Clean inputs with floating labels, smooth focus states
- **Navigation**: Minimal, sticky header with smooth scroll
- **Images**: High-quality photos, overlays with text, before/after sliders

### Inspiration Keywords
- Y2K revival meets minimalism
- Soft girl aesthetic
- Clean luxury
- Brutalist touches
- Dopamine design
- Trendy coffee shop vibes

## Phase 1: MVP Foundation (Weeks 1-3)

### Core Pages

#### 1. Homepage
- **Hero Section**:
  - Large hero image or video background
  - Catchy headline and subheading
  - Prominent "Book Now" CTA button
  - Studio name and tagline
- **Services Overview**:
  - Grid or carousel of service categories
  - Brief descriptions with icons
  - Links to detailed services page
- **Social Proof**:
  - Photo gallery/Instagram feed integration
  - Client testimonials (if available)
- **About Preview**:
  - Quick intro to the stylist
  - Link to full about page
- **Contact CTA**:
  - Location map
  - Contact button
  - Social media links

#### 2. About Page
- **Stylist Bio**:
  - Professional photo
  - Background and experience
  - Specialties and philosophy
  - Certifications/training
- **Studio Story**:
  - How the studio started
  - What makes it unique
  - Studio photos/ambiance shots
- **Values/Approach**:
  - Client-focused messaging
  - Sustainability/products used

#### 3. Services Page
- **Service Categories**:
  - Haircuts (women's, men's, children's if applicable)
  - Color services (highlights, balayage, full color, etc.)
  - Styling (blowouts, special occasion, etc.)
  - Treatments (deep conditioning, keratin, etc.)
- **For Each Service**:
  - Service name
  - Detailed description
  - Duration
  - Price or price range
  - High-quality example photos
- **Call-to-Action**:
  - "Book This Service" buttons
  - Link to booking page

#### 4. Gallery/Portfolio Page
- **Before & After Photos**:
  - Masonry or grid layout
  - Filterable by service type
  - Lightbox view for full-size images
- **Instagram Integration** (optional):
  - Embed recent posts
  - Link to Instagram profile

#### 5. Contact Page
- **Contact Form**:
  - Name (required)
  - Email (required)
  - Phone (optional)
  - Message (required)
  - Service interested in (dropdown)
  - Submit button
  - Success/error messaging
- **Integration**: EmailJS or Formspree
- **Studio Information**:
  - Address
  - Phone number
  - Email
  - Business hours
  - Embedded Google Map
- **Social Links**:
  - Instagram
  - Facebook
  - TikTok (if applicable)

### Global Components

#### Navigation
- **Desktop**:
  - Logo/studio name (left)
  - Menu items: Home, About, Services, Gallery, Contact
  - "Book Now" button (right, highlighted)
  - Sticky on scroll
- **Mobile**:
  - Hamburger menu
  - Full-screen overlay menu
  - Smooth animations

#### Footer
- **Quick Links**: All main pages
- **Contact Info**: Phone, email, address
- **Social Media Icons**
- **Business Hours**
- **Copyright & Legal Links** (privacy policy, terms)

### Technical Requirements
- **Responsive Design**: Mobile-first, tablet, desktop breakpoints
- **Performance**:
  - Lazy loading images
  - Optimized image formats (WebP)
  - Code splitting
  - Fast load times (<3 seconds)
- **SEO**:
  - Meta tags (title, description)
  - Open Graph tags
  - Structured data (LocalBusiness schema)
  - Semantic HTML
  - Sitemap.xml
  - Robots.txt
- **Accessibility**:
  - ARIA labels
  - Alt text for images
  - Keyboard navigation
  - Color contrast compliance (WCAG AA)

### Deployment
- Deploy to Vercel or Netlify
- Set up continuous deployment from Git
- Configure custom domain (if ready)
- Set up SSL certificate (auto with hosting provider)

---

## Phase 2: Booking System Integration (Weeks 4-6)

### Requirements

#### Booking Solution Selection
Choose one of:
1. **Calendly** (Free Tier):
   - Pros: Easy setup, reliable, mobile app
   - Cons: Branding on free tier, limited customization
2. **Cal.com** (Open Source):
   - Pros: Self-hosted option, highly customizable, no branding
   - Cons: Requires more setup
3. **Acuity Scheduling**:
   - Pros: Feature-rich, Square integration
   - Cons: Paid (but affordable)

#### Integration Tasks
- **Account Setup**:
  - Create booking account
  - Configure all services with:
    - Service name
    - Duration
    - Description
    - Price (display only for now)
  - Set availability schedule
  - Configure buffer times between appointments
  - Set booking lead time (e.g., 24 hours notice)
  
- **Website Integration**:
  - Embed booking widget on dedicated /book page
  - Add booking modal or inline embed
  - Style widget to match site design (custom CSS if possible)
  - Add "Book Now" CTAs throughout site:
    - Header navigation
    - Hero section
    - Service page (per service)
    - Footer
  
- **Notifications**:
  - Configure confirmation emails (booking service handles this)
  - Set up reminder emails (24-hour, 1-hour if available)
  - Admin notifications to stylist
  
- **Booking Page**:
  - Clean, distraction-free layout
  - Instructions/what to expect
  - Cancellation policy
  - Embedded booking calendar

---

## Phase 3: Stylist Dashboard (Weeks 7-8)

### Authentication
- **Implementation**: Firebase Auth or Auth0
- **Features**:
  - Email/password login
  - Password reset
  - Session management
  - Protected routes

### Dashboard Features

#### Schedule View
- **Calendar Display**:
  - Full calendar component (FullCalendar.js or similar)
  - Day, week, month views
  - Color-coded by service type
  - Today's date highlighted
  
- **Appointment Details**:
  - Click appointment to see:
    - Client name
    - Service booked
    - Time and duration
    - Contact info (phone/email)
    - Any notes/requests
  
- **Data Source**:
  - Pull from booking service API
  - Or sync to Supabase database
  - Real-time updates preferred

#### Manual Booking (Admin)
- **Form Fields**:
  - Client name
  - Client email/phone
  - Service selection
  - Date and time picker
  - Duration
  - Notes
  - Submit button
- **Validation**:
  - Check for scheduling conflicts
  - Prevent double-booking
- **Action**: Create appointment in booking system or database

#### Navigation
- **Dashboard Menu**:
  - Today's Schedule
  - Calendar View
  - Add Appointment
  - Settings (future)
  - Logout
  
#### Mobile Responsive
- Dashboard should work well on tablet/mobile
- Stylist should be able to check schedule on phone

### Technical Implementation
- **Protected Routes**: `/dashboard/*`
- **API Endpoints** (SvelteKit):
  - `GET /api/appointments` - fetch all appointments
  - `POST /api/appointments` - create new appointment
  - `GET /api/appointments/:id` - get single appointment
  - `PUT /api/appointments/:id` - update appointment (future)
  - `DELETE /api/appointments/:id` - cancel appointment (future)
- **Database Schema** (if using Supabase):
  ```sql
  appointments (
    id UUID PRIMARY KEY,
    client_name TEXT,
    client_email TEXT,
    client_phone TEXT,
    service TEXT,
    start_time TIMESTAMP,
    end_time TIMESTAMP,
    duration INTEGER,
    notes TEXT,
    status TEXT, -- confirmed, completed, cancelled
    created_at TIMESTAMP,
    updated_at TIMESTAMP
  )
  ```

---

## Phase 4: Polish & Launch (Week 9)

### Final Tasks
- [ ] **Analytics Setup**:
  - Google Analytics or Plausible
  - Track page views, booking clicks, conversions
  
- [ ] **Performance Optimization**:
  - Run Lighthouse audit
  - Optimize images (compress, WebP format)
  - Minimize JavaScript bundle
  - Enable caching
  - Test on slow connections
  
- [ ] **Custom Domain**:
  - Purchase domain (e.g., studiosalon.com)
  - Configure DNS settings
  - Point to Vercel/Netlify
  - SSL certificate (auto)
  
- [ ] **SEO Setup**:
  - Submit sitemap to Google Search Console
  - Set up Google My Business
  - Optimize meta descriptions
  - Add alt text to all images
  - Schema.org markup for local business
  
- [ ] **Testing**:
  - Cross-browser testing (Chrome, Safari, Firefox)
  - Mobile device testing (iOS, Android)
  - Booking flow end-to-end test
  - Dashboard functionality test
  - Form submissions test
  - Load testing
  
- [ ] **Content**:
  - Proofread all copy
  - Ensure all images are high-quality
  - Add favicon
  - Add branded imagery
  
- [ ] **Legal**:
  - Privacy policy page
  - Terms of service page
  - Cookie consent (if applicable)
  
- [ ] **Launch Checklist**:
  - Final stakeholder review with stylist
  - Backup any data
  - Set up error monitoring (Sentry, etc.)
  - Announce on social media
  - Update Google My Business with website
  - 🚀 Go live!

---

## Phase 5: Future Enhancements (Post-Launch)

### Payment Integration
- **Stripe Setup**:
  - Create Stripe account
  - Get API keys (test & live)
  - Implement Stripe Checkout or Payment Intents
  
- **Payment Features**:
  - Accept deposits at booking time
  - Full payment processing
  - Saved payment methods
  - Invoice generation
  - Refund handling
  
- **Integration Points**:
  - During booking flow (optional deposit)
  - Post-service payment link
  - Dashboard: payment status tracking

### E-commerce
- **Product Catalog**:
  - Hair care products
  - Styling tools
  - Gift cards
  - Product photos and descriptions
  - Inventory management
  
- **Shopping Cart**:
  - Add to cart
  - Cart page
  - Quantity adjustments
  - Checkout flow with Stripe
  
- **Options**:
  - Use Snipcart (simple integration)
  - Build custom with SvelteKit + Stripe
  - Use Shopify Buy Button

### Additional Features
- **Customer Accounts**:
  - Sign up/login
  - Booking history
  - Saved preferences
  - Loyalty points/rewards
  
- **Reviews/Testimonials**:
  - Collection system
  - Display on homepage
  - Google review integration
  
- **Blog**:
  - Hair care tips
  - Style inspiration
  - Product recommendations
  - SEO content
  
- **Email Marketing**:
  - Newsletter signup
  - Mailchimp/ConvertKit integration
  - Promotional campaigns
  
- **Advanced Booking**:
  - Package deals
  - Gift certificate purchase
  - Waitlist for fully-booked times
  - Recurring appointments

---

## Development Best Practices

### Code Quality
- Use TypeScript for type safety
- ESLint + Prettier for code formatting
- Component-based architecture
- Reusable UI components
- Comments for complex logic

### Version Control
- Git repository (GitHub/GitLab)
- Meaningful commit messages
- Feature branches
- Pull request workflow

### Environment Variables
- `.env` file for secrets (never commit)
- Separate test/production configs
- API keys, database URLs secured

### Testing
- Unit tests for utility functions
- Integration tests for API endpoints
- E2E tests for critical flows (Playwright)

### Documentation
- README with setup instructions
- Component documentation
- API endpoint documentation
- Deployment guide

---

## Project Timeline Summary

- **Weeks 1-3**: Core marketing website (Homepage, About, Services, Gallery, Contact)
- **Weeks 4-6**: Booking system integration
- **Weeks 7-8**: Stylist dashboard with schedule view
- **Week 9**: Polish, testing, and launch
- **Post-Launch**: Payments, ecommerce, additional features

---

## Key Deliverables

1. ✅ Fully responsive, Gen-Z styled website
2. ✅ Integrated booking system
3. ✅ Stylist dashboard with schedule management
4. ✅ SEO optimized and performant
5. ✅ Deployed and live on custom domain
6. 🔮 Payment processing (Phase 2)
7. 🔮 E-commerce capabilities (Phase 2)

---

## Important Notes

- **Prioritize mobile experience** - Most Gen-Z users will browse on phones
- **Fast load times** - Essential for user experience and SEO
- **High-quality visuals** - Professional photography is key for a salon
- **Easy booking process** - Minimize friction in booking flow
- **Social integration** - Instagram is crucial for salon marketing
- **Brand consistency** - Maintain cohesive look across all pages

---

## Resources & References

### Design Inspiration
- Dribbble: Search "salon website", "beauty website"
- Awwwards: Modern, award-winning web design
- Behance: UI/UX case studies
- Pinterest: Gen-Z aesthetic boards

### Component Libraries (Svelte + Tailwind)
- Flowbite Svelte
- Skeleton UI
- DaisyUI
- Tailwind UI (paid but excellent)

### Svelte/SvelteKit Resources
- Official SvelteKit docs
- Svelte Society - community components
- Joy of Code (YouTube tutorials)

### Icons
- Heroicons
- Lucide Icons
- Phosphor Icons
- Iconoir

### Fonts (Google Fonts)
- Inter
- Outfit
- DM Sans
- Satoshi (paid)
- Space Grotesk
- Plus Jakarta Sans

---

## Success Metrics

### Launch Goals
- Site live and fully functional
- Booking system operational
- Dashboard accessible to stylist
- Mobile-friendly and fast (<3s load)
- SEO basics in place

### Post-Launch Metrics to Track
- Booking conversion rate
- Traffic sources
- Most viewed services
- Average session duration
- Mobile vs desktop usage
- Contact form submissions

---

*This document should be updated as the project evolves and new requirements emerge.*