<div align="center">

<img src="https://img.shields.io/badge/ReviewIQ-AI%20Powered-3b82f6?style=for-the-badge&logo=star&logoColor=white" alt="ReviewIQ Badge"/>

# 🌟 ReviewIQ — AI-Powered Review Intelligence Dashboard

**A production-quality SaaS dashboard for monitoring customer sentiment, managing online reputation, and generating AI-assisted review responses — all from a single HTML file.**

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white)](https://www.chartjs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

</div>

---

## 🔴 Problem

Modern businesses collect reviews across dozens of platforms — Google, Yelp, TripAdvisor, Amazon, and more. Managing this fragmented feedback is painful:

- **No single source of truth** — teams switch between multiple dashboards to track reviews across platforms.
- **Delayed responses** — manually reading and replying to hundreds of reviews every week is time-consuming, leading to slow or zero responses, damaging brand credibility.
- **Zero analytics** — businesses lack actionable, visual insight into sentiment trends, peak complaint periods, and rating distributions.
- **Reputation blind spots** — companies often don't know their overall online reputation health until it's too late, costing them customers and revenue.
- **High tool cost** — existing enterprise tools (Birdeye, Podium, Yext) require expensive SaaS subscriptions and complex onboarding, blocking small-to-mid businesses from leveraging review intelligence.

---

## ✅ Solution

**ReviewIQ** is a zero-dependency, single-file SaaS dashboard that gives businesses a unified command center for their entire review ecosystem.

It solves the above problems by providing:

| Pain Point | ReviewIQ Solution |
|---|---|
| Fragmented platforms | Unified multi-platform review table (Google, Yelp, Amazon, TripAdvisor) |
| Slow manual replies | AI Reply Assistant with one-click response generation |
| No analytics | 6 live Chart.js visualizations for sentiment, volume, ratings, and trends |
| Reputation blind spots | Real-time Reputation Health Score ring with historical trend |
| High tool cost | 100% free, open-source, runs from a single HTML file — zero infrastructure needed |

No server. No database. No build tools. Just open `index.html` in a browser.

---

## ✨ Features

### 📊 Overview Dashboard
- **KPI Cards** with animated count-up numbers (Total Reviews, Avg Rating, Response Rate, Sentiment Score)
- **Review Volume Trend** — gradient line chart showing monthly review volume over 6 months
- **Recent Activity Feed** — real-time log of incoming reviews and AI actions

### 💬 Reviews Management
- **Multi-criteria live filter** — search by text, filter by star rating (1–5), sentiment (Positive/Neutral/Negative), and platform simultaneously
- **AI Reply Assistant Modal** — opens per-review, simulates AI response generation with a typewriter animation, and marks reviews as resolved

### 📈 Analytics View
- **Sentiment Doughnut** — positive/neutral/negative breakdown with percentage labels
- **Platform Distribution** — polar area chart comparing review volume per platform
- **Rating Bar Chart** — distribution of 1–5 star ratings
- **Response Time Trend** — line chart tracking team response speed improvements over time

### 🛡️ Reputation Health
- Circular reputation score indicator (0–100 scale)
- Historical reputation trend comparison
- Competitive benchmarking notes

### 🤖 AI Insights
- AI-generated strategic recommendations based on review patterns
- Actionable insight cards with severity levels (critical, medium, positive)

### 👥 Customers & Team
- Customer profile cards with review history summary
- Team member management with role assignments and performance metrics

### ⚙️ Settings
- **Theme Customizer** — 4 accent themes (Indigo Aurora, Emerald Horizon, Crimson Cyber, Amber Glow) with `localStorage` persistence
- **API Key Manager** — generate, copy, and revoke developer tokens
- **Webhook Tester** — configure endpoints and fire test payloads with live status feedback
- **Profile Management** — update display name and alert email with toast confirmation

### 📱 Responsive Layout
- Fixed sidebar on desktop (1024px+)
- Icon-only collapsed sidebar on tablet (768–1024px)
- Full-screen drawer navigation on mobile (<768px) with hamburger toggle

### 🔔 Notification Center
- Header bell dropdown listing recent system alerts with timestamps and color-coded icons

---

## 🎨 Design Decisions

### 1. Single-File Architecture
The entire application — styles, markup, and logic — lives in one `index.html` file (~158 KB). This was a deliberate constraint to:
- Eliminate build pipelines, Node.js dependencies, and deployment complexity
- Make the project instantly shareable and runnable (just double-click)
- Demonstrate that production-quality UI is achievable without frameworks

### 2. Glassmorphism Dark Theme
The UI uses a deep dark base (`#080b11`) with translucent frosted-glass panels (`rgba(16, 22, 35, 0.65)` + `backdrop-filter: blur`). This design language:
- Is the current standard for premium enterprise SaaS (Vercel, Linear, Raycast)
- Provides excellent contrast for data-dense dashboards
- Reduces eye strain during long working sessions

### 3. CSS Custom Properties for Theming
All accent colors are defined as CSS variables (`--accent-primary`, `--accent-glow`, `--accent-gradient`). Switching themes requires only changing the `data-theme` attribute on `<html>` — no JavaScript class juggling or style injection. This keeps theme transitions instant and smooth.

### 4. SPA Without a Framework
View routing is implemented by toggling `display` on `<div class="dashboard-view">` containers, driven by a central `switchView(id)` function. This avoids the overhead of React Router or Vue Router while delivering identical UX. A `state` object acts as a lightweight store.

### 5. Chart.js with SVG Fallbacks
All 6 charts include an automated SVG fallback that renders if Chart.js fails to load from CDN. This ensures the dashboard remains fully functional in offline environments or restricted networks.

### 6. Typewriter AI Animation
The AI Reply modal uses a `setInterval`-based typewriter effect (character by character) to simulate generative AI output. This creates a believable, engaging demo experience without any actual API call, making it portable and cost-free.

### 7. Vanilla JS Over Frameworks
No React, Vue, Angular, or Svelte. Pure DOM manipulation and event delegation throughout. Benefits:
- Zero bundle size overhead
- Instant load time
- No dependency rot or version conflicts — this file will work identically in 10 years

---

## 🚀 Future Scope

| Milestone | Description |
|---|---|
| **Real API Integration** | Connect to Google Business API, Yelp Fusion API, and Trustpilot API to pull live reviews instead of mock data |
| **GPT-4 Reply Generation** | Replace the simulated typewriter with actual OpenAI API calls for contextually accurate, brand-voice-matched replies |
| **Backend & Auth** | Add a Node.js/FastAPI backend with JWT authentication for multi-user team access and per-account data isolation |
| **Database Storage** | Persist reviews, settings, and response history in PostgreSQL or Supabase instead of browser `localStorage` |
| **Email & SMS Alerts** | Trigger automated Twilio/SendGrid notifications when a 1-star review is detected, enabling instant damage control |
| **Scheduled Reports** | Generate and email weekly PDF reputation reports using jsPDF, automatically summarizing key metric changes |
| **Sentiment NLP Engine** | Integrate a real NLP model (BERT or GPT) to accurately classify review sentiment instead of using static mock data |
| **Review Response A/B Testing** | Track which AI reply templates generate the most positive follow-up engagement and auto-optimize over time |
| **White-Label Mode** | Allow agencies to rebrand the dashboard with custom logos, color palettes, and client-specific domain configurations |
| **Multi-Location Support** | Support chains and franchises with location-level drill-down analytics and location-specific review streams |

---

## 🏃 Getting Started

```bash
# Clone the repository
git clone https://github.com/ruthvik1812/reviewiq-dashboard.git
cd reviewiq-dashboard

# Option 1: Open directly (no server needed for basic use)
start index.html

# Option 2: Serve locally for full CDN asset loading
python -m http.server 8000
# Then navigate to http://localhost:8000/
```

> **Requirements:** A modern browser (Chrome, Firefox, Edge, Safari). No Node.js, npm, or any other tooling required.

---

## 📁 Project Structure

```
reviewiq-dashboard/
└── index.html          # Entire application (~158 KB, 4,182 lines)
    ├── <style>          # Design system, glassmorphism, component CSS (~2,200 lines)
    ├── <body>           # SPA markup — sidebar, header, 8 dashboard views
    └── <script>         # All JS logic — routing, charts, filtering, modals (~1,600 lines)
```

---

## 🛠️ Tech Stack

| Technology | Role |
|---|---|
| **HTML5** | Semantic page structure and SPA view containers |
| **CSS3** | Glassmorphism design system, animations, responsive layout |
| **Vanilla JavaScript** | SPA routing, state management, chart init, modals, filtering |
| **Chart.js 4** | All data visualizations (line, doughnut, bar, polar area) |
| **Lucide Icons** | Crisp SVG icon set for navigation and UI elements |
| **Google Fonts** | Inter (body) and Outfit (headings) for premium typography |

---

## 📄 License

MIT License © 2026 [ruthvik1812](https://github.com/ruthvik1812)

---

<div align="center">
  <p>Built with ❤️ as a zero-dependency, single-file SaaS demo</p>
  <p>⭐ Star this repo if you found it useful!</p>
</div>
