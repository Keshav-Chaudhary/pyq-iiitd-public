<div align="center">

# IIITD PYQ's — Academic Archive Hub

**Fast, modern, and free past-year examination archive for IIIT-Delhi students.**  
Zero sign-up · Offline-ready PWA · Dual-theme (Dark & Light)

[![Live App](https://img.shields.io/badge/Live_Site-pyq--iiitd.web.app-3FADA8?style=flat-square&logo=firebase&logoColor=white)](https://pyq-iiitd.web.app)
[![Status](https://img.shields.io/badge/System_Status-Operational-10b981?style=flat-square)](https://pyq-iiitd.web.app/status)
[![Latest Release](https://img.shields.io/badge/Release-v1.3.0-0f172a?style=flat-square)](https://github.com/Keshav-Chaudhary/pyq-iiitd-public/releases)
[![Archive](https://img.shields.io/badge/Archive-1%2C734%2B_Files-3b82f6?style=flat-square)](https://github.com/Keshav-Chaudhary/IIITD-PYQs)

[Explore Live Site](https://pyq-iiitd.web.app) · [System Status](https://pyq-iiitd.web.app/status) · [Contribute Papers](https://github.com/Keshav-Chaudhary/IIITD-PYQs) · [Report an Issue](https://github.com/Keshav-Chaudhary/pyq-iiitd-public/issues)

</div>

---

## About

**IIITD PYQ's** is a student-built web platform that indexes past-year exams, quizzes, tutorials, solutions, and B.Tech curriculum mappings for IIIT-Delhi into one fast, searchable interface.

> **Why is the source code private?**  
> To protect curated metadata, edge-API configuration, and automated sync infrastructure from scraping and abuse, the application codebase lives in a private repository. This public repository serves as the project's documentation hub, release changelog, issue tracker, and community reference.

---

## Key Features

- **Instant Search & Command Palette (`Ctrl+K` / `/`):** Search courses by abbreviation, full name, or official course code from anywhere in the app.
- **Personal Study Desk:** Pin favorite courses and jump straight back into recently opened papers (stored locally in your browser — no accounts or tracking).
- **B.Tech Curriculum Explorer:** Browse Semesters 1–6 core/elective mappings across all IIIT-Delhi B.Tech branches with direct links to linked PYQ archives.
- **Inline PDF Viewer (`PDF.js`):** Crisp retina canvas rendering built for desktop, Android Chrome, and iOS Safari — complete with `75%`–`250%` zoom controls, click-to-reset percentage readout, inline open, and one-click download.
- **Faculty Context & Profiles:** View historical course instructors, offering terms, institutional profile links, and email copy buttons inside a responsive profile modal.
- **Repository Analytics:** Interactive charts covering archive growth by year, branch distribution, file types, and category breakdowns (with CSV export).
- **System Status Page (`/status`):** Live edge API health check, round-trip latency, sync timestamp, and primary/mirror routing overview.
- **Offline-Ready PWA:** Smart Service Worker caching for fast repeat visits and offline resilience.
- **Automatic Mirror Failover:** Seamlessly falls back to the backup document mirror if a primary file is unavailable or times out.

---

## High-Level Architecture

The platform separates the **static frontend**, **edge metadata/delivery layer**, and **community paper storage** so the browser bundle stays tiny and papers always stay in sync without manual intervention.

```mermaid
flowchart TD
    subgraph USER["Student Browser (PWA)"]
        UI["React + Vite Frontend\n(Search, Study Desk, Curriculum, Analytics)"]
        PDF["Inline PDF.js Viewer\n(Canvas Rendering + Zoom Controls)"]
        SW["Service Worker Cache\n(App Shell + Recent Data)"]
        UI --> SW
        PDF --> SW
    end

    subgraph EDGE["Global Edge Layer"]
        API["Edge API & Caching Layer\n(Origin Guard · Rate Limiting · Failover)"]
        STORE[("Distributed Edge Store\n(Sliced Catalog, Analytics, Faculty & Avatars)")]
        PROXY["Inline PDF Streaming Proxy\n(Content-Type & Mirror Failover)"]
        API <--> STORE
        API --> PROXY
    end

    subgraph DATA["Upstream Paper Sources"]
        PRIMARY["Primary Archive\nKeshav-Chaudhary/IIITD-PYQs"]
        MIRROR["Backup / Upstream Mirror\nNalishJain/IIITD-PYQs"]
        SYNC["Automated Daily Sync\n(Diffing · Safety Guards · Incremental Updates)"]
        MIRROR -->|"Daily Sync"| PRIMARY
        PRIMARY --> SYNC
        SYNC -->|"Changed records only"| STORE
    end

    UI <-->|"Sliced JSON requests"| API
    PDF <-->|"Streamed PDF bytes"| PROXY
    PROXY -->|"Primary"| PRIMARY
    PROXY -.->|"Automatic fallback"| MIRROR
```

### Design Principles
- **Data Minimization:** The frontend downloads only lightweight summaries initially; individual subject papers and instructor histories are fetched on demand.
- **Edge Security:** Data and media routes enforce origin/referrer validation, request throttling, and safe path validation.
- **Resilience:** Dual-origin failover ensures PDFs remain accessible even if one upstream source is temporarily unavailable.
- **Privacy by Default:** No sign-up, no personal tracking cookies; pins and recent history stay strictly in `localStorage`.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React 18, Vite 6, React Router 7 |
| **UI & Charts** | Lucide Icons, Framer Motion, Recharts |
| **PDF Rendering** | `pdfjs-dist` (Canvas renderer) |
| **PWA / Caching** | `vite-plugin-pwa` (Workbox) |
| **Hosting** | Firebase Hosting |
| **Edge API & Store** | Cloudflare Workers + Distributed Edge KV |
| **Automation** | GitHub Actions (Daily delta sync & CI/CD) |

---

## Release History

### `v1.3.0` — December 30, 2026
*Edge API Architecture, Inline PDF.js Viewer & System Status*
- Migrated all course catalogs, analytics, subject archives, faculty records, and instructor avatars to a fast, edge-cached API.
- Dramatically reduced client bundle sizes (`index.js` down ~58%, `SubjectDetail.js` down ~81%).
- Replaced Google Drive & native iframe previews with crisp retina **`pdfjs-dist` `<canvas>`** rendering and inline edge PDF streaming (no forced downloads).
- Added compact `+` / `−` zoom controls (`75%`–`250%`) with click-to-reset percentage readout and isolated mobile scrolling.
- Added the minimalist **`/status`** System Status page with live API latency, sync metadata, and routing overview.
- Centered `FacultyModal` via React Portal across desktop and mobile viewports.
- Unified `/subjects` search bar styling to match the Home page search experience.
- Added automated incremental sync with orphan cleanup and explicit `Other` categorization for newly added courses.
- Added hover/focus tooltip to the `Mirror` badge explaining backup failover.

### `v1.2.2` — December 30, 2026
- Reliability, visual polish, and pre-migration stability updates.

### `v1.2.1` — December 29, 2026
- Incremental UI/UX refinements and bug fixes across course views.

### `v1.2.0` — December 28, 2026
- Expanded faculty context integration, timetable-derived metadata, and component polish.

### `v1.1.0` — December 28, 2026
*Design System Overhaul, Study Desk & Dual-Origin Failover*
- Redesigned dual-theme glassmorphic studio UI and motion system.
- Added Study Desk (pinned courses & recently viewed PDFs).
- Introduced automatic dual-origin failover for resilient PDF access.
- Upgraded automated sync pipeline and documentation.

### `v1.0.0` — June 17, 2026
*Initial Public Release*
- Launched IIITD PYQ's web platform with branch/semester filtering, global search, B.Tech curriculum hub, Recharts analytics, contributors podium, PDF viewer, and PWA support.

---

## Contributing Papers

Missing a quiz, midsem, endsem, or rubric? You can help the next batch directly — no coding required:

1. Open the community paper repository: **[Keshav-Chaudhary/IIITD-PYQs](https://github.com/Keshav-Chaudhary/IIITD-PYQs)**.
2. Place your file inside the matching course/year folder:
   ```text
   <COURSE_ABBR>/<COURSE_ABBR> <YEAR>/<File_Name>.pdf
   ```
   *(e.g., `DSA/DSA 2026/Midsem_Solution.pdf`)*
3. Open a Pull Request. Once merged, the platform automatically indexes and serves the new paper on the next daily sync — new course folders go live automatically too!

### Reporting Bugs or Data Corrections
- **Website bugs / feature requests:** Open an issue in **[pyq-iiitd-public/issues](https://github.com/Keshav-Chaudhary/pyq-iiitd-public/issues)**.
- **Course name, branch, or faculty correction:** Open an issue with the course abbreviation and updated details.

---

## Disclaimer

- **IIITD PYQ's** is an independent, student-maintained project and is **not officially affiliated with or endorsed by IIIT-Delhi**.
- Course–instructor mappings and curriculum tables are student-compiled from publicly circulated academic documents and may lag behind add/drop changes or revisions. Always verify official schedules and records against IIIT-Delhi's ERP and academic office notices.
- Past examination papers, rubrics, and faculty portraits remain the property of their respective authors and IIIT-Delhi. Removal or correction requests are honored promptly via GitHub Issues.

---

<div align="center">
  Built &amp; Maintained by <a href="https://github.com/Keshav-Chaudhary">Keshav Chaudhary</a>
</div>
