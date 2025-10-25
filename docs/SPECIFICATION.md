# Project Brief: Corporate Website with Astro and Cloudflare Pages

## Overview
Create a modern, professional corporate website using Astro framework that can be deployed to Cloudflare Pages. The website should be fast, SEO-optimized, and easy to maintain.

## Technical Requirements

### Framework & Setup
- Use Astro (latest stable version)
- Configure for static site generation (SSG)
- Set up proper project structure with organized folders
- Include Cloudflare Pages adapter (@astrojs/cloudflare)
- Add necessary configuration files (astro.config.mjs, tsconfig.json)
- Source code hosted at Github

### Styling
- Use Tailwind CSS for styling
- Implement a modern, clean design with professional color scheme
- Ensure fully responsive design (mobile, tablet, desktop)
- Use consistent spacing and typography throughout
- Implement dark-mode

### Pages Required
1. **Homepage** - Hero section, company overview, key services/products, CTA buttons
2. **About Us** - Company story, mission/vision, team section (with placeholder photos)
3. **Services/Products** - Grid/card layout showcasing offerings with descriptions
4. **Contact** - Contact form (can be static form with mailto or API endpoint), company details, map placeholder
5. **Blog/News** (optional but recommended) - List of blog posts, individual post pages using Markdown

### Components to Include
- Header with navigation (responsive mobile menu)
- Footer with links, social media icons, copyright
- Hero section component
- Service/Product card component
- Call-to-action sections
- Newsletter signup form (placeholder)

### Features
- SEO optimization (meta tags, Open Graph, sitemap)
- Smooth scroll animations (subtle, professional)
- Contact form with basic validation
- Fast page load times (Lighthouse score 90+)
- Accessibility compliance (WCAG AA)
- Dark mode toggle (optional but nice to have)

### Content
- Use placeholder content (Lorem ipsum alternative or realistic business text)
- Include placeholder images (use Unsplash or similar service URLs)
- Add sample blog posts (3-5 posts) written in Markdown

### Deployment Configuration
- Include `wrangler.toml` or necessary Cloudflare Pages configuration
- Add `.gitignore` for node_modules and build artifacts
- Include README.md with:
  - Setup instructions
  - Development commands
  - Deployment steps for Cloudflare Pages
  - Environment variables needed (if any)

### Code Quality
- Clean, well-organized code structure
- Comments for complex sections
- Consistent naming conventions
- TypeScript where beneficial
- No console errors or warnings

## Design Guidelines
- Modern, professional aesthetic suitable for B2B or corporate clients
- Use of white space effectively
- Clear visual hierarchy
- Professional color palette (suggest: blues/grays for trust, or customize)
- High-quality imagery (even if placeholders)
- Consistent button and form styles

## Deliverables
- Complete Astro project ready to run with `npm install` and `npm run dev`
- All pages fully functional and styled
- Deployment-ready configuration for Cloudflare Pages
- Documentation for customization and deployment

## Success Criteria
- Site loads in under 100ms
- Perfect responsiveness on all devices
- Mobile first design
- Easy to add new pages and blog posts using Markdown files located in the project
- Clear code that can be easily modified
- Successful deployment to Cloudflare Pages

## Optional Enhancements (if time permits)
- Animation on scroll (AOS or similar)
- Image optimization
- Testimonials section with slider
- FAQ section with accordion
- Multi-language support structure
