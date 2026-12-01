# Three-Minute Project Introduction

## Why
When developers use normal AI chatbots like ChatGPT to generate UI components, they only get raw text. They still have to copy the code, paste it into a local project or an online sandbox, fix missing imports, and manually test how it looks on mobile versus desktop. That back-and-forth slows down prototyping. I built **GenU** to solve this by putting AI code generation, a live multi-framework preview, and a personal component library in one place.

## What
GenU is a full-stack AI UI component generator. A user types what they want in plain English—for example, *"a pricing card with a dark mode toggle"*—and picks one of four stacks: **HTML + CSS**, **HTML + Tailwind**, **React + Tailwind**, or **Vue + Tailwind**. As the AI generates the code, it streams live into a Monaco code editor on one side and renders a live, interactive preview on the other. Users can test mobile, tablet, and desktop screen sizes, use an **AI Code Refiner** chat to ask for quick tweaks without starting over, and save their favorite components to a personal dashboard.

## How
On the frontend, GenU is built with **React 18, Vite, and Tailwind CSS**, using the **Google Gemini 2.5 Flash API** for streaming code generation. One of the most interesting parts is the **Universal Live Preview Engine** (`previewBuilder.js`). Instead of needing a backend build server to preview React or Vue code, it strips out ES6 imports, loads `@babel/standalone` and framework CDNs inside an isolated `<iframe>`, and compiles the component right in the browser. It even uses a JavaScript `Proxy` fallback for missing icon libraries so the preview doesn't crash.

On the backend, I built a **Node.js and Express** REST API with **JWT authentication** and **MongoDB**. To make local development effortless, I added a **Smart Database Auto-Fallback** in `dbService.js`: if MongoDB isn't running locally, the server automatically switches to saving users and components in local JSON files instead of crashing.

## What Now
Right now, GenU is a working MVP. The biggest limitation is that the Gemini API key is currently used on the frontend for fast streaming, which wouldn't be safe for a public production launch. My next step would be moving the AI calls to a backend `/api/generate` endpoint, adding rate limiting, and writing automated tests with Vitest and Supertest.

I'd be happy to dive deeper into the in-browser preview engine, the database fallback pattern, or how I'd harden this for production.

---

## Thirty-Second Version
> **GenU** is a full-stack AI UI component generator built with React, Vite, Node.js, Express, and MongoDB. Users describe a UI component in plain English, pick HTML, Tailwind, React, or Vue, and watch Google Gemini 2.5 Flash stream the code into a Monaco editor alongside a live, responsive iframe preview. It compiles React and Vue directly in the browser using `@babel/standalone`, includes an iterative AI chat to refine designs, and lets users save components to a JWT-protected library—with an automatic local JSON database fallback if MongoDB is offline.

---

## Key Points to Remember
* **Problem:** Normal AI chats give text, not live visual previews.
* **4 Stacks:** HTML+CSS, HTML+Tailwind, React+Tailwind, Vue+Tailwind.
* **Live Preview Trick:** `@babel/standalone` + CDN scripts inside an `<iframe>` (no backend bundler needed).
* **AI Refiner:** Sends current code + new prompt so edits don't start from scratch.
* **Backend Resilience:** Express + JWT + MongoDB, with automatic fallback to `server/data/*.json`.
* **Honest Limitation:** Gemini API key is currently on the frontend; needs a backend proxy for production.
