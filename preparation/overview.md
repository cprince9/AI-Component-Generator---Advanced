# Project Overview

**GenU** is a full-stack AI UI component generator web application. It lets users describe a UI component in plain English (like *"a modern pricing card with a dark mode toggle"*), choose a frontend framework, and immediately see both the generated code and a live interactive preview in their browser.

* **What problem it solves:** Writing responsive UI components from scratch takes time, and normal AI chatbots only give you raw text—you have to copy-paste the code into your own project just to see how it looks.
* **Who it is for:** Frontend developers, full-stack developers, students, and designers who want to quickly prototype UI components.
* **Primary value:** Instant code generation using Google Gemini, a built-in live preview (including React and Vue compilation right in the browser), an AI chat to refine the design step by step, and a personal library to save components.
* **Current stage:** Working MVP / Portfolio Project (runs locally with a React frontend and Node.js/Express backend; not yet hardened or deployed for large-scale public production).

---

## 1. Executive Summary

GenU is built to make UI prototyping fast and visual. Instead of switching back and forth between an AI chat window and a code editor, the user stays in one workspace. They type what they want, pick one of four supported stacks (**HTML + CSS**, **HTML + Tailwind CSS**, **React + Tailwind CSS**, or **Vue + Tailwind CSS**), and watch the code stream in real time into a Monaco code editor alongside a live iframe preview.

Under the hood, the frontend is a **React 18 + Vite** single-page application styled with **Tailwind CSS**. It talks directly to the **Google Gemini 2.5 Flash API** (`@google/generative-ai`) from the browser to stream generated code. For saving components and managing user accounts, it connects to a **Node.js + Express** backend (`server/server.js`) secured with **JWT (JSON Web Tokens)**.

One of the smartest engineering choices in the backend is the **Smart Database Auto-Fallback** (`server/utils/dbService.js`). When the server starts, it tries to connect to MongoDB. If MongoDB is not running locally (`ECONNREFUSED`), the server does not crash—it automatically switches to saving users and components in local JSON files (`server/data/users.json` and `server/data/components.json`).

The main limitations right now are:
1. The Gemini API key is stored and used in the frontend (`VITE_GEMINI_API_KEY`), which exposes it in the browser.
2. There are no automated tests, rate limiting, or production deployment configs (like Docker or CI/CD).
3. The backend URL (`http://localhost:5000`) is hardcoded in the frontend.

---

## 2. Problem Statement

* **The problem:** Building clean, responsive UI components (cards, navbars, forms, modals) involves a lot of repetitive HTML/CSS/JS work. Even when developers use AI tools like ChatGPT, they still have to copy the code, paste it into an editor or CodePen, fix missing imports, and manually test mobile vs. desktop views.
* **Why it matters:** Slow feedback loops break focus during prototyping and learning.
* **How users solve it without GenU:** They write components manually, copy templates from UI libraries, or paste AI-generated code into external sandboxes.
* **What friction GenU removes:** GenU combines prompt input, streaming code generation, a Monaco editor, a live multi-framework previewer, and an iterative "refine" chat in one place.
* **Assumptions about users:** Users have a basic understanding of web frameworks (HTML, React, or Vue) and, for local setup, have a Google Gemini API key.

---

## 3. Target Users and Use Cases

### Verified Use Cases (from the code)
* **Frontend / Full-Stack Developers:** Quickly generate starting code for cards, forms, or dashboards in React, Vue, or HTML/Tailwind, test responsiveness, and copy the code.
* **Iterative UI Prototyping:** Use the **AI Code Refiner** (`RefineChat.jsx`) to tweak colors, add dark mode, or adjust spacing without starting over.
* **Saving & Managing Snippets:** Register/log in and save favorite generated components to a personal dashboard (`Dashboard.jsx`) to view or copy later.

### Inferred Use Cases
* **Students & Learners:** Experimenting with how the same UI looks in plain CSS vs. Tailwind vs. React/Vue.
* **Hackathon Teams:** Rapidly building UI screens under time pressure.

*(Note: There are no admin or operational user roles in the current codebase; all users have the same standard role.)*

---

## 4. Core User Journey

Here is what happens when a user generates, refines, and saves a component:

