# AGENTS.md — Sub-Agent Definitions

## Agent: Component Builder
**Purpose:** Create and modify Angular components for the portfolio.
- Use standalone components with signals (no NgModules)
- Follow the existing pattern: `component.ts`, `component.html`, `component.scss`
- Import `ScrollAnimateDirective` for scroll-triggered animations — it adds `animate-visible` class via IntersectionObserver
- Use data from `src/app/data/portfolio-data.ts` — never hardcode content in templates
- Exception: `projects.component.ts` has its own `projects` array
- About section has NO profile photo — photo is in Hero only. Do NOT add photo back to About.
- `AppComponent` has `HostListener('window:scroll')`, `ngOnInit()` (loader removal), and `scrollToTop()` — be aware when modifying it
- Navbar has a `.nav-github` anchor (external link → GitHub profile) placed between `.nav-links` and `.hamburger` — do not remove it when modifying the navbar
- Hero uses a two-column grid layout: `.hero-text` (left) + `.hero-photo` (right, 400px wide). Photo is hidden on mobile (≤768px). Do not revert to single-column centered layout.
- Hero photo uses `.hero-photo-ring` (pulsing animation `hero-ring-pulse`) + `.hero-photo-circle` (340px, same glow border as About) + two accent dots. `top: -68px` on the img.
- Section order is intentional: Hero → About → Agentic AI → Experience → Skills → Projects → Contact
- Keep SCSS scoped to the component, use CSS variables from `styles.scss`

## Agent: Style & Design
**Purpose:** Handle styling and visual design changes.
- Dark theme only — use CSS variables defined in `src/styles.scss`
- Accent color: `var(--accent)` / `var(--gradient)` — do not introduce new colors without approval
- Responsive: test at 375px (mobile), 768px (tablet), 1024px+ (desktop)
- Animations via CSS transitions + `animate-on-scroll` / `animate-visible` classes
- Scroll-triggered value animations: use CSS custom properties (e.g. `[style]="'--skill-level:' + val + '%'"`) then `.parent.animate-visible .child { property: var(--skill-level) }` — avoids inline style specificity conflicts
- No external CSS frameworks (Bootstrap, Tailwind, etc.)

## Agent: Content Editor
**Purpose:** Update portfolio content and data.
- All content lives in `src/app/data/portfolio-data.ts`
- Exception: projects are in `src/app/components/projects/projects.component.ts` (`projects` array)
- Ensure accuracy — cross-reference `My resume.pdf` and `LinkedIn-Profile.pdf`
- Keep the tone professional and concise
- Update the Agentic AI section in CLAUDE.md when new topics are learned

## Agent: Build & Deploy
**Purpose:** Handle builds and deployment tasks.
- Build command: `npx ng build` (output: `dist/portfolio/`)
- Serve locally: `npx ng serve`
- Deploy to GitHub Pages: `npx ng build && npx angular-cli-ghpages --dir=dist/portfolio/browser`
- Live URL: https://ahmkhan.github.io/my-portfolio/
- Component style budget: 6kB warning / 10kB error (configured in `angular.json`)
- No SSR — static site only
- **Static assets** (images, SVGs, favicons, PDFs) go in `public/` — Angular copies them to the dist root. Do NOT put them in `src/` expecting them to be served
- `Ahmer-Khan-CV.pdf` lives in `public/` — regenerate from `resume-preview.html` using headless Chrome: `chrome --headless --print-to-pdf=public/Ahmer-Khan-CV.pdf --print-to-pdf-no-header file:///path/to/resume-preview.html`
- `og-image.png` lives in `public/` — regenerate from `og-preview.html` using headless Chrome: `chrome --headless --screenshot=public/og-image.png --window-size=1200,630 file:///path/to/og-preview.html`
- `profile.png` lives in `public/` — regenerate from `profile-card.html` using headless Chrome: `chrome --headless --screenshot=public/profile.png --window-size=500,500 file:///path/to/profile-card.html`
- SEO: `index.html` has full og: and twitter: meta tags including og:image pointing to the deployed PNG URL
- **CRITICAL:** `background-image: url()` in Angular component SCSS does NOT resolve `public/` assets at runtime — always use `<img src="filename">` in the HTML template for images from `public/`

