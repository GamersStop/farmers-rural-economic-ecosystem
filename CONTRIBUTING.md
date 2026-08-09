# Contributing to Farmers Rural Economic Ecosystem

First off, thank you for considering contributing to the **Farmers Rural Economic Ecosystem**! 🎉 

This project is an open-source, multi-tenant digital infrastructure engineered to empower small-scale farmers, eliminate middleman exploitation, monetize agricultural waste through a circular economy model, democratize heavy machinery access (Equipment-as-a-Service), and streamline regional logistics.

Every contribution—whether fixing bugs, improving documentation, adding new features, or optimizing mobile/web UI—helps build a fairer and more sustainable rural economy.

---

## 📋 Table of Contents

- [Code of Conduct](#-code-of-conduct)
- [Project Architecture Overview](#-project-architecture-overview)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Forking and Cloning](#forking-and-cloning)
- [Development Setup](#-development-setup)
  - [Backend Setup (Python + FastAPI)](#backend-setup-python--fastapi)
  - [Web Frontend Setup (React)](#web-frontend-setup-react)
  - [Mobile App Setup (React Native + Expo)](#mobile-app-setup-react-native--expo)
- [Coding Standards & Style Guide](#-coding-standards--style-guide)
  - [Python Formatting (Ruff)](#python-formatting-ruff)
  - [Web & Mobile Formatting (Prettier)](#web--mobile-formatting-prettier)
  - [Commit Message Conventions](#commit-message-conventions)
- [Development Workflow & Branching](#-development-workflow--branching)
- [Submitting a Pull Request (PR)](#-submitting-a-pull-request-pr)
- [Reporting Issues & Suggesting Features](#-reporting-issues--suggesting-features)
  - [Reporting Bugs](#reporting-bugs)
  - [Suggesting Features](#suggesting-features)
- [Security & Trust Architecture](#-security--trust-architecture)
- [Support & Community](#-support--community)

---

## 🤝 Code of Conduct

By participating in this project, you agree to foster an inclusive, respectful, and welcoming environment for everyone. Please treat all contributors with respect, engage in constructive feedback, and keep discussions focused on building value for rural communities.

---

## 🏗️ Project Architecture Overview

This repository is structured as a monorepo containing three core services:

```text
farmers-rural-economic-ecosystem/
├── backend/          # Python 3.11+ / FastAPI / SQLModel / PostgreSQL (Async REST API & Escrow logic)
├── web/              # React (Vite / Next.js) + Tailwind CSS (B2B, Logistics & Admin Dashboards)
├── mobile/           # React Native + Expo (Cross-platform app for Farmers, Transporters, & Buyers)
└── docs/             # PRD, Architecture Specs & Lifecycle Diagrams
```

---

## 🚀 Getting Started

### Prerequisites

Before setting up the project locally, ensure you have the following installed:

- **Git** (v2.30+)
- **Python** (v3.11 or higher)
- **Node.js** (v18 LTS or v20 LTS) & **npm** (v9+)
- **Docker** & **Docker Compose** (Optional, for running PostgreSQL locally)

### Forking and Cloning

1. Fork the repository on GitHub by clicking the **Fork** button.
2. Clone your fork locally:
   ```bash
   git clone https://github.com/YOUR-USERNAME/farmers-rural-economic-ecosystem.git
   cd farmers-rural-economic-ecosystem
   ```
3. Add the original repository as `upstream`:
   ```bash
   git remote add upstream https://github.com/GamersStop/farmers-rural-economic-ecosystem.git
   git fetch upstream
   ```

---

## 🛠️ Development Setup

### Backend Setup (Python + FastAPI)

1. Navigate to the root or `backend/` directory:
   ```bash
   cd backend
   ```
2. Create and activate a virtual environment:
   - **Linux / macOS:**
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```
   - **Windows (PowerShell):**
     ```powershell
     python -m venv .venv
     .\.venv\Scripts\Activate.ps1
     ```
3. Install dependencies in editable mode:
   ```bash
   pip install -e .
   ```
4. Configure environment variables:
   Copy `.env.example` (if present) or create a `.env` file with your local database URL and secrets.
5. Run the FastAPI development server:
   ```bash
   uvicorn main:app --reload --port 8000
   ```
   Interactive API documentation will be available at `http://localhost:8000/docs`.

### Web Frontend Setup (React)

1. Navigate to the `web/` directory:
   ```bash
   cd web
   ```
2. Install npm packages:
   ```bash
   npm install
   ```
3. Start the Vite/Next development server:
   ```bash
   npm run dev
   ```
   The web dashboard will be available at `http://localhost:5173` (or `http://localhost:3000`).

### Mobile App Setup (React Native + Expo)

1. Navigate to the `mobile/` directory:
   ```bash
   cd mobile
   ```
2. Install npm packages:
   ```bash
   npm install
   ```
3. Start Expo development server:
   ```bash
   npx expo start
   ```
4. Use the **Expo Go** app on iOS/Android or run on an emulator (`a` for Android, `i` for iOS).

---

## 📐 Coding Standards & Style Guide

To keep the codebase maintainable and clean across all modules, please adhere to our code quality tooling:

### Python Formatting (Ruff)

Backend code MUST adhere to `ruff.toml` specifications:
- Target version: **Python 3.11**
- Line length: **88 characters**
- Linter rules: `E` (errors), `F` (Pyflakes), `I` (isort imports), `N` (naming conventions), `W` (warnings)

Run linting and formatting before submitting:
```bash
# Check linting
ruff check .

# Auto-fix lint issues
ruff check --fix .

# Format code
ruff format .
```

### Web & Mobile Formatting (Prettier)

Frontend JavaScript / TypeScript / JSON / Markdown files MUST follow `.prettierrc`:
- Semi-colons: `true`
- Single quotes: `true`
- Tab width: `2`
- Print width: `80`

Run Prettier formatting:
```bash
npx prettier --write .
```

### Commit Message Conventions

We follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

- `feat:` A new feature for the user or platform.
- `fix:` A bug fix.
- `docs:` Documentation changes only.
- `style:` Formatting, missing semi-colons, no code change.
- `refactor:` Code restructuring without changing external functionality.
- `test:` Adding or updating unit/integration tests.
- `chore:` Updating dependencies, build scripts, or project configurations.

**Examples:**
- `feat(backend): add escrow payment calculation endpoint`
- `fix(mobile): resolve GPS tracking crash on emergency alert`
- `docs: update CONTRIBUTING.md setup guide`

---

## 🔄 Development Workflow & Branching

1. **Pull Latest Changes:**
   Always start by syncing your local `main` branch with `upstream`:
   ```bash
   git checkout main
   git pull upstream main
   ```

2. **Create a Feature Branch:**
   Name your branch descriptively based on the task:
   ```bash
   git checkout -b feature/live-video-verification
   # or
   git checkout -b fix/deducted-freight-escrow
   ```

3. **Develop & Test:**
   - Make your changes incrementally.
   - Ensure all linter rules pass (`ruff` for Python, `prettier` for JS/TS).
   - Write tests where applicable.

4. **Commit Your Changes:**
   ```bash
   git add .
   git commit -m "feat(backend): implement live video upload verification handler"
   ```

---

## 📥 Submitting a Pull Request (PR)

1. Push your feature branch to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```
2. Open a Pull Request against the `main` branch of `GamersStop/farmers-rural-economic-ecosystem`.
3. Fill out the PR template thoroughly:
   - **Summary:** Concise description of the changes.
   - **Related Issue:** Link the issue using `Closes #123` or `Fixes #456`.
   - **Type of Change:** Feature, Fix, Documentation, etc.
   - **Verification / Screenshots:** Attach screenshots or videos for UI updates, or sample API payloads for backend changes.
4. Respond promptly to code review comments and feedback from maintainers.

---

## 🐛 Reporting Issues & Suggesting Features

### Reporting Bugs

Before opening a bug report, search existing GitHub Issues to ensure it hasn't already been reported. If it's new:

1. Open a new issue using the **Bug Report** template.
2. Provide a clear, descriptive title.
3. Include:
   - Steps to reproduce the bug.
   - Expected vs. actual behavior.
   - Relevant error logs, terminal output, or screenshots.
   - Operating system, browser/device details, and environment versions.

### Suggesting Features

We welcome new feature ideas! When proposing an enhancement:

1. Open a new issue using the **Feature Request** template.
2. Explain the **use case** and which system actor (Farmer, Buyer, Transporter, Equipment Owner, Admin) benefits from it.
3. Describe your proposed implementation details or API workflow if applicable.

---

## 🔒 Security & Trust Architecture

This platform handles financial transactions (escrow calculations), sensitive GPS tracking, and safety escalations:

- **Never commit credentials:** Keep `.env` files, API keys, database credentials, and secret tokens out of version control. Ensure they are listed in `.gitignore`.
- **Escrow & Financial Safety:** Any changes to payment logic or freight deduction MUST include comprehensive unit tests.
- **Reporting Security Vulnerabilities:** Please do **NOT** open public issues for security exploits. Contact the maintainers directly or report via private security advisory.

---

## ☕ Support & Community

If you find this project valuable and wish to support its ongoing development:

- ☕ **Ko-fi:** [https://ko-fi.com/dreainno](https://ko-fi.com/dreainno)
- ❤️ **Patreon:** [https://www.patreon.com/cw/dreainno](https://www.patreon.com/cw/dreainno)

Thank you for contributing to the **Farmers Rural Economic Ecosystem**! 🌾🚀