```mermaid
sequenceDiagram
    participant User
    participant Frontend as React Frontend (Home.jsx)
    participant Gemini as Google Gemini 2.5 Flash API
    participant Preview as Preview Engine (previewBuilder.js)
    participant Backend as Express API (server.js)
    participant DB as MongoDB or Local JSON

    User->>Frontend: Enters prompt & selects framework
    Frontend->>Gemini: Streams prompt via generateContentStream()
    Gemini-->>Frontend: Returns code chunks in real time
    Frontend->>Preview: Converts code to standalone HTML
    Preview-->>User: Renders live UI inside sandboxed iframe
    User->>Frontend: Types refinement (e.g., "Make button green")
    Frontend->>Gemini: Sends current code + refinement request
    Gemini-->>Frontend: Streams updated code
    User->>Frontend: Clicks "Save to Library"
    Frontend->>Backend: POST /api/components (with JWT token)
    Backend->>DB: Saves component under user ID
    DB-->>Backend: Confirms save
    Backend-->>Frontend: Returns 201 Created
```

### Step-by-Step Breakdown
1. **Prompt & Stack Selection (`PromptForm.jsx`):** User types a description and picks a framework. If the prompt is empty or the API key is missing, a toast error is shown.
2. **AI Generation (`Home.jsx`):** The frontend calls `gemini-2.5-flash` using `generateContentStream()`. As chunks arrive, `extractCode()` strips markdown fences and updates the state live.
3. **Live Preview (`OutputDisplay.jsx` & `previewBuilder.js`):** The code is wrapped into a standalone HTML document and loaded into an `<iframe>`. For React, `@babel/standalone` compiles JSX in the browser. For Vue, Vue 3's browser build mounts the template.
4. **Refinement (`RefineChat.jsx`):** The user can type follow-up changes. The frontend sends both the *current code* and the *new request* to Gemini so it modifies the existing design instead of starting from scratch.
5. **Saving (`OutputDisplay.jsx` -> `componentRoutes.js`):** If logged in, the user can save the component. The backend verifies the JWT token (`protect` middleware) and stores the component in MongoDB or `server/data/components.json`.

---

## 5. Feature Breakdown

| Feature | Status | Where It Lives | Notes & Limitations |
| :--- | :--- | :--- | :--- |
| **Multi-Stack AI Generation** | Fully Implemented | `src/pages/Home.jsx`, `PromptForm.jsx` | Supports HTML+CSS, HTML+Tailwind, React+Tailwind, Vue+Tailwind. |
| **Universal Live Preview** | Fully Implemented | `src/utils/previewBuilder.js`, `OutputDisplay.jsx` | Compiles React JSX & Vue 3 in-browser via CDN scripts. Relies on internet access for CDNs. |
| **Responsive Viewport Toggle** | Fully Implemented | `src/components/OutputDisplay.jsx` | Switch between Mobile (375px), Tablet (768px), Desktop, and Fullscreen. |
| **AI Code Refiner (Copilot)** | Fully Implemented | `src/components/RefineChat.jsx`, `Home.jsx` | Keeps a timestamped list of refinements; sends full code each time. |
| **JWT Authentication** | Fully Implemented | `server/routes/authRoutes.js`, `AuthContext.jsx` | Register, Login, `/me` endpoint. Passwords hashed with `bcryptjs`. |
| **Personal Component Library** | Fully Implemented | `src/pages/Dashboard.jsx`, `componentRoutes.js` | View, preview, copy, and delete saved components. |
| **Smart DB Auto-Fallback** | Fully Implemented | `server/utils/dbService.js`, `server/server.js` | Switches to `server/data/*.json` if MongoDB is unavailable. |
| **Light & Dark Theme** | Fully Implemented | `Navbar.jsx`, `App.jsx`, `OutputDisplay.jsx` | Syncs with Monaco Editor (`light` vs `vs-dark`). |

---

## 6. Technology Stack

