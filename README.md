<div align="center">

<h1 style="font-family: 'Cooper Black', 'Arial Black', serif; font-size: 3.8rem; letter-spacing: 2px; color: #00ff99; margin-bottom: 2px; text-shadow: 0 0 25px rgba(0, 255, 153, 0.45);">
  ⚡ N.A.N.U ⚡
</h1>

<h3 style="font-family: 'Bookman Old Style', 'URW Bookman', 'Georgia', serif; font-weight: 500; color: #00d4ff; margin-top: 6px; letter-spacing: 0.8px;">
  ◈ <i>Intelligent Multi-Model AI Assistant &amp; Real-Time Reasoning Engine</i> ◈
</h3>

<br/>

[![JavaScript](https://img.shields.io/badge/FrontEnd-Vanilla_JS_%2B_Glassmorphism-00ff99?style=for-the-badge&logo=javascript&logoColor=0a0c10)](#)
[![Node.js](https://img.shields.io/badge/BackEnd-Node.js_%2B_Express-00d4ff?style=for-the-badge&logo=nodedotjs&logoColor=0a0c10)](https://nodejs.org/)
[![Multi-Model AI](https://img.shields.io/badge/AI-Groq_%7C_Gemini_%7C_Offline-ff007f?style=for-the-badge&logo=googlegemini&logoColor=ffffff)](#03-model-hierarchy--telemetry)
[![Security](https://img.shields.io/badge/Security-Helmet_%7C_Scrypt_%7C_CSP_%7C_XSS-00ff66?style=for-the-badge&logo=shield&logoColor=0a0c10)](#06-security--hardening-matrix)
[![Live Demo](https://img.shields.io/badge/Live-N.A.N.U_Assistant-ffb703?style=for-the-badge&logo=vercel&logoColor=0a0c10)](https://n-a-n-u.vercel.app)
[![Portfolio](https://img.shields.io/badge/Portfolio-Priyanshu_Pundir-a78bfa?style=for-the-badge&logo=googlechrome&logoColor=0a0c10)](https://priyanshu-pundir.vercel.app/)
[![License: MIT](https://img.shields.io/badge/License-MIT-38bdf8?style=for-the-badge&logo=open-source-initiative&logoColor=0a0c10)](LICENSE)

<br/>

<p align="center" style="font-family: 'Bookman Old Style', 'URW Bookman', serif; font-size: 1.05rem;">
  <b>✦ <a href="#01-system-overview">Overview</a> ✦</b> &nbsp;•&nbsp;
  <b>✦ <a href="#02-live-hud-preview">UI &amp; Screenshots</a> ✦</b> &nbsp;•&nbsp;
  <b>✦ <a href="#03-model-hierarchy--telemetry">Models &amp; Telemetry</a> ✦</b> &nbsp;•&nbsp;
  <b>✦ <a href="#04-multi-model-router--reasoning-engine">Router &amp; Reasoning</a> ✦</b> &nbsp;•&nbsp;
  <b>✦ <a href="#05-system-architecture">Architecture</a> ✦</b> &nbsp;•&nbsp;
  <b>✦ <a href="#06-security--hardening-matrix">Security Matrix</a> ✦</b> &nbsp;•&nbsp;
  <b>✦ <a href="#07-quick-start">Quick Start</a> ✦</b> &nbsp;•&nbsp;
  <b>✦ <a href="#08-rest-api-endpoints">API Endpoints</a> ✦</b> &nbsp;•&nbsp;
  <b>✦ <a href="#09-license">License</a> ✦</b>
</p>

---

</div>

<h2 id="01-system-overview" style="font-family: 'Bookman Old Style', 'URW Bookman', 'Georgia', serif; color: #00ff99;">🌌 01. System Overview</h2>

<p style="font-family: 'Bookman Old Style', 'URW Bookman', serif; font-size: 1.05rem; line-height: 1.7;">
<b>N.A.N.U</b> is a high-craft, full-stack <b>Intelligent Conversational AI Assistant</b> and <b>Real-Time Reasoning Engine</b> engineered with <b>Vanilla JavaScript</b>, <b>Node.js</b>, and <b>Express</b>. It unifies a cinematic 3D cybernetic companion opening with dynamic multi-model routing across <b>Groq Cloud (LPU Ultra-Fast Inference)</b>, <b>Google Gemini (Multimodal &amp; Flash Lite)</b>, and an instantaneous <b>0ms Local Offline Engine</b>.
</p>

```text
  ┌───────────────────────────┐      ┌───────────────────────────┐      ┌───────────────────────────┐
  │  🎙️ Speech, Files & Input │ ──❯  │ 🧠 Multi-Model AI Router  │ ──❯  │ ⚡ Streaming HUD Response │
  │  Web Speech + Vision OCR  │      │ Groq 120B → Gemini → Qwen │      │ Markdown + CoT Reasoning  │
  └───────────────────────────┘      └───────────────────────────┘      └───────────────────────────┘
```

> [!NOTE]
> **Dynamic Reasoning & Web Intelligence**: N.A.N.U features permanent background web search via DuckDuckGo, real-time voice speech-to-text dictation, multimodal file/image attachments, deep thinking step-by-step reasoning traces, and graceful zero-latency offline fallbacks.

---

<h2 id="02-live-hud-preview" style="font-family: 'Bookman Old Style', 'URW Bookman', 'Georgia', serif; color: #00ff99;">📸 02. Live HUD Preview &amp; Screenshots</h2>

<div align="center">

### ◈ 1. Main Workspace — Sleek Glassmorphic Interface &amp; Dynamic Model Selector
<kbd>
  <img src="screenshots/nanu_home_16x9.png" alt="N.A.N.U Main Workspace" width="90%" style="border-radius: 8px; border: 2px solid #00ff99; box-shadow: 0 0 30px rgba(0, 255, 153, 0.25);" />
</kbd>
<br/>
<sub style="font-family: 'Bookman Old Style', 'URW Bookman', serif;"><b>◈ Figure 1.0:</b> Central N.A.N.U conversational workspace featuring dark glassmorphic styling, live suggestion cards for 2026, dynamic model switcher dropdown, and unified input composer with voice dictation &amp; attachments.</sub>

<br/><br/>

### ◈ 2. Multi-Model Interaction — Deep Thinking Mode, Streaming &amp; Syntax Highlighting
<kbd>
  <img src="screenshots/nanu_interaction_16x9.png" alt="N.A.N.U Multi-Model Interaction" width="90%" style="border-radius: 8px; border: 2px solid #00d4ff; box-shadow: 0 0 30px rgba(0, 212, 255, 0.25);" />
</kbd>
<br/>
<sub style="font-family: 'Bookman Old Style', 'URW Bookman', serif;"><b>◈ Figure 1.1:</b> Real-time streaming conversation showing step-by-step <b>Deep Thinking</b> collapsible reasoning traces, code syntax highlighting with one-click copy, and synchronized status indicators.</sub>

<br/><br/>

### ◈ 3. Holographic Auth Portal — Scrypt Hashing, OTP Verification &amp; Profile Security
<kbd>
  <img src="screenshots/nanu_auth_16x9.png" alt="N.A.N.U Authentication Portal" width="90%" style="border-radius: 8px; border: 2px solid #a855f7; box-shadow: 0 0 30px rgba(168, 85, 247, 0.25);" />
</kbd>
<br/>
<sub style="font-family: 'Bookman Old Style', 'URW Bookman', serif;"><b>◈ Figure 1.2:</b> Secure user authentication and account dashboard with scrypt password hashing, timing-safe credential verification, OTP password reset flows, and fine-grained profile management.</sub>

<br/><br/>

### ◈ 4. Cybernetic Companion Avatar — 3D Holographic Parallax &amp; Web Audio Harmonics
<kbd>
  <img src="screenshots/nanu_companion.png" alt="N.A.N.U Holographic Cybernetic Companion" width="60%" style="border-radius: 8px; border: 2px solid #ff007f; box-shadow: 0 0 30px rgba(255, 0, 127, 0.25);" />
</kbd>
<br/>
<sub style="font-family: 'Bookman Old Style', 'URW Bookman', serif;"><b>◈ Figure 1.3:</b> Interactive cybernetic portal companion with cursor-following 3D tilt mechanics, multi-layer orbital rings, synthesized Web Audio chime, and smooth intro morph transition.</sub>

</div>

---

<h2 id="03-model-hierarchy--telemetry" style="font-family: 'Bookman Old Style', 'URW Bookman', 'Georgia', serif; color: #00ff99;">📊 03. Model Hierarchy &amp; Telemetry</h2>

### 🥧 Multi-Model Inference Architecture &amp; Task Coverage
```mermaid
pie title N.A.N.U AI Model Workload Distribution
    "N.A.N.U Ultra (120B CoT Complex Reasoning)" : 35
    "N.A.N.U Flash (Lightning Multimodal Everyday AI)" : 28
    "N.A.N.U Turbo (Groq 800+ tok/s Ultra-Fast Streamer)" : 20
    "N.A.N.U Pro (Gemini High-Context & Vision Analysis)" : 12
    "N.A.N.U Instant (Zero-Latency Local Engine)" : 5
```

### 🛰️ Subsystem Resource Allocation
```mermaid
pie title Application Subsystem Allocation
    "Frontend Glassmorphic HUD & Event Loop" : 36
    "Multi-Model Routing & Streaming Pipeline" : 28
    "Security Gateway (Helmet, CSP, Scrypt, XSS)" : 22
    "Web Speech & Multimodal Attachment Encoder" : 14
```

### 🧠 Model Tiering Matrix (Ranked by Thinking Ability &amp; Speed)

| Model Name | Internal Identifier | Provider Engine | Key Strengths &amp; Capabilities | Typical Latency |
| :--- | :--- | :--- | :--- | :---: |
| 🧠 **N.A.N.U Ultra** | `groq/openai/gpt-oss-120b` | Groq LPU Cloud | 120B parameter Chain-of-Thought reasoning, complex mathematics &amp; architecture design | ~550 ms |
| 🔮 **N.A.N.U Pro** | `gemini-flash-latest` | Google AI Studio | Deep multimodal document comprehension, high-context recall &amp; nuanced answers | ~620 ms |
| ⚡ **N.A.N.U Flash** | `gemini-flash-lite-latest` | Google AI Studio | Balanced everyday AI, rapid coding assistance, web search analysis (*Default recommended*) | ~380 ms |
| 🚀 **N.A.N.U Turbo** | `groq/qwen/qwen3.8-27b` | Groq LPU Cloud | Ultra-fast token streaming (800+ tokens/sec) for instant answers and quick translations | ~290 ms |
| 💻 **N.A.N.U Instant** | `nanu-smart` | Local Node Engine | 100% offline, zero-latency instant local rule &amp; algorithmic calculation engine | **0 ms** |

---

<h2 id="04-multi-model-router--reasoning-engine" style="font-family: 'Bookman Old Style', 'URW Bookman', 'Georgia', serif; color: #00ff99;">⚡ 04. Multi-Model Router &amp; Reasoning Logic</h2>

<p style="font-family: 'Bookman Old Style', 'URW Bookman', serif; font-size: 1.02rem;">
Every query submitted to N.A.N.U is enriched through intelligent pre-processing before streaming the response to the user interface:
</p>

| Capability | Trigger &amp; Validation | Processing Engine | Workspace Output |
| :--- | :--- | :--- | :--- |
| **Model Switcher** | Dynamic dropdown select | `index.js` multi-provider routing matrix | Instant switch between 120B, Gemini, Qwen &amp; Local |
| **Deep Thinking** | Toggle button in composer | Chain-of-Thought (CoT) system prompt injection | Collapsible step-by-step reasoning trace box |
| **Voice Dictation** | Microphone button | HTML5 `webkitSpeechRecognition` / Web Speech API | Real-time speech-to-text transcript in search bar |
| **File &amp; Vision Ingest** | Paperclip attachment | Base64 multimodal token encoder | Inline file chips with full multimodal analysis |
| **Live Web Search** | Permanent background check | DuckDuckGo Instant Answers + Wikipedia REST API | Live grounded facts with pulse thinking indicator |
| **Offline Resilience** | Network disconnection | Auto-fallback to `N.A.N.U Instant` | Instant calculations, system checks &amp; local help |

> [!TIP]
> **Pro Tip**: When offline, typing in the search bar uses the local engine. When your connection restores, submitting a web query automatically upgrades the active session back to **⚡ N.A.N.U Flash** seamlessly!

---

<h2 id="05-system-architecture" style="font-family: 'Bookman Old Style', 'URW Bookman', 'Georgia', serif; color: #00ff99;">🧬 05. System Architecture</h2>

```mermaid
flowchart TD
    subgraph Client ["FRONTEND : VANILLA JS + GLASSMORPHISM (PORT 3000)"]
        UI["index.html (Responsive Desktop & Mobile HUD)"] --> COMP["IntroPortal & 3D Tilt Companion"]
        UI --> INPUT["Search Composer • Voice Dictation • File Ingest"]
        UI --> SELECT["Model Selector (Ultra / Pro / Flash / Turbo / Instant)"]
        UI --> CHAT["ChatArea • Streaming Bubble • Code Block Copy"]
        UI --> AUTH_UI["auth.html (Holographic Modal & Profile)"]
    end

    subgraph Security ["BACKEND SECURITY GATEWAY : EXPRESS"]
        GW["Helmet Security Headers • Strict CORS • Rate Limiting"] --> PATH["Path Traversal & Sensitive File Exposure Shield"]
        PATH --> XSS["DOMPurify & Input Sanitization Engine"]
        XSS --> AUTH_BACK["Scrypt Password Hasher & Timing-Safe Validator"]
    end

    subgraph AI_Engine ["MULTI-MODEL ROUTER & REASONING PIPELINE"]
        ROUTER["/api/chat Dynamic Model Router"] --> GROQ["Groq LPU Cloud (GPT-OSS-120B / Qwen 27B)"]
        ROUTER --> GEMINI["Google Gemini API (Flash & Flash Lite)"]
        ROUTER --> LOCAL["Local Offline Smart Engine (0ms Fallback)"]
        ROUTER --> WEB["DuckDuckGo & Wikipedia Live Web Search"]
    end

    Client -->|"/api/* JSON REST & Streaming"| Security
    Security --> AI_Engine

    style Client fill:#0a0c10,stroke:#00ff99,stroke-width:2px,color:#00ff99
    style Security fill:#0a0c10,stroke:#00d4ff,stroke-width:2px,color:#00d4ff
    style AI_Engine fill:#0a0c10,stroke:#ff007f,stroke-width:2px,color:#ff007f
```

---

<h2 id="06-security--hardening-matrix" style="font-family: 'Bookman Old Style', 'URW Bookman', 'Georgia', serif; color: #00ff99;">🛡️ 06. Security &amp; Hardening Matrix</h2>

<details open>
<summary><b>🔒 Authentication, Cryptography &amp; Route Guarding (<code>index.js</code> · <code>auth.js</code>)</b></summary>

| Vector | Protection Applied | Enforcement |
| :--- | :--- | :--- |
| **Password Hashing** | Node.js native `crypto.scrypt` with 16-byte random salts, timing-safe equality checks | `/api/auth/register`, `/api/auth/login` |
| **Session Security** | Signed HTTP cookies / Bearer tokens with strict credential binding | `authenticateToken` middleware |
| **Admin Route Protection** | Strict admin authorization check + forbidden status on non-admin accounts | `/api/admin/*` |
| **PII &amp; Key Masking** | Passwords and API keys automatically stripped from console logs | Production logging filter |
| **Path Traversal Shield** | Regex blacklist blocking `../`, `.env*`, `.git*`, `users.json`, `package.json` | Sensitive patterns guard |

</details>

<details open>
<summary><b>🧱 Network, Headers, XSS &amp; Rate Limiting (<code>index.js</code> · <code>vercel.json</code>)</b></summary>

- **Content Security Policy (CSP):** Strict CSP enforcing `default-src 'self'`, `media-src 'self' data: blob:`, `connect-src` allowlist for Google, Groq, and DuckDuckGo, and `frame-ancestors 'none'` to block clickjacking.
- **XSS &amp; HTML Sanitization:** Frontend output sanitized with `DOMPurify` before insertion; backticks and markdown code blocks parsed safely with Highlight.js.
- **Rate Limiting:** Adaptive in-memory rate limiter on `/api/chat` and `/api/auth/*` to prevent brute force and denial of service.
- **CORS Hardening:** Explicit origin allowlist (localhost, 127.0.0.1, production domain) with credentials support.
- **Zero Vulnerabilities:** Clean security audit across all production dependencies (`0 vulnerabilities` on `npm audit`).

</details>

---

<h2 id="07-quick-start" style="font-family: 'Bookman Old Style', 'URW Bookman', 'Georgia', serif; color: #00ff99;">🚀 07. Quick Start</h2>

### 📋 Prerequisites
- **Node.js `v18+`** (v20 or v22 recommended)
- **npm** (bundled with Node.js)
- At least one free API key:
  - [Google AI Studio Key](https://aistudio.google.com/) (`GEMINI_API_KEY`)
  - [Groq Cloud Key](https://console.groq.com/) (`GROQ_API_KEY`)

```bash
# 1. Clone the repository
git clone https://github.com/PriyanshuPundir01/N.A.N.U.git
cd N.A.N.U

# 2. Install dependencies
npm install

# 3. Configure environment variables (copy example and paste your API keys)
cp .env.example .env

# 4. Start the live server
npm start
```

### 🌐 Local Access &amp; Development
- **Application URL:** `http://localhost:3000`
- **Auth Portal:** `http://localhost:3000/auth.html`
- **Health Check:** `http://localhost:3000/api/health`

---

<h2 id="08-rest-api-endpoints" style="font-family: 'Bookman Old Style', 'URW Bookman', 'Georgia', serif; color: #00ff99;">🔌 08. REST API Endpoints</h2>

<details open>
<summary><b>📡 Chat, AI Models, Authentication &amp; System Routes</b></summary>

| Method &amp; Endpoint | Access | Purpose |
| :--- | :--- | :--- |
| `POST /api/chat` | Public / Session | Streaming multi-model chat completions with optional deep thinking |
| `GET /api/models` | Public | Returns available AI models, latency tiers &amp; online status |
| `POST /api/auth/register` | Public (`authLimiter`) | Secure account registration with scrypt hashed passwords |
| `POST /api/auth/login` | Public (`authLimiter`) | Authenticates user credentials with timing-safe verification |
| `GET /api/auth/profile` | Authenticated | Retrieves current user profile, email &amp; role details |
| `POST /api/auth/update-name` | Authenticated | Updates display name with real-time UI synchronization |
| `POST /api/auth/send-otp` | Public | Dispatches OTP verification code for password reset |
| `POST /api/auth/reset-password` | Public | Resets user password upon successful OTP verification |
| `GET /api/health` | Public | Returns server status, uptime &amp; system health |

</details>

---

<h2 id="09-license" style="font-family: 'Bookman Old Style', 'URW Bookman', 'Georgia', serif; color: #00ff99;">📜 09. License</h2>

Distributed under the **[MIT License](LICENSE)**.

<div align="center">

---

⭐ **Star this repository if you find N.A.N.U helpful!** ⭐

<p style="font-family: 'Bookman Old Style', 'URW Bookman', serif; color: #64748b; margin-top: 8px;">
  Crafted with ⚡ by <b><a href="https://priyanshu-pundir.vercel.app/" style="color: #00ff99; text-decoration: none;">Priyanshu Pundir</a></b>
</p>

</div>