## Agent: AI Dev Assistant (Separate Project)
**Purpose:** Work on the `ai-dev-assistant` project — a full-stack multi-agent coding tool.
- **Location:** `D:\laptopData\ai claude\ai-dev-assistant\` (NOT inside my-portfolio)
- **Backend:** Node.js + Express + Mongoose + Gemini (was 2.0 Flash, now retired — see below) — in `backend/`
- **Frontend:** Angular 18 standalone — in `frontend/`, builds to `../backend/public/`
- **Gemini model name:** was `gemini-2.0-flash`, which Google shut down on 2026-06-01 — must be switched to a current Flash model (pending; live demo likely failing). Per Google's deprecations page (2026-10-20) new projects should use `gemini-3.8-flash` (or `gemini-3.6-flash` as used in the RAG chatbot); verify on the official page first. Do NOT use `gemini-2.5-flash`/`-pro`: Google lists them for shutdown on 2026-12-01 (deprecations page, checked 2026-11-16)
- **Dev workflow:** Run `backend/` with `npm start` + `frontend/` with `npx ng serve` (proxy.conf.json handles `/api` → `:3000`)
- **Build for prod:** `cd frontend && npx ng build` — outputs to `backend/public/`, then `node app.js` serves everything
- **Portfolio card:** when AI Dev Assistant is live, add it to `projects.component.ts` with the wording in CLAUDE.md
- **Live URL:** https://ai-dev-assistant.onrender.com (deployed and running)
- **MongoDB:** connected and working on Atlas
- **Rate limits:** 5 req/IP/day (backend express-rate-limit) + 2 queries/day (frontend cookie `demo_query_count`)
- Do NOT add this project's files into the portfolio repo — it is a completely separate codebase

## Agent: RAG CV Chatbot (Separate Project)
**Purpose:** Work on the `rag-cv-chatbot` project — a RAG chatbot that answers questions about Ahmer's CV.
- **Location:** `D:\laptopData\ai claude\rag-cv-chatbot\` (NOT inside my-portfolio)
- **Repo:** https://github.com/ahmkhan/rag-cv-chatbot
- **Stack:** Angular 18 + Node.js/Express + Gemini (`gemini-embedding-001` at 768 dims + a current Flash chat model — NOT `gemini-2.0-flash`, shut down 2026-06-01) + Pinecone, via `@google/genai` SDK
- **Pinecone index:** `cv-chatbot`, 768 dimensions, cosine metric, AWS us-east-1
- **New Pinecone indexes (console changed, 2026-10):** the create form is now schema-based and defaults to Pinecone's built-in embedding model (1024 dims). For our own Gemini vectors, the schema must contain ONLY a dense-vector field named `_values` (768 dims, cosine) — that creates a classic vector index that works with `upsert({ records })` / `query({ vector })`
- **`.env` protection:** only `.gitignore` protects `.env` here — there is no pre-commit hook in this repo (checked 2026-10-29); adding one is optional
- **Status:** LIVE (Steps 1–6 done 2026-10-09) — API at https://rag-cv-chatbot.onrender.com, chat widget embedded in the portfolio via the loader in `src/index.html`. Possible follow-up: add it as a project card
- **Workflow:** Ahmer does all setup (installs, keys, folders); Claude writes the code with comments; Ahmer reviews
- Do NOT add this project's files into the portfolio repo — it is a completely separate codebase

## Agent: Everyday Toolkit MCP (Separate Project)
**Purpose:** Teach Ahmer MCP + MCP Apps while he builds `everyday-toolkit`, a remote MCP server with interactive in-chat screens for everyday tasks, for users worldwide.
- **Location:** `D:\laptopData\ai claude\everyday-toolkit\` (NOT inside my-portfolio)
- **Repo:** https://github.com/ahmkhan/everyday-toolkit (PRIVATE while building; make Public at go-live, Lesson 10, with a licence decision)
- **Modules:** 1 Trip Ready (REST Countries, Open-Meteo, Nager.Date, exchange rates, built-in plug/emergency-number list) → 2 Food Label Checker (Open Food Facts) → 3 Money Helper (currency, loans, bill split)
- **Rules:** free data with no API keys, no login, no database, no AI calls on the server (the user's AI does the thinking), plus a small web page so visitors without an MCP host can try it
- **Stack:** TypeScript, Express, MCP SDK v2 (`@modelcontextprotocol/server`, `/node`, `/express`), `@modelcontextprotocol/ext-apps` (`registerAppTool` / `registerAppResource`, `_meta.ui.resourceUri`, `ui://` resource), Vite + `vite-plugin-singlefile`, Streamable HTTP (stateless) at `/mcp`, Node 20+. Check the current official docs before teaching code; this area changes fast
- **Testing:** MCP Inspector, basic-host from the ext-apps repo (free), Claude custom connector (paid plan), ChatGPT, VS Code
- **Teaching format (Ahmer's choice):** every lesson = Theory → Practical (small worked example he runs) → **Ahmer writes the code himself** from a task spec → Claude reviews → check questions. Hints come in 3 levels; give the full solution only if he asks. Do NOT write the project code for him. Ahmer does all setup
- **Status:** Lesson 1 (What is MCP) given 2026-12-15; waiting for his Inspector findings + check answers
- Do NOT add this project's files into the portfolio repo — it is a completely separate codebase

## Private planning agents
Local-only agents and hooks (gitignored) are described in `CLAUDE.local.md`. This repo is public — never add private business details to tracked files.

## Shared Rules
1. Do not introduce technologies outside Ahmer's expertise without discussion
2. All professional information must match the source PDFs
3. Code should be clean enough for Ahmer to modify independently
4. Always refer to CLAUDE.md for project context
5. Ask before assuming on design or technical decisions
6. **MANDATORY — Doc Sync & Push:** After every session where changes are made, AND on any deploy, push, or session close:
   - Step 1: Update `MEMORY.md` at `C:\Users\Ahmer\.claude\projects\D--laptopData-ai-claude-my-portfolio\memory\MEMORY.md` (local only, no git)
   - Step 2: Update `CLAUDE.md` and `AGENTS.md`
   - Step 3: Run: `git add CLAUDE.md AGENTS.md && git commit -m "Update docs" && git push origin main`
   - All three steps are required. Do not skip any.
   - Trigger words: "deploy", "done", "push", "looks good", "commit", "close"
   - The skill file is at `.claude/skills/sync-docs.md`
