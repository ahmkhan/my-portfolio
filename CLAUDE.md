# Mohammed Ahmer Khan — Portfolio Website

## About the Owner
- **Name:** Mohammed Ahmer Khan
- **Role:** Senior MEAN Stack Developer
- **Location:** Karachi, Pakistan
- **Email:** ahmkhan2000@yahoo.com
- **Phone:** +92 333 350 2989
- **LinkedIn:** https://www.linkedin.com/in/ahmer-khan-724953124/
- **GitHub:** https://github.com/ahmkhan
- **Total IT Experience:** 20+ years (since 1999)
- **MEAN Stack Experience:** 7+ years

## Pending Role Update — DO NOT CHANGE YET
Current role is **Senior MEAN Stack Developer**. Once Ahmer completes his Agentic AI & Robotics learning **and explicitly confirms he is ready**, the role will be updated across: this file, `portfolio-data.ts`, `index.html`, `og-preview.html`, and `resume-preview.html`. Do NOT change the role based on learning progress alone — wait for explicit confirmation.

## Owner's Technical Skills
- **Frontend:** Angular (7yr), JavaScript/ES6+ (8yr), HTML5, CSS3, jQuery
- **Backend:** Node.js (7yr), Express.js
- **Databases:** MongoDB (7yr), MySQL (4yr)
- **AWS:** Elastic Beanstalk, S3, API Gateway, Lambda, DynamoDB, Step Functions, CloudWatch, SES, SQS
- **DevOps:** Serverless Framework, Server Management
- **Tools:** Git, GitHub, BitBucket
- **Currently Learning:** Agentic AI & Robotics

## Deployment
- **Platform:** GitHub Pages (free)
- **Live URL:** https://ahmkhan.github.io/my-portfolio/
- **Repo:** https://github.com/ahmkhan/my-portfolio
- **Deploy command:** `npx ng build && npx angular-cli-ghpages --dir=dist/portfolio/browser`
- **Branch:** `main` (source) → `gh-pages` (deployed build)
- **Dev package:** `angular-cli-ghpages` (devDependency)

## Tech Stack
- **Angular 18** — standalone components, signals, no NgModules
- **SCSS** — custom design system, no external CSS frameworks (no Bootstrap/Tailwind)
- **No Angular Router** — single-page with smooth scroll navigation
- **No backend** — pure static frontend
- **Fonts:** Inter + Fira Code (Google Fonts)

## Project Structure
```
public/
├── favicon.ico                          # Legacy favicon (fallback)
├── favicon.svg                          # Primary SVG favicon (dark bg + cyan AK)
├── Ahmer-Khan-CV.pdf                    # Downloadable CV — generated from resume-preview.html
├── og-image.png                         # Social preview image (1200x630) — generated from og-preview.html
├── profile-photo.png                    # Working copy of profile photo (RGBA transparent PNG, 408x612) — served by Angular, used in Hero section only (NOT About)
└── profile.png                          # Pre-rendered circular profile card (500x500) — generated from profile-card.html
resume-preview.html                      # HTML resume template (open in browser → print to PDF to regenerate)
og-preview.html                          # Social card template → headless Chrome screenshot → public/og-image.png
profile-card.html                        # Circular profile card template → headless Chrome screenshot → public/profile.png
my-profile-image.png                     # Master source photo (RGBA transparent PNG, 408x612) — kept in root (gitignored, not served). Copy to public/profile-photo.png to update the Hero photo.
src/
├── styles.scss                          # Global design system (variables, reset, animations)
├── index.html                           # Entry point — meta/OG tags, loader, Google Fonts
├── app/
│   ├── app.component.ts/html/scss       # Root layout — back-to-top button, page loader removal
│   ├── data/portfolio-data.ts           # All content as typed constants
│   ├── directives/
│   │   └── scroll-animate.directive.ts  # IntersectionObserver — adds 'animate-visible' class
│   ├── services/
│   │   └── scroll.service.ts            # Smooth scroll + active section tracking (signals)
│   └── components/
│       ├── navbar/                      # Fixed navbar, scroll-aware, mobile hamburger, gradient AK logo, GitHub icon link
│       ├── hero/                        # Full-screen — two-column: text+CTA left, circular profile photo right; particles, typing, Download CV
│       ├── about/                       # Full-width: summary text + 4-column stats cards (no photo — photo is in Hero only)
│       ├── experience/                  # Vertical timeline, 5 roles, pulsing dots, hover accent
│       ├── skills/                      # Skill bars animate on scroll (CSS custom property technique)
│       ├── agentic-ai/                  # Learning journey topic cards — section order position 3 (after About)
│       ├── projects/                    # 4 projects — cards have Live + GitHub links
│       └── contact/                     # Contact form (mailto:) + footer + social links
```

