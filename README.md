# Awesome-Corporate-Microlearning

## Top Corporate Microlearning Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Bite-Sized Lessons, Spaced Repetition & Self-Hosted Learning Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Corporate Microlearning**. These tools help organizations deliver short, focused training bursts that fit into the flow of work—covering everything from mobile-first micro-lesson apps and AI-generated content platforms to open-source spaced repetition systems that drive long-term retention.

**Examples** include EdApp, Axonify, Qstream, 7taps, OttoLearn, and LearnHouse (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted microlearning, open-source spaced repetition, and community-driven training platforms—ideal for L&D teams seeking data sovereignty, avoiding per-learner SaaS fees, and maintaining full control over content and learner data. The open-source landscape is genuinely functional but fragmented: **LearnHouse** provides a full open-source learning platform with AI and code execution , **open-cognition** delivers AI-powered spaced repetition with local-first data , and **GoCard** offers a Git-friendly terminal-based SRS .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[EdApp](https://www.edapp.com/)** (SafetyCulture Training) | Mobile-first microlearning with drag-and-drop creator, positioned for SMBs and rapid mobile lesson deployment. | **$24/user/month** (billed annually; $29/user/month monthly) | **Free forever:** up to **10 users** with unlimited lessons and quizzes | **~$1.7B–$1.8B valuation** (~$197M annual revenue, parent SafetyCulture) |
| **[Axonify](https://axonify.com/)** | Microlearning built on brain science, daily 3–5 min bursts, gamification, and spaced repetition for frontline workforces. | **Est. ~$10/user/month** (Core/Pro/Premium custom quote) | **No free tier or free trial** (live demo by sales request only) | **~$350M valuation** (~$26.5M–$50M est. annual revenue) |
| **[TalentCards](https://www.talentcards.com/)** | Mobile microlearning for frontline teams delivering short training cards with tracking and gamification. | **$50/month** (Standard plan, up to 50 users) | **Free forever:** up to **5 users** (no credit card required) | **>$60M ARR** (parent Epignosis) |
| **[Qstream](https://qstream.com/)** | Spaced repetition and scenario-based microlearning via email or mobile for sales enablement and compliance. | **Est. $10–$100+/user/year** (enterprise quote-based) | **No free forever tier;** custom **free trial** via sales request (duration & seat limits negotiated) | **~$17M–$23M est. annual revenue** (~$62M Series B valuation) |
| **[7taps](https://www.7taps.com/)** | Card-based microlearning creation tool for building mobile-first micro-courses with text, images, and quizzes in minutes. | **$4,995/year** (Starter plan, 1 creator seat) | **Free forever:** **1 active shared course** at a time (link/QR sharing, basic analytics & AI drafts) | **~$10M–$25M est. annual revenue** |
| **[OttoLearn](https://www.ottolearn.com/)** | Adaptive microlearning with mastery-based spaced repetition algorithms that adjust difficulty and delivery timing. | **$100/month** billed annually (Team plan, up to 50 active users & 25 modules) | **No free forever tier;** personalized **free trial / pilot** upon request | **~$10M–$11M est. annual revenue** (parent Neovation) |

## Open-Source GitHub Projects

- **[LearnHouse](https://github.com/learnhouse/learnhouse)**  
  **The most complete open-source learning platform with AI and code execution.** **AGPL-3.0** (Enterprise features under separate license). **Full course management** with block-based Notion-like editor, assignments, discussions, podcasts, analytics, and auto-generated certificates . **Advanced capabilities**: **Playgrounds** for AI-generated interactive elements, simulations & diagrams; **real code execution with auto-grading in 30+ languages**; **real-time collaborative whiteboards**; and **context-aware AI** for learning and teaching . **Self-host via CLI**: `npx learnhouse@latest setup` handles domain, database, admin account, and starts the instance . **Enterprise features**: payments with no fees, SSO, and multi-org support . **Best for organizations wanting a modern, feature-rich open-source platform** that can handle both microlearning and full course delivery.

- **[open-cognition](https://pypi.org/project/open-cognition/)**  
  **The most complete open-source spaced repetition system with AI-assisted learning.** **MIT licensed**, Python 3.13+ . **AI-powered study sessions** via MCP (Claude acts as Socratic sparring partner); flashcards, summaries, and artifacts saved automatically . **Knowledge graph organization** with topics and subtopics you control. **SM-2 spaced repetition algorithm**—the same foundation as Anki . **Feynman technique sessions** to identify and close knowledge gaps . **Web UI** with dashboard, topics, review sessions, artifacts (markdown + mermaid), resources, doubts, and struggling-card analytics . **18 MCP tools** for topics, flashcards, resources, artifacts, doubts, and sessions . **Local-first**: embedded database, no database server required—data stays on your machine . **Best for individual learners and small teams** wanting AI-assisted microlearning with proven retention science.

- **[GoCard](https://pkg.go.dev/github.com/uselessparsni/GoCard)**  
  **The most Git-friendly open-source spaced repetition system.** **MIT licensed**, Go . **File-based storage**: all flashcards are plain Markdown files in directories—Git-friendly for version control, collaboration, and backup . **Terminal UI** with clean, distraction-free TUI, rich Markdown rendering with syntax highlighting, and interactive statistics . **Enhanced SM-2 algorithm** with five-point rating scale and adaptive intervals . **Cross-platform** on Linux, macOS, and Windows . **Best for developers and technical users** who prefer working with text files and version control over a web UI.

- **[flash](https://pkg.go.dev/github.com/paulchambaz/flash)**  
  **The most flexible open-source spaced repetition with typed answers.** **GPL-3.0 licensed**, Go . **Spaced repetition with typed answers** rather than self-graded flashcards—graded by keywords and an **Ollama model** for semantic evaluation . **Multiple interfaces**: CLI and TUI, an API server with web UI, an Android app, and a Go library under all of them . **Decks in plain text**, schedule in SQLite . **Best for teams wanting typed-answer assessment** with LLM grading and multi-platform access.

### Additional Strong Open-Source Options

- **MindForge** (MIT) — **AI-powered microlearning with TikTok-style swipeable lessons** on tech, finance, and world events. Multi-source synthesis from 16+ APIs, AI-generated quizzes and spaced repetition flashcards, video lessons, and gamification . **Best for consumer-facing microlearning** rather than corporate training—but demonstrates the swipeable lesson pattern.
- **micromaterials-list** — **Curated list of focused, free microlearning materials with automated feedback** across software development, networking, and other technical topics . **Best as a reference for microlearning content design** rather than a platform.
- **formulosity** — **Self-hosted surveys-as-code platform** (YAML-based) that can be used for microlearning quizzes and assessments . **Best for teams wanting declarative, version-controlled quiz delivery** rather than a full LMS.

**Frameworks for building custom systems**: Choose **LearnHouse** for a full open-source learning platform with AI and code execution , **open-cognition** for AI-assisted spaced repetition with local data , or **GoCard** for Git-friendly terminal-based SRS . For typed-answer assessment with LLM grading, **flash** provides a multi-platform option.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Microlearning platforms handle employee training records and potentially sensitive compliance data; enforce access controls and data retention policies, especially for regulated training (compliance, safety, healthcare).
- **Open-source microlearning is genuinely functional but fragmented across use cases.** **LearnHouse is the most complete platform** for organizations wanting a full LMS with microlearning capabilities, AI, and code execution . **open-cognition is purpose-built for spaced repetition** with SM-2 and AI-assisted study—ideal for individual retention but not a corporate LMS . **GoCard is for developers** who want Git-friendly plain-text flashcards . **flash adds typed-answer grading** via Ollama . **Commercial platforms (EdApp, Axonify, Qstream) offer managed mobile delivery and reinforcement at scale** but charge per learner. **Validate whether you need a full LMS (LearnHouse), spaced repetition (open-cognition, GoCard), or managed mobile delivery (EdApp, Axonify)** before committing.

---

**Made for L&D teams, training managers, and organizations building employee learning infrastructure.**  
Let's make corporate microlearning more open, retention-focused, and accessible.
