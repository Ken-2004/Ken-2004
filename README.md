# Hi, I'm Harsh Prajapati 👋

Software developer building full-stack, backend, cloud, and systems-oriented projects with TypeScript, JavaScript, Node.js, C++, AWS, Docker, and automated testing.

I enjoy taking projects from implementation through testing, CI/CD, packaging, and release — with a focus on clean architecture, reliability, and practical user-facing results.

**[Portfolio & case studies](https://portfolio-site-orpin-five-52.vercel.app/)** · [LinkedIn](https://www.linkedin.com/in/harsh-prajapati-2832b4237/)

My portfolio covers selected projects, the decisions behind them and how I tested them. I built it with Next.js and TypeScript and deploy it to Vercel through GitHub.

## 🚀 Featured Projects

### Repository Release Auditor

Published open-source TypeScript/Node.js CLI for checking Git repository release hygiene before sharing source or shipping a release.

- Six check families covering working-tree cleanliness, risky tracked files, machine-specific paths, build outputs, large files, and configurable forbidden patterns
- Text and JSON reports, defined exit codes, input validation, and diagnostic redaction
- Windows and Ubuntu CI with package inspection and isolated installed-command verification
- Version **0.1.0 published on npm** under the MIT license
- Reports evidence and warnings; it is not a comprehensive secret scanner or a security certification

**Stack:** TypeScript, Node.js, Git, GitHub Actions, npm packaging

🔗 [Repository](https://github.com/Ken-2004/repository-release-auditor)  
🔗 [npm Package](https://www.npmjs.com/package/repository-release-auditor)

---

### SpaceFit

I built SpaceFit to check whether measured furniture fits before moving it. The same 3D editor runs in the browser and offline on Windows. It flags overlaps, pieces outside the walls and furniture taller than the ceiling. Rooms save on the device and can move between editions as JSON.

I tested the installer and portable edition on Windows with external networking blocked, including native file dialogs and restoring a room after a restart.

**Built with** React, TypeScript, Three.js and Electron.

[Open the planner](https://spacefit-3d-harsh.tangy-owl-6857.chatgpt.site) · [SpaceFit on GitHub](https://github.com/Ken-2004/spacefit-releases)

---

### National Historic Sites Explorer

Full-stack application for discovering Canadian National Historic Sites, filtering locations, viewing detailed site information, managing accounts, and saving favourites.

**Frontend:** Next.js 16, React 19, SWR, Jotai, React Hook Form, Bootstrap  
**Backend:** Node.js, Express, MongoDB/Mongoose, JWT authentication, REST API

🔗 [Frontend Repository](https://github.com/Ken-2004/national-historic-sites-explorer)  
🔗 [Backend Repository](https://github.com/Ken-2004/sites-api)

---

### CavernBloom

Original C++20/OpenGL platformer built around physics-aware procedural level generation and deterministic simulation.

- 120 Hz fixed-step simulation
- Physics-aware generation of 28-platform scrolling levels
- 1,000 deterministic seeds validated
- 27,000 generated jumps simulated with the real movement/collision implementation
- 11 headless CTest suites + Windows GitHub Actions CI
- Portable Windows x64 release with licensed CC0 audio

🔗 [Repository](https://github.com/Ken-2004/cavernbloom)  
🔗 [v0.1.0 Release](https://github.com/Ken-2004/cavernbloom/releases/tag/v0.1.0)

---

### Hemlight

A village travels on a giant moth. In each of 15 puzzles, players balance the wings and keep cottages warm. Moving a kiln closer to the centre reduces its leverage, but it still has to sit next to a cottage.

I separated the JavaScript rules from the SVG board. A second implementation in Node.js checks all 4,096 boards per level. Across 61,440 checks it found 22 winning arrangements, with at least one for every level. A regression test also checks that reviewing a finished game preserves the final score.

The game runs offline from one HTML file, with keyboard controls, local saves and optional Web Audio. I used AI assistance for code, artwork and testing.

[Game and offline instructions](https://github.com/Ken-2004/Hemlight) · [Gameplay screenshot](https://github.com/Ken-2004/Hemlight/blob/main/docs/hemlight.png) · [Rule tests](https://github.com/Ken-2004/Hemlight/blob/main/test-hemlight.cjs)

---

### Fragments Cloud Microservice

Authenticated cloud-backed service for storing, retrieving, updating, converting, and deleting text, JSON, and image fragments.

**Backend:** Node.js 24, Express 5, Amazon S3, DynamoDB, Cognito, AWS SDK, Sharp, Docker, GitHub Actions, Jest/Supertest, Hurl  
**Web Client:** Vanilla JavaScript, Parcel, OIDC/Cognito authentication, responsive HTML/CSS, Docker + nginx

🔗 [Backend Repository](https://github.com/Ken-2004/fragments)  
🔗 [Frontend Repository](https://github.com/Ken-2004/fragments-ui)

## 🛠️ Technologies

**Languages:** TypeScript, JavaScript, Python, C++, HTML, CSS  
**Frontend:** React, Next.js, Bootstrap, SWR, Jotai  
**Backend:** Node.js, Express, REST APIs, JWT/OIDC authentication  
**Data & Cloud:** MongoDB, DynamoDB, Amazon S3, Amazon Cognito, AWS  
**Development & DevOps:** Git, GitHub, Docker, GitHub Actions, CMake, Jest, Supertest, ESLint

## 💡 What I'm Working Toward

I'm continuing to strengthen my full-stack, backend, cloud, and software engineering skills through production-style projects with testing, security, containerization, CI/CD, and release engineering.

I'm open to junior software developer, backend developer, full-stack developer, and related software engineering opportunities across Canada.

## 📫 Connect

Explore my [portfolio](https://portfolio-site-orpin-five-52.vercel.app/), browse the repositories above, or connect with me on [LinkedIn](https://www.linkedin.com/in/harsh-prajapati-2832b4237/).