## Design System
- **Dark theme:** `#0a0a0f` background, `#1a1a2e` cards
- **Accent:** Cyan/Teal `#00d4aa` with gradient to `#00b4d8`
- **Animations:** CSS transitions + IntersectionObserver directive (no Angular Animations module)
- **Scroll animation pattern:** directive adds `animate-visible` class → CSS transitions fire
- **Skill bar trick:** CSS custom property `--skill-level` set on `.skill-item`, `.skill-category.animate-visible .skill-fill { width: var(--skill-level) }` triggers on scroll
- **Responsive breakpoints:** mobile (768px), tablet (1024px), desktop (1025px+)
- **Static assets:** place in `public/` folder (not `src/`), served at root by Angular

## Guidelines for AI Agents
- See [AGENTS.md](./AGENTS.md) for sub-agent roles
- Use Angular standalone components and signals (no NgModules)
- Write clean code that Ahmer can understand and explain
- Keep the design dark-themed, professional, and responsive
- Do not add external CSS frameworks or libraries without discussion
- All content data lives in `src/app/data/portfolio-data.ts` — edit there, not in templates
- Exception: `projects.component.ts` holds its own `projects` array (not in portfolio-data.ts)
- Content should be accurate to the information in the PDF files
- Static assets (images, icons, favicons) go in `public/` — Angular copies these to dist root
- `images/` (repo root, gitignored) is Ahmer's local screenshot drop folder — he names a file (e.g. `Screenshot_14.png`) and Claude reads it. Pasted chat images can show a stale screenshot, so read the named file. Never commit this folder.
- **Contact form** (in contact section) uses `window.location.href = 'mailto:...'` — no backend, no Formspree needed
- **Email social button** (in contact footer social links) uses `copyEmail()` (clipboard API) NOT a mailto link — shows "Copied!" for 2s. Do not revert to mailto. These are two separate UI elements with different behaviors.
- **IMPORTANT:** `background-image: url()` in Angular component SCSS cannot resolve `public/` assets — always use `<img src="...">` in templates instead
- Profile photo appears ONLY in the Hero section — it was intentionally removed from About to avoid repetition
- Profile photo also in Hero section: same technique, larger circle (340px), `top: -68px` — hidden on mobile (≤768px)
- Hero layout: two-column grid (`1fr 400px`) — text left, photo right; collapses to single column on mobile
- Section order: Hero → About → Agentic AI → Experience → Skills → Projects → Contact (Agentic AI moved up as current-focus USP)
- **MANDATORY — Doc Sync & Push:** After every session where changes are made (or on deploy/push/session close): (1) update `MEMORY.md`, (2) update `CLAUDE.md` and `AGENTS.md`, (3) run `git add CLAUDE.md AGENTS.md && git commit -m "Update docs" && git push origin main`. All three steps required. MEMORY.md is local-only (no git). Do NOT wait for the user to ask.
- **Known build warning:** `hero.component.scss` exceeds the Angular budget by ~747 bytes (6.89 kB vs 6.14 kB limit). This is a known, accepted overage — do not attempt to fix it unless Ahmer explicitly asks.

## AI Dev Assistant Project

A separate full-stack demo project built as a portfolio piece to showcase MEAN stack + Agentic AI skills.

