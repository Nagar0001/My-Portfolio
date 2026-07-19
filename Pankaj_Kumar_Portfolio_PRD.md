# Product Requirements Document
## Pankaj Kumar — Data Analyst Portfolio Website

**Prepared for:** Pankaj Kumar
**Document type:** Product Requirements Document (PRD)
**Date:** July 2026
**Reference/Inspiration:** "Essanza" portfolio template (dark hero, minimalist grid, red accent)

---

## 1. Overview

Pankaj Kumar is a Data Analyst with hands-on experience in Power BI, SQL, Python, and Tableau. He is building a personal portfolio website to showcase his professional experience, dashboard/analytics projects, skills, and education, with the goal of attracting recruiters, hiring managers, and freelance/consulting opportunities.

The visual direction is inspired by the "Essanza" template — a dark, minimalist, editorial-style portfolio with a bold hero name treatment, a red accent color, pill-shaped tags, and card-based project/recognition sections. The layout will be adapted from a design-portfolio format to a **data analyst / analytics portfolio** format (dashboards and reports instead of visual design work).

---

## 2. Goals & Objectives

| Goal | Description |
|---|---|
| Professional credibility | Present Pankaj as a skilled, results-driven data analyst with quantifiable impact |
| Lead generation | Make it easy for recruiters/clients to view his resume, dashboards, and contact him |
| Showcase work | Highlight dashboard/analytics projects (Power BI, Tableau, SQL, Python) with visuals |
| Differentiate | Use a modern, minimal aesthetic (not a generic resume template) to stand out |
| Fast load / mobile-friendly | Clean, performant single-page or few-page site |

---

## 3. Target Audience

- Recruiters and HR teams at product/analytics companies
- Hiring managers on LinkedIn/Naukri
- Potential freelance/consulting clients needing Power BI / dashboard work
- Peers and professional network (LinkedIn traffic)

---

## 4. Site Structure / Information Architecture

Single-page scrolling site (optionally with anchor navigation), structured as:

1. **Navigation Bar** — Logo/Name, Projects, About, Experience, Skills, Contact CTA button
2. **Hero Section** — Name, tagline, professional photo, local time widget (optional), "View Projects" CTA, social links
3. **Intro / Value Statement** — Short paragraph on approach to data analysis (adapted from resume summary)
4. **Selected Projects / Dashboards** — Grid of project cards (image + title + category tag)
5. **Services / What I Do** — Data Analysis, Dashboard Development, Data Integration & Automation, Reporting & Insights (adapted from skills/experience)
6. **Work Experience Timeline** — Company, role, dates, key achievements
7. **Recognition / Highlights** — Quantified achievements presented as "award-style" cards (e.g., "40% reduction in manual reporting time")
8. **Skills & Tools** — Technical skill tags (Power BI, SQL, Python, Tableau, DAX, Excel, MySQL, ML)
9. **Education & Certifications**
10. **Contact / Footer** — Email, phone, LinkedIn, resume download button

---

## 5. Content Mapping (from Resume → Website Sections)

### 5.1 Hero
- **Name:** Pankaj Kumar
- **Title:** Data Analyst
- **Tagline (adapted from summary):** "Turning complex data into clear, actionable insights."
- **Location:** Gurgaon, Haryana

### 5.2 About / Summary
> Data analyst with hands-on experience in Power BI and SQL. Skilled in developing interactive dashboards and performing data integration to create actionable insights. Proficient in Python and Tableau, with a proven ability to transform complex data into clear, impactful reports that drive business decisions.

### 5.3 Work Experience (Timeline Section)
| Company | Role | Duration | Key Highlights |
|---|---|---|---|
| Tata Motors Ltd | Data Analyst | 2025 – Present | Sales performance reports, dealer/state market share dashboards, Power BI dashboards, NextGen Portal automation, demand forecasting |
| Pestonics Pest Management Pvt Ltd | Data Analyst | 2024 – 2025 | Power BI dashboards for Blinkit stakeholders, DAX measures, EDA, 40% reduction in manual reporting time |
| Bill Gosling Outsourcing | Compliance Specialist | 2023 – 2024 | Audits & risk assessments, 30% reduction in compliance incidents, 100% compliance rating |
| Teleperformance Global Services | Customer Data Associate | 2021 – 2022 | Data integrity management, 20% reduction in data discrepancies, 15% faster decision-making |

### 5.4 Internships
- Data Science Intern — Code Alpha (Feb–May 2024)
- Data Science Intern — Code Soft (May–June 2024)

### 5.5 Featured Projects (Project Grid — replaces "Selected Projects" in inspiration)
1. **Ecommerce Sales Dashboard** — Power BI, DAX, API integration; 20% increase in conversion rate, 15% reduction in stockouts
2. **Call Centre Analysis Dashboard** — Real-time dashboard; 25% faster response times, 30% increase in agent productivity

### 5.6 Recognition / Impact Highlights (replaces "Awards" section from inspiration)
- 40% reduction in manual reporting time (automation)
- 30% reduction in compliance-related incidents
- 100% compliance rating in external evaluations
- 20% reduction in data discrepancies

### 5.7 Skills & Tools
- **Technical:** Power BI (DAX, API Integration), SQL, MySQL, Python, Tableau, Machine Learning, Advanced Excel
- **Soft Skills:** Problem-Solving, Attention to Detail, Communication, Stakeholder Management
- **Certification:** DOAP (Diploma in Office Automation & Publishing)