| Layer | Technology | Where It Is Used | Why It Fits | Trade-Offs |
| :--- | :--- | :--- | :--- | :--- |
| **Frontend** | React 18 + Vite | `src/` | Fast development server, component-based UI, large ecosystem. | Client-side only; no SSR/SEO (fine for a tool app). |
| **Styling** | Tailwind CSS | `src/`, `tailwind.config.js` | Rapid UI building and easy dark mode (`dark:` classes). | Long class strings in JSX. |
| **Code Editor** | Monaco Editor (`@monaco-editor/react`) | `OutputDisplay.jsx` | Same engine as VS Code; gives syntax highlighting and theme sync. | Heavy bundle size compared to a simple `<textarea>`. |
| **In-Browser Compiler** | `@babel/standalone` + CDN React/Vue | `src/utils/previewBuilder.js` | Lets React/Vue run inside an iframe without a backend build step. | Depends on external CDNs; complex npm imports won't work. |
| **AI Layer** | Google Gemini 2.5 Flash (`@google/generative-ai`) | `src/pages/Home.jsx` | Fast streaming responses and strong code generation. | Currently called from the frontend, exposing the API key. |
| **Backend** | Node.js + Express | `server/server.js` | Lightweight, same language (JavaScript) as frontend, quick to build REST APIs. | Single-threaded; not ideal for heavy CPU tasks (though this app is I/O bound). |
| **Database** | MongoDB (Mongoose) + JSON Fallback | `server/models/`, `server/utils/dbService.js` | Flexible document model fits JSON-like component data; fallback prevents local crashes. | JSON file fallback does not scale for concurrent users. |
| **Auth** | JWT (`jsonwebtoken`) + `bcryptjs` | `server/middleware/auth.js`, `authRoutes.js` | Stateless authentication; easy to use with React `localStorage`. | Tokens stored in `localStorage` are vulnerable to XSS; no refresh tokens. |

---

## 7. High-Level Architecture

```mermaid
flowchart LR
    User[User Browser] --> ReactApp[React + Vite Frontend]
    ReactApp -->|Streams Prompts| Gemini[Google Gemini 2.5 Flash API]
    ReactApp -->|Renders Code| Iframe[Sandboxed Iframe Preview]
    ReactApp -->|REST + JWT| Express[Express.js Server :5000]
    Express -->|Primary| Mongo[(MongoDB)]
    Express -->|Fallback| JSON[(Local JSON Files)]
```

* **Frontend (`src/`):** Handles UI, state, theme, calling Gemini, and rendering the live preview.
* **Backend (`server/`):** Handles user registration/login and CRUD operations for saved components.
* **External Services:** Google Gemini API (for AI) and public CDNs (Tailwind, Babel, React, Vue, FontAwesome) inside the preview iframe.

---

## 8. Module and Folder Map

| Path | Responsibility | Important Notes |
| :--- | :--- | :--- |
| `src/pages/Home.jsx` | Main generator page | Holds prompt state, calls Gemini API, manages refinements. |
| `src/utils/previewBuilder.js` | Live preview compiler | Converts HTML/React/Vue code into runnable iframe HTML. |
| `src/components/OutputDisplay.jsx` | Code & Preview viewer | Hosts Monaco Editor, viewport toggles, and Save button. |
| `src/components/RefineChat.jsx` | Iterative AI chat | Lets users request edits to the current component. |
| `src/pages/Dashboard.jsx` | Saved components library | Fetches, previews, copies, and deletes user's saved items. |
| `src/context/AuthContext.jsx` | Global auth state | Manages `user`, `token`, login/register/logout, and `localStorage`. |
| `server/server.js` | Express app entry point | Sets up CORS, JSON limit (10mb), routes, `/api/health`, and DB fallback. |
| `server/utils/dbService.js` | Database abstraction | Checks `mongoose.connection.readyState === 1`; routes to Mongo or JSON files. |
| `server/middleware/auth.js` | Route protection | Verifies `Bearer` JWT token and attaches `req.user`. |
| `server/routes/authRoutes.js` | Auth endpoints | `/register`, `/login`, `/me`. |
| `server/routes/componentRoutes.js` | Component CRUD | `GET`, `POST`, `PUT`, `DELETE` on `/api/components`. |

---

## 9. Data Model

```mermaid
erDiagram
    USER ||--o{ COMPONENT : owns
    USER {
        string _id
        string name
        string email
        string password
        date createdAt
    }
    COMPONENT {
        string _id
        string user
        string title
        string prompt
        string framework
        string code
        array refinements
        date createdAt
    }
```