- **Location:** `D:\laptopData\ai claude\ai-dev-assistant\` (separate repo from portfolio)
- **Status:** Live — deployed on Render.com
- **Live URL:** https://ai-dev-assistant.onrender.com
- **GitHub:** https://github.com/ahmkhan/ai-dev-assistant

### Tech Stack
| Layer | Technology |
|---|---|
| Frontend | Angular 18 standalone, SCSS (dark theme matching portfolio) |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas (Mongoose) |
| AI | Google Gemini 2.0 Flash (`@google/generative-ai`) |
| Rate Limiting | `express-rate-limit` (5 req/IP/day) + cookie (2 queries/day frontend) |

### Architecture
- `backend/app.js` — Express entry point; serves `backend/public/browser/` as static files (Angular 18 builder outputs to `browser/` subfolder)
- `backend/src/routes/tasks.js` — `POST /api/tasks/run`, `GET /api/tasks/history`, `GET /api/tasks/:id`
- `backend/src/controllers/taskController.js` — 3 sequential Gemini calls (Planner → Coder → Reviewer)
- `backend/src/models/Task.js` — Mongoose schema: task, languages[], plannerOutput, coderOutput, reviewerOutput
- `backend/src/middleware/rateLimiter.js` — express-rate-limit 5 req/IP/24h
- `frontend/` — Angular 18, builds to `../backend/public/browser/` (angular.json sets output to `../backend/public/`, Angular 18 app builder appends `browser/` subfolder)
- `frontend/proxy.conf.json` — dev proxy: routes `/api` → `http://localhost:3000`

### Agent System Prompts
- **Planner:** "You are a software architect. Given a coding task and the selected technologies, produce a numbered step-by-step implementation plan. Be concise and technical."
- **Coder:** "You are a senior software developer. Given a coding task, selected technologies, and an implementation plan, write clean, well-structured code. Include comments where necessary."
- **Reviewer:** "You are a code reviewer. Given a coding task and the generated code, review it for bugs, security issues, best practices, and suggest improvements. Be specific and constructive."

### Build & Deploy
- **Build:** `cd frontend && npx ng build` → outputs to `backend/public/browser/` (Angular 18 adds `browser/` subfolder — Express serves `public/browser/`, not `public/`)
- **Dev:** run `cd backend && npm start` + `cd frontend && npx ng serve` simultaneously
- **Render deploy:** Root dir = repo root. Build: `cd frontend && npm install && npx ng build && cd ../backend && npm install`. Start: `node app.js` (backend dir). Env vars: `GEMINI_API_KEY`, `MONGODB_URI`, `PORT=10000`

### ⚠️ Gemini 2.0 Flash shut down (1 June 2026)
Google retired `gemini-2.0-flash` on 2026-06-01 — the live demo's Gemini calls will fail until the model is switched to a current Flash model (found 2026-10-08, not yet fixed or verified on the live site). Google's deprecations page (updated 2026-10-20): 2.5 Flash/Pro have no shutdown date but are limited to existing users; new projects are pointed to `gemini-3.8-flash` / `gemini-3.5-flash-lite`. Check the official page, not blogs, before choosing. Update 2026-11-16: Google now lists `gemini-2.5-flash` and `gemini-2.5-pro` for shutdown on 2026-12-01 — do not switch to 2.5.

### MongoDB: Working
MongoDB Atlas credentials confirmed working. Auth is resolved.

### Portfolio Card
Added to `projects.component.ts` — Live status, links to https://ai-dev-assistant.onrender.com and https://github.com/ahmkhan/ai-dev-assistant.

---