### 5.8 Education
- Master of Computer Applications — Mangalayatan University, Aligarh
- Bachelor of Science — Dr. Bhimrao Ambedkar University, Agra
- Data Science & Data Analyst Program — Ducat India, Gurgaon

### 5.9 Contact
- Email: pankajkun21@gmail.com
- Phone: +91-9720382725
- LinkedIn: linkedin.com/in/pankaj-kumar5hd5
- Location: Gurgaon, Haryana

---

## 6. Design System (extracted from inspiration screenshots)

### 6.1 Color Palette
| Token | Hex (approx.) | Usage |
|---|---|---|
| Primary Dark (Background) | `#101010` – `#141414` | Hero section, dark cards |
| Primary Light (Background) | `#F5F5F4` | Body sections, light cards |
| Accent Red | `#E8352C` – `#EF4136` | Logo mark, CTA arrow buttons, bullet dots, highlight tags |
| Text — White | `#FFFFFF` | Headings on dark background |
| Text — Muted Gray (on dark) | `#B5B5B5` | Secondary text on dark background |
| Text — Dark / Near-black | `#111111` | Headings on light background |
| Text — Muted Gray (on light) | `#6B6B6B` | Body copy on light background |
| Pill/Tag Background | `#1A1A1A` (dark) / `#EDEDED` (light) | Skill tags, category chips |

### 6.2 Typography
- **Primary typeface:** Clean, modern grotesque sans-serif (visually similar to *General Sans*, *Neue Montreal*, or *Inter* — geometric, low-contrast, rounded terminals)
- **Display/Hero text:** Extra-large, bold/black weight, tight letter-spacing (used for the name treatment, e.g., "Essanza" style oversized wordmark) → will be adapted to display "Pankaj Kumar" or "Data Analyst"
- **Headings (H2/H3):** Semi-bold, medium size, mixed-weight styling (e.g., part of heading bold black, part in muted gray — as seen in "Designs Recognized **Beyond Boundaries**")
- **Body text:** Regular weight, comfortable line-height, gray tone for secondary descriptions
- **Tags/Labels:** Small uppercase or sentence-case text inside pill-shaped backgrounds

### 6.3 Layout & Components
- **Navigation:** Minimal top bar — wordmark/logo left, nav links center-right, dark pill CTA button ("Contact Us") with red circular arrow icon
- **Hero card:** Large rounded-corner image/photo card with overlay text, floating "status" badge (top-left) and "local time" widget (top-right) — can be adapted to a "currently open to work" badge and IST time display
- **Buttons:** Rounded pill shape; dark background + white text + red circular arrow icon as a recurring CTA pattern
- **Project cards:** Rounded-corner image thumbnails with title + category tag below, in a 2-column grid
- **Recognition/impact cards:** White rounded cards with icon (e.g., trophy), bold headline metric, short description, and small credibility badges (e.g., avatar stack + trust label)
- **Section labels:** Small red dot + uppercase/small-caps eyebrow text (e.g., "● Selected projects", "● Awards Nominee") preceding each section heading
- **Social/contact row:** Row of rounded rectangular buttons with icon + platform name (adapted to LinkedIn, GitHub, Email, Resume Download instead of Facebook/Instagram/Dribbble/Behance)
- **Rounded corners:** Consistently large border-radius (~16–24px) across cards, buttons, and images
- **Whitespace:** Generous padding/margins; alternating dark and light full-width sections

---

## 7. Functional Requirements

| # | Requirement | Priority |
|---|---|---|
| 1 | Responsive design (desktop, tablet, mobile) | Must-have |
| 2 | Downloadable resume (PDF) button | Must-have |
| 3 | Clickable project cards linking to case studies or live dashboard embeds/screenshots | Must-have |
| 4 | Contact form or mailto: CTA | Must-have |
| 5 | Social links (LinkedIn, Email, GitHub if applicable) | Must-have |
| 6 | Smooth scroll navigation / anchor links | Should-have |
| 7 | Embedded Power BI / Tableau public dashboards (iframe) | Should-have |
| 8 | Local time widget / "open to work" badge in hero | Nice-to-have |
| 9 | Dark/light section alternation matching inspiration | Should-have |
| 10 | SEO basics (meta title, description, OpenGraph tags) | Should-have |
| 11 | Analytics (e.g., Google Analytics/Plausible) | Nice-to-have |
| 12 | Fast load performance (optimized images, lazy loading) | Must-have |

---

## 8. Non-Functional Requirements
- Site should load in under 3 seconds on average connections
- Accessible color contrast (especially white text on dark hero, per WCAG AA)
- Cross-browser compatibility (Chrome, Safari, Edge, Firefox)
- Hosting: Vercel/Netlify (if built with React/Next.js) or GitHub Pages for a static build

---

## 9. Suggested Tech Stack
- **Frontend:** Next.js / React + Tailwind CSS (for rapid, component-based build matching the card/grid-heavy design)
- **Animation:** Framer Motion (for subtle hero/scroll animations similar to inspiration)
- **Hosting:** Vercel
- **Forms:** Formspree / EmailJS for contact form without a backend
- **Dashboard embeds:** Power BI "Publish to Web" or Tableau Public embed links

---

## 10. Success Metrics
- Number of resume downloads
- Contact form submissions / email clicks
- LinkedIn profile click-throughs
- Average session duration and scroll depth on project section
- Recruiter inquiries received post-launch

---

## 11. Open Questions
- Does Pankaj want live embedded dashboards (Power BI/Tableau) or static screenshots with case-study write-ups?
- Should the site include a blog/insights section for thought leadership?
- Is a professional headshot/photo available for the hero section?
- Preferred domain name and hosting budget?