* **User (`server/models/User.js`):** Stores `name`, unique lowercase `email`, and hashed `password` (`select: false` so it isn't returned by default).
* **Component (`server/models/Component.js`):** Belongs to a `User` (`user` ObjectId/string). Stores `title`, `prompt`, `framework`, `code`, and an array of `refinements` (`{ prompt, timestamp }`).
* **Ownership:** Every component route checks that `component.user` matches `req.user._id` before allowing read, update, or delete.

---

## 10. API and Interface Design

* **Auth Routes (`/api/auth`):**
  * `POST /register` — Creates user, returns user info + 30-day JWT.
  * `POST /login` — Verifies email/password, returns user info + JWT.
  * `GET /me` — Protected; returns current user.
* **Component Routes (`/api/components`) — All Protected:**
  * `GET /` — Returns all components for the logged-in user, sorted newest first.
  * `GET /:id` — Returns one component (checks ownership).
  * `POST /` — Saves a new component (`prompt` and `code` required).
  * `PUT /:id` — Updates a component (checks ownership).
  * `DELETE /:id` — Deletes a component (checks ownership).
* **Health Check:** `GET /api/health` — Returns server status and whether it is using `MongoDB` or `Local JSON File Database (Fallback Mode)`.
* **Conventions:** Standard HTTP status codes (`200`, `201`, `400`, `401`, `404`, `500`) and JSON `{ message: "..." }` errors. No API versioning or rate limiting yet.

---

## 11. Authentication and Authorization

* **Identity:** Established via email + password login or registration.
* **Passwords:** Hashed using `bcryptjs` (salt rounds: 10).
* **Tokens:** Signed with `jsonwebtoken` (`JWT_SECRET` env var, with a hardcoded fallback `'supersecretjwtkey_genu_2026'`), expiring in 30 days.
* **Frontend Storage:** Stored in `localStorage` (`genu_token`, `genu_user`).
* **Missing Safeguards:** Hardcoded JWT secret fallback is unsafe for production; `localStorage` is vulnerable to XSS; no refresh token rotation or account lockout.

---

## 12. Important Engineering Decisions

### 1. Database Abstraction with Auto-Fallback (`dbService.js`)
* **Decision:** Wrap all database calls in `dbService.js` so the app works with either MongoDB or local JSON files.
* **Why:** Makes local setup effortless—even if a reviewer or developer doesn't have MongoDB installed, the app still runs 100%.
* **Trade-off:** Dual code paths to maintain; JSON files are not safe for concurrent writes in production.
* **When to reconsider:** Immediately before deploying to production (use managed MongoDB Atlas only).

### 2. Calling Gemini Directly from the Frontend (`Home.jsx`)
* **Decision:** Use `@google/generative-ai` in the React app instead of proxying through Express.
* **Why:** Very fast to build and easy to stream chunks directly into React state.
* **Trade-off:** Exposes `VITE_GEMINI_API_KEY` in the browser network tab and client bundle.
* **When to reconsider:** Before any public launch—move AI calls to a backend `/api/generate` endpoint.

### 3. In-Browser Preview Compilation (`previewBuilder.js`)
* **Decision:** Use `@babel/standalone` and CDN scripts inside an `<iframe>` to render React and Vue.
* **Why:** Zero backend build step needed; instant feedback for the user.
* **Trade-off:** Only supports single-file components without complex npm dependencies (uses a Proxy fallback for missing icons).
* **When to reconsider:** If users need multi-file projects or real npm packages (would require WebContainers or a cloud sandbox).

### 4. Sending Full Code on Every Refinement (`Home.jsx`)
* **Decision:** Pass the entire current `code` + the new `refinementPrompt` to Gemini.
* **Why:** Simple and stateless; ensures Gemini has the exact latest code (including any manual edits the user made in Monaco).
* **Trade-off:** Higher token usage and cost as components grow larger.
* **When to reconsider:** If components become very large, switch to diff-based edits or chat-session history.

### 5. Stateless JWT in `localStorage` (`AuthContext.jsx`)
* **Decision:** Store JWT in `localStorage` and send via `Authorization: Bearer <token>`.
* **Why:** Standard, simple pattern for MERN SPAs.
* **Trade-off:** Vulnerable to XSS if any malicious script runs on the page.
* **When to reconsider:** In production, use `HttpOnly`, `Secure`, `SameSite` cookies.

---

## 13. Reliability and Failure Handling

* **Database Failure:** Handled gracefully at startup—falls back to JSON files.
* **Gemini API Failure:** Caught in `try/catch` in `Home.jsx`, logged to console, and shown to the user via `toast.error()`.
* **Preview Runtime Errors:** `previewBuilder.js` wraps React execution in a `try/catch` and renders a styled error box inside the iframe instead of crashing the whole app.
* **Missing Safeguards:** No automatic retries on Gemini API timeouts, no React Error Boundaries around the main app, and no file-locking on JSON writes.

---

## 14. Performance and Scalability

* **AI Latency:** Streaming (`generateContentStream`) makes the UI feel fast even when generation takes a few seconds.
* **Payload Size:** Express allows up to `10mb` JSON payloads (`server.js`), which is plenty for component code.
* **Bottlenecks:**
  * **JSON Fallback Mode:** Reading/writing the entire `components.json` file on every request will slow down and corrupt data under concurrent users.
  * **Dashboard Previews:** Rendering live iframes for many saved components at once can use significant browser memory.
  * **No Pagination:** `GET /api/components` returns all components at once.

---

## 15. Security and Privacy Review

* **Observed Issues:**
  1. **Exposed AI API Key:** `VITE_GEMINI_API_KEY` is bundled into the frontend. Anyone can inspect network requests and steal it.
  2. **Hardcoded JWT Fallback:** `'supersecretjwtkey_genu_2026'` in `auth.js` and `authRoutes.js` if `JWT_SECRET` is not set.
  3. **Open CORS:** `app.use(cors())` allows requests from any origin.
  4. **Hardcoded Localhost URLs:** `http://localhost:5000` is hardcoded in `AuthContext.jsx` and `Dashboard.jsx`.
  5. **Iframe Sandboxing:** The preview iframe executes AI-generated JavaScript; if not strictly sandboxed (`sandbox="allow-scripts"` without `allow-same-origin`), malicious code could access `localStorage` (where the JWT lives).
* **Recommendations:** Proxy Gemini calls through the backend, require `JWT_SECRET` in production, restrict CORS origins, add rate limiting (`express-rate-limit`), and enforce strict iframe `sandbox` attributes.

---

## 16. Testing and Quality Strategy

* **Current State:** There are **no automated tests** (no unit, integration, or end-to-end tests) in `package.json` or `server/package.json`. ESLint is configured for linting (`npm run lint`).
* **Recommended Testing Pyramid:**
  * **Unit Tests (Vitest / Jest):** Test `previewBuilder.js` (HTML/React/Vue string generation) and `dbService.js` (JSON fallback logic).
  * **Integration Tests (Supertest):** Test `/api/auth` and `/api/components` endpoints, including ownership checks (`401`/`404`).
  * **E2E Tests (Playwright):** Test the main flow: enter prompt -> mock Gemini response -> verify preview renders -> save to library.

---

## 17. Deployment and Operations

* **Local Development:** Run `npm run dev:all` (uses `concurrently` to start both Vite on `:5173` and Express on `:5000`).
* **Build:** `npm run build` builds the Vite frontend into `dist/`.
* **Missing for Production:** No `Dockerfile`, `docker-compose.yml`, CI/CD pipelines (`.github/workflows`), `.env.example`, structured logging (like Winston/Pino), or monitoring/alerting.

---

## 18. Current Strengths

1. **Zero-Friction Local Setup:** The MongoDB-to-JSON auto-fallback in `dbService.js` means the app works out of the box even without a database server.
2. **Real-Time Streaming UX:** Streaming Gemini responses directly into Monaco Editor and the live preview feels responsive and modern.
3. **Multi-Stack In-Browser Preview:** Supporting HTML, Tailwind, React JSX, and Vue 3 in `previewBuilder.js` without a backend compiler is a strong technical feature.
4. **Clean Separation of Concerns:** Backend routes, middleware, models, and database logic are cleanly separated.

---

## 19. Current Limitations and Technical Debt

| Priority | Limitation | Impact | Practical Improvement |
| :--- | :--- | :--- | :--- |
| **Critical** | Gemini API key exposed in frontend | Anyone can steal the key and rack up API bills | Move Gemini calls to a backend `/api/generate` route. |
| **Critical** | Hardcoded JWT secret fallback | Attackers could forge tokens if `.env` is missing | Fail startup in production if `JWT_SECRET` is missing. |
| **High** | Hardcoded `http://localhost:5000` URLs | App breaks if deployed to a real domain | Use `import.meta.env.VITE_API_URL`. |
| **High** | No automated tests | High risk of regressions when changing code | Add Vitest for `previewBuilder.js` and Supertest for API routes. |
| **Medium** | No pagination on `GET /api/components` | Dashboard slows down as users save more components | Add `limit` and `page` query parameters. |
| **Low** | `OutputDisplay.jsx` / `Home.jsx` size | Slightly harder to maintain as features grow | Extract Gemini API logic into a `src/services/aiService.js` file. |

---

## 20. Production Readiness Gap

To take GenU from an MVP to a production system, it needs:
* **Security:** Backend AI proxy, strict `JWT_SECRET`, `HttpOnly` cookies, rate limiting, and strict iframe sandboxing.
* **Reliability:** Managed MongoDB (Atlas), automated backups, API retry/timeout handling, and React Error Boundaries.
* **Operations:** `.env.example`, Dockerfiles, CI/CD (GitHub Actions for lint + test + build), and centralized logging/monitoring (e.g., Sentry).

---

## 21. Improvement Roadmap

* **Immediate (1–2 Weeks):**
  * Move `http://localhost:5000` to `VITE_API_URL` env variable (Low complexity).
  * Proxy Gemini API calls through Express `/api/generate` (Medium complexity).
  * Add `express-rate-limit` to auth and AI routes (Low complexity).
* **Near Term (1–2 Months):**
  * Add unit + integration tests (Vitest + Supertest) (Medium complexity).
  * Add pagination and search to `Dashboard.jsx` (Low complexity).
  * Add Docker + GitHub Actions CI pipeline (Medium complexity).
* **Medium Term (3–6 Months):**
  * Support multi-file components or export to CodeSandbox/GitHub Gist (High complexity).
  * Add team sharing / public component gallery (Medium complexity).

---

## 22. Metrics That Should Be Tracked

* **Product:** Components generated per user, refinement rate (how often users refine vs. regenerate), save-to-library rate.
* **Reliability:** Gemini API error rate, backend 5xx rate, preview iframe runtime error rate.
* **Performance:** Time to first token (streaming start), total generation time, `/api/components` response time.
* **Cost:** Gemini tokens used per generation/refinement.

---

## 23. Key Project Stories for Interviews

1. **Building the Zero-Downtime DB Fallback:** Explaining how `dbService.js` abstracts MongoDB vs. local JSON files so anyone cloning the repo can run it immediately, and why you'd remove the JSON fallback in production.
2. **In-Browser React & Vue Compilation:** Explaining how `previewBuilder.js` strips ES6 imports, injects `@babel/standalone`, and uses a JS `Proxy` for missing icon libraries so previews don't crash.
3. **Iterative AI Refinement vs. Regeneration:** Explaining why `RefineChat.jsx` sends the current code + new instruction to Gemini, and the trade-off of higher token usage vs. preserving user edits.
4. **Security Trade-off (Frontend AI Key):** Being honest that calling Gemini from `Home.jsx` was great for fast MVP streaming, and explaining exactly how to move it to Express for production.

---

## 24. Facts, Inferences, and Assumptions

### Verified from the Repository
* Frontend uses React 18, Vite, Tailwind CSS, Monaco Editor, and `@google/generative-ai` (`gemini-2.5-flash`).
* Backend uses Express, Mongoose, `bcryptjs`, and `jsonwebtoken`, with a local JSON fallback in `server/data/*.json`.
* No automated tests or Docker/CI files exist.

### Strongly Inferred
* The project was built as a full-stack portfolio/MVP project to demonstrate AI integration, live code previewing, and MERN stack skills.

### Assumptions Requiring Confirmation
* Whether the project owner has a `.env` file locally (not committed to git) with `VITE_GEMINI_API_KEY` and `JWT_SECRET`.
* Whether the project has ever been deployed to a live URL (no deployment config is in the repo).
