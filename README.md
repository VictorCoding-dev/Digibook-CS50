cat <<'EOF' > README.md
# DigiBook
#### Video Demo: https://www.youtube.com/watch?v=uWBLoHwDIMs
#### Description:
DigiBook is an offline-first web and mobile-friendly study organizer built with HTML, CSS, JavaScript, and `pdf.js` that centralizes exam syllabi (`editais`), video lessons, visual summaries, and active-recall memory games per subject using browser-side persistence (`localStorage` and `IndexedDB`).

🔗 **Live Demo (GitHub Pages):** https://victorcoding-dev.github.io/digibook/ (v2.0 / v1.0 baseline)  
📦 **Repository:** https://github.com/VictorCoding-dev/digibook

---

## Overview

Students preparing for competitive exams, technical courses, or school curricula often scatter their study materials across dozens of folders, cloud tabs, PDF readers, video playlists, and note apps. DigiBook was designed to solve that fragmentation by bringing the entire study loop of each subject into a single interface: importing and structuring a syllabus (`edital`), attaching video lessons, writing summaries and visual diagrams, and reinforcing retention with memory games.

A core goal of the project was reliability in low-connectivity or zero-backend environments. Rather than requiring a dedicated server, authentication layer, or paid database subscription, DigiBook runs completely on the client side. Users can open it locally during development, use it across desktop and mobile/Android browsers, and keep their subjects, parsed syllabus items, and study progress available even when offline.

---

## Features and Architecture

DigiBook follows a modular client-side architecture split between presentation, state management, document parsing, and interactive study tools:

* **Syllabus (`Edital`) & PDF Parsing:** Users can create subjects, structure programmatic topics, and extract or import content from PDF syllabi using `pdf.js` directly in the browser without uploading sensitive files to a third-party server.
* **Video Lessons Module:** Organizes lectures by subject and study track so learners can keep video references tied to the exact topics they cover.
* **Summaries & Visual Schemes:** Supports structured notes and graphic/visual summaries for quick review before exams.
* **Memory Game (Active Recall):** Generates interactive matching/recall cards from study topics to turn passive reading into active retrieval practice.
* **Offline-First Persistence (`localStorage` & `IndexedDB`):** Separates lightweight UI/configuration state from larger binary or structured records so data survives reloads and offline sessions.

---

## File Structure

* **`index.html`**: Entry point and application shell; defines navigation, subject views, containers/modals for syllabus items, video lessons, summaries, and the memory game, and loads `style.css`, `edital-parser.js`, and `app.js`.
* **`style.css`**: Controls layout hierarchy, responsive behavior across desktop, tablets, and Android screens, card/list styling, and visual states for active topics and memory-game cards.
* **`edital-parser.js`**: Handles client-side syllabus/PDF parsing with `pdf.js`, extracting and normalizing programmatic topics so they can be imported into subjects.
* **`app.js`**: Coordinates view navigation, CRUD operations for subjects and topics, memory-game logic, and persistence via `localStorage` and `IndexedDB`.
* **`README.md`**: Project documentation, demo video link, architecture overview, setup instructions, and design rationale required for CS50x submission.
* **`LICENSE`**: Repository licensing terms governing reuse and distribution of the project.

---

## Design Choices and Trade-offs

### 1. Client-Side Storage (`localStorage` + `IndexedDB`) vs. Backend Database
The biggest architectural decision was avoiding a backend server and relational database. A server would have added hosting costs, deployment friction, session management, and network latency—all unnecessary for single-user study organization. Splitting persistence between `localStorage` (quick flags/preferences) and `IndexedDB` (larger structured records and imported syllabus data) keeps the app fast and offline-capable. The trade-off is that cross-device sync is not automatic out of the box, requiring manual export/backup or GitHub Pages updates if a user switches devices.

### 2. Dedicated `edital-parser.js` vs. Mixing Parsing Into `app.js`
Isolating PDF/syllabus parsing in `edital-parser.js` keeps text extraction and topic heuristics decoupled from UI state and game mechanics in `app.js`. The trade-off is maintaining a clear contract between the parser output and the stored subject schema whenever syllabus formats change.

### 3. Browser-Side `pdf.js` Parsing vs. Server-Side Extraction
Parsing PDFs on the client avoids backend compute and preserves privacy, which is especially useful for large public exam `editais` and personal study files. The trade-off is that layout-heavy, scanned, or multi-column PDFs can produce noisy text extraction, so the interface must let users review, edit, and organize topics manually rather than relying solely on automated parsing.

### 4. Static Web Stack vs. Heavy Frontend Framework
Using vanilla HTML, CSS, and JavaScript (hosted cleanly on GitHub Pages) kept build tooling minimal and made debugging straightforward across VS Code, mobile browsers, and Codespaces. As the app grows with more complex schemas, memory-game algorithms, and migration logic, the main trade-off is stricter discipline around state consistency and schema versioning so older saved records do not break new versions.

### 5. Active Recall Built Into the Workspace
Many study trackers stop at checkboxes (`pending` / `done`). Integrating a memory game directly alongside the syllabus, video lessons, and summaries encourages spaced, active retrieval using the exact material the user already imported.

---

## Running Locally and Testing

1. Clone or copy the project into your `project/` directory:
   ```bash
   git clone [https://github.com/VictorCoding-dev/digibook.git](https://github.com/VictorCoding-dev/digibook.git) project
   cd project
