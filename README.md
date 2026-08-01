# 🌟 Lumina HR

**The next-generation AI-first HR platform for modern workplaces.**

Lumina HR is a cutting-edge web application built on the [Internet Computer](https://internetcomputer.org/) blockchain, designed to bring intelligence, warmth, and clarity to employee self-service. With AI-powered assistance woven throughout, Lumina transforms HR from a burden into a delightful experience.

> *Intelligent HR that feels human. Built for every employee.*

---

## ✨ Key Features

### 👤 Smart Employee Directory
- **Searchable profiles** with real-time colleague discovery
- **AI-powered summaries** that capture the essence of each team member
- **Profile enrichment** — track skills, bio, tenure, and team affiliation
- **One-click profile updates** for your own information

### 📅 Intelligent Leave Management
- **Self-service time off requests** with instant balance visibility
- **Multi-category tracking** — vacation, sick leave, personal time
- **AI-assisted leave planning** to help draft requests
- **Real-time balance updates** across all leave types

### 📢 Company-Wide Announcements
- **Rich-text editor** with full formatting support
- **AI drafting assistant** to help compose messages
- **Category-based organization** (company, department, team, policy, event)
- **Read receipts** and engagement tracking

### 🤖 AI Assistant
- **Ask anything** — get instant answers to HR questions
- **Profile summarization** powered by live OpenAI integration
- **Announcement drafting** with tone customization
- **Secure API key management** — per-user OpenAI configuration

### 🔐 Enterprise Security
- **Internet Identity authentication** for single sign-on
- **Role-based access control** (RBAC) backed by Caffeine framework
- **On-chain data storage** with cryptographic integrity
- **Zero-knowledge proof support** for sensitive operations

---

## 🏗️ Architecture

- **Language(s):** TypeScript (frontend), Motoko (backend)
- **Framework / runtime:** React 19 with TanStack Router; Internet Computer (ICP) canister runtime
- **Build & package management:** pnpm (monorepo), Vite (frontend), mops (Motoko)
- **UI Components:** Radix UI, TailwindCSS (OKLCH tokens)
- **State & Data:** Zustand (client), TanStack Query (server), Motoko Maps (backend)
- **AI & LLM:** OpenAI GPT-4 integration with streaming
- **Backend Framework:** Caffeine AI infrastructure

---

## 🎨 Design System

Lumina follows a **warm editorial** design philosophy:

- **Color Palette:** Warm cream backgrounds, warm ink text, **terracotta-coral accent**
- **Typography:** Fraunces serif (headings), General Sans (body), Geist Mono (code)
- **Elevation:** Soft layered shadows with intentional depth
- **Motion:** Fade-in, slide-in, sparkle-pulse for AI affordances

Full design specifications in [`DESIGN.md`](./DESIGN.md).

---

## 🚀 Quick Start

### Prerequisites
- Node.js ≥16.0.0
- pnpm ≥7.0.0 (`npm install -g pnpm`)
- Motoko toolchain (via `mops`)

### Installation

```bash
git clone https://github.com/ashokaurovindomohanty-hub/lumina-hr.git
cd lumina-hr
pnpm install --prefer-offline
```

### Start Frontend (Dev)

```bash
cd src/frontend
pnpm dev          # http://localhost:5173
```

### Build Backend

```bash
cd src/backend
mops check --fix
mops build
```

### Generate Bindings

```bash
pnpm bindgen      # From root
```

---

## 📂 Project Structure

```
lumina-hr/
├── src/
│   ├── backend/           Motoko canister
│   │   ├── main.mo
│   │   ├── lib/           Business logic
│   │   ├── types/         Type definitions
│   │   ├── mixins/        API surfaces
│   │   └── dist/          Compiled WASM
│   └── frontend/          React + TypeScript
│       ├── src/
│       │   ├── components/
│       │   ├── routes/
│       │   ├── hooks/
│       │   └── lib/
│       └── dist/          Build output
├── DESIGN.md              Design system
├── API.md                 Backend reference
├── CONTRIBUTING.md        Contribution guide
└── README.md              This file
```

---

## 📖 Documentation

- [`DESIGN.md`](./DESIGN.md) — Design system, tokens, components
- [`API.md`](./API.md) — Backend API reference (20+ endpoints)
- [`CONTRIBUTING.md`](./CONTRIBUTING.md) — How to contribute
- [`docs/GETTING_STARTED.md`](./docs/GETTING_STARTED.md) — Detailed setup guide

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Commit with clear messages
4. Run tests (`pnpm test`)
5. Push and open a PR

See [`CONTRIBUTING.md`](./CONTRIBUTING.md) for details.

---

## 📄 License

MIT License — see [`LICENSE`](./LICENSE) for details.

---

## 📞 Support

- **Issues:** [GitHub Issues](https://github.com/ashokaurovindomohanty-hub/lumina-hr/issues)
- **Discussions:** [GitHub Discussions](https://github.com/ashokaurovindomohanty-hub/lumina-hr/discussions)

---

**Made with ❤️ for modern HR teams.**