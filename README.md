# Eye Care Centre Jaipur - Professional Frontend Codebase

A clean, modular, production-ready static frontend codebase for **Eye Care Centre Jaipur**, led by Dr. Jiyu Agrawal. Built using pure HTML5, Vanilla CSS3, Vanilla JavaScript, and JSON with zero framework or CDN dependencies.

## 📁 Project Architecture

```
EyeCareCentre/
├── index.html               # Home Page
├── about.html               # About Us & Legacy
├── doctors.html             # Specialist Doctors & Profiles
├── services.html            # Specialties & Services Overview
├── treatments.html          # Ophthalmic Treatments & Procedures
├── facilities.html          # Infrastructure & Technology
├── gallery.html             # Image Showcase & Lightbox Viewer
├── faq.html                 # Frequently Asked Questions Accordion
├── contact.html             # Location, Map & Inquiry Form
├── appointment.html         # Consultation Booking Form
│
├── assets/
│   ├── css/
│   │   ├── variables.css    # CSS Custom Properties & Design Tokens
│   │   ├── style.css        # Main Stylesheet, Layout, Components & Forms
│   │   ├── responsive.css   # Breakpoint Media Queries & Mobile Drawer
│   │   └── animations.css   # Micro-interactions & Keyframe Animations
│   │
│   ├── js/
│   │   ├── utils.js         # Modal Dialogues & Toast Helpers
│   │   ├── navigation.js    # Header Scroll Effect & Active Page Linker
│   │   ├── forms.js         # Form Validation & Feedback Handlers
│   │   └── script.js        # Stats Counter, FAQ Accordion & Lightbox
│   │
│   ├── images/              # Local Media Assets
│   ├── icons/               # SVG & Icon Resources
│   └── fonts/               # Font Resources
│
├── data/
│   ├── doctors.json         # Doctor Profiles Structured Data
│   ├── services.json        # Services Data
│   └── faq.json             # FAQ Data
│
├── README.md                # Project Overview & Setup Instructions
└── LICENSE                  # MIT License
```

## 🌟 Refactoring Highlights

- **Pure Vanilla Stack**: Completely free of Tailwind CSS, React, Vue, Bootstrap, npm, or CDN scripts.
- **CSS Design System**: Unified design tokens (`variables.css`), responsive rules (`responsive.css`), and keyframes (`animations.css`).
- **ES6 JavaScript Modules**: Separated into modular, single-responsibility files (`utils.js`, `navigation.js`, `forms.js`, `script.js`).
- **Live Server Ready**: Opening `index.html` directly in Live Server serves the homepage without any directory listing.