## Agentic AI Learning Progress
Topics covered so far:
- What is Agentic AI
- Claude Code
- CLAUDE.md and AGENTS.md files
- Skills, Sub Agents, Plugins, Hooks, MCP
- Building a portfolio website with Claude Code
- Iterative improvement — fixing real UX issues (forms, animations, favicons, SEO)
- Portfolio UI/UX audit — scoring, credibility review for LinkedIn/Upwork/Fiverr
- Creating a professional HTML/PDF resume with headless Chrome PDF generation
- Adding profile photo with CSS circular frame, glow border, and scroll animation
- Adding GitHub icon link to navbar and GitHub repo links on project cards
- **Building a full-stack multi-agent AI demo project** (AI Dev Assistant — MEAN stack + Gemini API)
- **Context management and doc hygiene** — context rot analysis (poisoning, distraction, confusion, clash), iterative cleanup of CLAUDE.md and MEMORY.md, .gitignore hygiene
- **RAG (Retrieval-Augmented Generation)** — learning in progress: embeddings, vector databases, chunking, Pinecone, RAG pipeline (ingest + query). Building a CV chatbot as portfolio project.
- **Skills, hooks, sub-agents setup** — created `context-rot-check` skill (generic, works across projects), fixed Ralph Loop stop hook error, installed jq
- **AI product strategy & market research** — what clients hire for in AI, marketplaces vs. services income, compliance basics, go-to-market and validation-first planning
- **Brand account setup & security** — platform naming rules (e.g. Facebook personal profiles need a real name; brands use Pages), authenticator-app 2FA + recovery codes, keeping brand accounts separate from personal ones
- **Multi-tenant RAG + agent tool use** — one vector namespace per tenant, chunking by headings, chat history for follow-ups; Gemini function calling (the model asks to run a tool, code validates and saves, errors go back to the model); GitHub organizations with enforced 2FA; git pre-commit hook to block `.env`
- **Custom-domain email & deliverability** — domain verification TXT, MX records, one SPF record only, DKIM selector, DMARC (`p=none` first); checking "Show original" in Gmail for SPF/DKIM/DMARC PASS
- **Product direction & go-to-market fit** — validation-first vs. self-serve; choosing inbound channels (website content, marketplaces, plugin directories, freelance platforms) that fit your own strengths; AI agents that draft marketing for human approval
- **Static marketing site + brand basics** — plain HTML/CSS site with light/dark mode, plain-language privacy policy and terms for a beta, security headers, sitemap; logo design as SVG (concepts → refinement → one-colour print version)

- **MCP + MCP Apps** — learning in progress (started 2026-12-15) by building the Everyday Toolkit MCP server (see below)

> This section will be updated as learning progresses.

## Everyday Toolkit MCP Project — IN PROGRESS (started 2026-12-15)
- **Location:** `D:\laptopData\ai claude\everyday-toolkit\`
- **Repo:** https://github.com/ahmkhan/everyday-toolkit (private while building; public at go-live)
- **What:** one remote MCP server with MCP Apps screens for everyday tasks, for users worldwide; grows module by module: Trip Ready → Food Label Checker → Money Helper. Free no-key data, no login, no database, no AI calls on the server.
- **Course:** 12 lessons. 1–2 MCP basics, 3–5 Trip Ready tools, 6 remote HTTP, 7–8 MCP Apps screen, 9 production basics, 10 deploy to Render + test in hosts, 11 try-it page + portfolio card, 12+ modules 2 and 3.
- **Teaching format:** Theory → Practical → Ahmer codes himself → Claude reviews → check questions (details in AGENTS.md).
- **Status:** repo created + cloned (Node v22). Lesson 1 given 2026-12-15 (practical: MCP Inspector + official "Everything" server); waiting for Ahmer's findings + answers, then Lesson 2 (first MCP server).
- **Portfolio card:** only once it is live (Lesson 11).

## Private product planning
This repo is public. Any private planning lives in `CLAUDE.local.md` (gitignored, loaded automatically) and local memory — never copy it into CLAUDE.md, AGENTS.md or other tracked files.

## RAG CV Chatbot Project — IN PROGRESS
- **Location:** `D:\laptopData\ai claude\rag-cv-chatbot\`
- **Repo:** https://github.com/ahmkhan/rag-cv-chatbot
- **Status:** Steps 3–5 done (2026-10-09) — ingest pipeline, grounded answers (gemini-3.6-flash + fallback), Express API (`POST /api/chat`, rate-limited, CORS allow-list), embeddable widget `backend/public/widget.js`
- **Step 6 done (2026-10-09):** API live at https://rag-cv-chatbot.onrender.com (Render free tier, auto-deploy from `main`, root dir `backend`). Chat bubble is LIVE on the portfolio.
- **Portfolio integration:** `src/index.html` has a loader script — on localhost it loads `http://localhost:3000/widget.js`; on the live site it loads `https://rag-cv-chatbot.onrender.com/widget.js`. `data-bottom="90"` keeps the bubble above the back-to-top button. Free tier sleeps when idle — first answer can take up to ~1 minute.
- **Teaching mode:** Ahmer does all steps manually, Claude reviews and guides
- **Stack:** Angular 18 + Node.js/Express + Gemini + Pinecone (all free tier)
- **Model update needed:** chat model must NOT be `gemini-2.0-flash` (shut down 2026-06-01); use a current Flash model. Embeddings: `gemini-embedding-001` with `outputDimensionality: 768` (Pinecone index is 768-dim). Use the `@google/genai` SDK.
