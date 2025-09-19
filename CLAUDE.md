# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an AI consultancy website project for helping small to medium-sized businesses integrate AI into their operations. The project is currently in the planning phase with a comprehensive development plan documented in `AI-Consultancy-Website-Plan.md`.

## Technology Stack

- **Framework**: Next.js 14 (React-based, SEO-optimized)
- **Styling**: Tailwind CSS + Framer Motion (animations)
- **Content Management**: Sanity CMS (for case studies, blog posts)
- **Deployment**: Vercel
- **Analytics**: Vercel Analytics + Google Analytics
- **Forms**: Formspree or Netlify Forms
- **Email**: Resend

## Project Structure

The planned file structure follows Next.js conventions:
```
src/
├── components/
│   ├── ui/ (reusable UI components)
│   ├── sections/ (page sections)
│   └── layout/ (layout components)
├── pages/
├── styles/
├── lib/ (utilities and configurations)
└── content/ (CMS content)
```

## Key Features to Implement

1. **Business AI Audit Form** - Primary lead generation form with prominent "AUDIT MY BUSINESS" button
2. **Service pages** - AI Strategy & Consulting, Prompt Engineering, Custom Development, Training & Support
3. **Case studies and testimonials**
4. **Interactive elements** - ROI calculator, AI readiness quiz
5. **Blog/resources section**

## Design System

### Colors
- Primary Blue: #1E3A8A
- Secondary Teal: #0D9488
- Accent Orange: #EA580C
- Success Green: #059669 (for "AUDIT MY BUSINESS" button)
- Neutral Gray: #374151
- Light Gray: #F9FAFB

### Typography
- Headings & Body: Inter
- Code/Technical: JetBrains Mono

## Development Standards

- TypeScript for type safety
- ESLint and Prettier for code quality
- Component-based architecture
- Mobile-first responsive design
- WCAG 2.1 AA accessibility compliance

## Performance Requirements

- Core Web Vitals: All green scores
- Page load: < 2 seconds
- SEO Score: 95+ on Lighthouse
- Accessibility: WCAG 2.1 AA compliant

## Implementation Phases

1. **Foundation** - Next.js setup, Tailwind CSS, component library
2. **Core Pages** - Homepage, Services, About, Contact, Business AI Audit
3. **Content & Polish** - Case studies, blog, animations, SEO
4. **Launch & Optimization** - Testing, analytics, deployment

## Key Pages

- `/` - Homepage with hero section and Business AI Audit form
- `/services` - Four main service categories
- `/case-studies` - Success stories with metrics
- `/about` - Team and company information
- `/contact` - Multiple contact methods and forms
- `/audit` - Dedicated Business AI Audit landing page
- `/blog` - Resources and insights

## Important Notes

- The Business AI Audit form is a critical lead generation tool and should be prominently featured
- All content should avoid technical jargon and focus on business benefits
- Target audience is SMBs (10-500 employees) without technical teams
- Emphasize measurable results and human-centered AI approach