# Sarat Banik – Developer Portfolio Website

A responsive, single-page personal developer portfolio built with HTML5, Tailwind CSS, Custom CSS3, and Vanilla JavaScript. It showcases Sarat Banik's profile, hackathon experience, internships, technical skills, featured projects, education, certifications, and direct contact information.

## Project Overview

This portfolio brings together academic background, hands-on machine learning and full-stack projects, hackathon work, internships, and verified certifications in a fast, zero-backend web interface. Everything runs purely on the client side with no build step, package installation, or server-side database required.

The site uses a monochrome design system in both light mode (`#3d3d3d` dark grey with `#858585` accents) and dark mode (`#eeeeee` light grey over layered pure black shades `#000000`–`#1f1f1f`), paired with smooth scrolling, infinite horizontal marquees, and interactive modals for project details and certificates.

## Features

- Responsive single-page layout for desktop, tablet, and mobile screens.
- Light and dark mode toggle persisted in the browser using `localStorage`.
- Minimalist monochrome palette (`#858585` accent, `#3d3d3d` in light mode, `#eeeeee` and pure black shades in dark mode).
- Fixed glassmorphic navigation bar with scroll progress indicator, active section highlighting, and slide-out mobile drawer.
- Direction-aware floating scroll button that switches between scroll-up and scroll-down on both laptop and mobile screens.
- Profile section featuring bio, **Profile Summary** modal, email link, and 14 rounded-square social/developer ecosystem icon links (including GitHub, LinkedIn, Streamlit, Hugging Face, HackerRank, LeetCode, GitLab, YouTube, X, Instagram, Facebook, Threads, Google Scholar, and Reddit).
- Experience & Internships section organized with hackathons first (**VibeCon 2.0**, **CodeWars Hackathon**, **Hack'em Hex**, and **Grand Hack IPEC**) followed by internships and work experience (**Qubrik**, **Prodigy InfoTech**, **Soft Nexis Technology**, **CodeAlpha**, and **M/S Uttara Electric**), each with project-first summaries and certificate preview buttons where applicable.
- Full-viewport-width seamless right-to-left infinite marquees for **Selected Projects & Live Apps.** and **Certifications.** with pause-on-hover and soft edge fades.
- Interactive modals for project details (with source/live app links) and all 13 certification images with credential IDs.
- Structured **Skills** (2x2 grid) and **Education** (2-column grid) sections.
- Clean **Direct Communication** section with direct email launch and base location.
- Zero external icon library dependency—all brand logos and UI icons use crisp inline SVGs.

## Application Overview

The following screenshots show the portfolio website in both light and dark modes. The preview images are stored in `assets/` inside this repository.

### 1. Hero Section (Light Mode)

The light-mode landing screen features the navigation bar, role badge, bold **Architecting Code. Shipping Intelligence.** headline, subtitle, and primary call-to-action buttons.

![Portfolio Hero Section - Light Mode](assets/Preview-1.png)

### 2. Selected Projects & Live Apps. (Light Mode)

The full-width right-to-left infinite marquee showcases featured web, Python, and AI projects with **Details** modal triggers and **Live** links.

![Selected Projects Marquee - Light Mode](assets/Preview-2.png)

### 3. Hero Section (Dark Mode)

The dark-mode landing screen uses pure black layered surfaces (`#000000`–`#1f1f1f`) paired with `#eeeeee` light grey typography and `#858585` accents.

![Portfolio Hero Section - Dark Mode](assets/Preview-3.png)

### 4. Selected Projects & Live Apps. (Dark Mode)

The dark-mode projects marquee highlights ML, Computer Vision, Deep Learning, and NLP projects with high-contrast monochrome cards and the direction-aware floating scroll button.

![Selected Projects Marquee - Dark Mode](assets/Preview-4.png)

### Portfolio Sections

The portfolio is organized into the following sections from top to bottom:

1. **Hero** — Headline (*Architecting Code. Shipping Intelligence.*), role badge, intro subtitle, and ambient blur effects.
2. **Profile** — Bio summary, quick profile modal trigger, matching mail button, 14 social/developer profile links, and a 3x3 Strategic Core grid.
3. **Experience & Internships** — 4 hackathon cards (each with a **View Certificate** modal) followed by internship and remote management cards.
4. **Skills** — Balanced 2x2 matrix covering Programming & Web, Machine Learning & AI, Frameworks & Data, and Tools & Security.
5. **Selected Projects & Live Apps.** — Full-width infinite right-to-left marquee displaying featured ML, Computer Vision, NLP, Python, and full-stack web projects with details modals and live app links.
6. **Education** — 2-column grid covering Bachelor of Computer Applications (BCA) at Galgotias University and AISSCE/AISSE at Saraswati Devi International School.
7. **Certifications.** — Full-width infinite right-to-left marquee of 13 verified certificates, each opening a modal preview with the certificate image and Credential ID.
8. **Direct Communication** — Direct email card (`Launch Mailer`) and base location card.
9. **Footer** — Profile photo with uppercase **SARAT BANIK** branding, quick section links, and centered copyright notice (`© 2027 SARAT BANIK PORTFOLIO`).

## Application Workflow

1. Open the website in a browser directly, through a local server (VS Code Live Server, Python, or XAMPP), or via Cloudflare Pages.
2. The browser loads Tailwind CSS (`3.4.17` CDN) and the Google Font `Outfit`, then restores the user's saved light or dark theme from `localStorage`.
3. JavaScript dynamically renders the social links, strategic core cards, experience entries, skill bars, project marquee, education cards, and certification marquee from structured in-file data.
4. Visitors can toggle themes, scroll between sections using the navbar or floating direction-aware button, and hover over marquees to pause them.
5. Selecting **Details**, **Profile Summary**, or **View Certificate** opens an accessible modal displaying full information or the certificate image.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Semantic page structure, accessible controls, and modal containers |
| Tailwind CSS (v3.4.17 CDN) | Responsive grid layout, utility styling, dark mode, and glassmorphism |
| Custom CSS3 | `@keyframes` animations (`revealUp`, `floatOrb`, `marqueeRTL`), edge masks, and scrollbars |
| Vanilla JavaScript (ES6+) | Dynamic DOM rendering, modals, scroll tracking, mobile menu, and theme state |
| Google Fonts (`Outfit`) | Typography across weights `300–900` |
| Inline SVG | Custom brand logos for 14 social/developer platforms and UI icons |
| Web Storage API (`localStorage`) | Persists light/dark theme preference between visits |

## Project Structure

```text
sarat-banik-portfolio/
│
├── index.html
├── README.md
│
└── assets/
    ├── 1788758793981.jpg
    ├── arcX-Cyber-Threat-Intelligence-101.jpg
    ├── AWS-Machine-Learning-Terminology-and-Process.jpg
    ├── c04a9755-b6f7-4ac6-9050-67faa280b138.jpg
    ├── Cisco-Cyber-Threat-Management.jpg
    ├── Cisco-Introduction-to-Cybersecurity.jpg
    ├── Cisco-Networking-Basics.jpg
    ├── Deloitte-Cyber-Job-Simulation.jpg
    ├── Deloitte-Data-Analytics-Job-Simulation.jpg
    ├── Deloitte-Technology-Job-Simulation.jpg
    ├── Forage-Tata-GenAI-Powered-Data-Analytics-Job-Simulation.jpg
    ├── HackerRank-CSS-Basic.jpg
    ├── HP-AI-for-Beginners.jpg
    ├── Preview-1.png
    ├── Preview-2.png
    ├── Preview-3.png
    ├── Preview-4.png
    ├── Prodigy-InfoTech-Internship-Certificate.png
    ├── sb-photo-2.jpg
    ├── Simplilearn-Introduction-to-Generative-AI-Fundamentals.jpg
    ├── Soft-Nexis-Technology-Internship-Certificate.jpg
    ├── TCS-iON-Career-Edge-Young-Professional.jpg
    ├── Unstop-Hackem-Hex.jpg
    └── Unstop-HackShastra-Grand-Hack-IPEC.jpg
```

## Limitations

- Uses Tailwind CSS and Google Fonts via CDN, so an active internet connection is required for full styling and font loading.
- Project, experience, and certification data are stored statically inside `index.html` rather than fetched from a backend API or CMS.
- Does not include a server-side contact form; visitors reach out via the direct `mailto:` email link.

## Future Improvements

- Bundle Tailwind CSS locally with a minimal build config for offline styling support.
- Add category filters and search inside the Projects and Certifications sections.
- Convert images to optimized `.webp` format to reduce total repository size and improve load speed.
- Add a custom domain and Open Graph meta tags for rich link previews on LinkedIn and X.

## Developed By

<div align="center">

**SARAT BANIK**

[LinkedIn](https://www.linkedin.com/in/saratbanik/)

</div>
