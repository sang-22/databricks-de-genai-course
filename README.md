# Databricks Data Engineering with Gen AI — Course Intelligence Platform

An interactive, single-page learning platform built from the **Keystone Edutech** course curriculum *“Databricks Data Engineering with Gen AI”* (17-page PDF, 68 chapters, 5 capstone projects).

It turns the PDF outline into a study app: a full syllabus, dependency graphs (“lineage”), a week-by-week roadmap, capstone and mock-exam tracking, and progress analytics — all in **one HTML file** that runs in any browser, with no server, login or installation.

**Live site:** https://sang-22.github.io/databricks-de-genai-course/ <!-- update this link if you use a different repository name -->

![Home page](docs/screenshots/02-overview.png)

---

## What’s inside

| | |
|---|---|
| **Phases (modules)** | 5 — Foundations, Core Data Engineering, Azure Databricks, Advanced Data Engineering, Generative AI Engineering |
| **Chapters** | 68 (including 4 mock exams and 4 exam reviews) |
| **Topics** | 373, with original PDF wording and page numbers |
| **Capstone projects** | 5, with 40 requirements and shared deliverables |
| **Certifications covered** | Databricks Data Engineer Associate · Databricks Data Engineer Professional · Databricks Generative AI Engineer Associate · Microsoft DP-750 |

## The eight sections

| # | Section | What it does |
|---|---|---|
| 01 | **Overview** | Course introduction, weekly streak, weekly study goal, countdown to the next mock exam, and “continue where you left off”. |
| 02 | **Syllabus** | The full PDF hierarchy (phase → chapter → topic), with search, filters, checkboxes, topic details, and the capstone projects placed where the PDF puts them. |
| 03 | **Lineage Explorer** | Interactive graphs of how chapters, topics and capstones depend on each other — course level, topic level and capstone level. |
| 04 | **Learning Roadmap** | Beginner → Intermediate → Advanced stages, the recommended next topic, prerequisite checks, and a weekly plan at your chosen pace. |
| 05 | **Labs & Projects** | Capstone requirement checklists, mock exam tracking, plus extra practice labs and mini projects. |
| 06 | **Resources** | Official documentation, tutorials and certification pages, and a map of every PDF page. |
| 07 | **Analytics** | Completion by phase and difficulty, certification readiness, daily activity, bottleneck topics and knowledge gaps. |
| 08 | **Settings** | Theme, study pace, export / import / reset progress, and reports on how the PDF was extracted and checked. |

Every page has a **“How to read this page”** guide at the top. See the full [User Guide](docs/USER-GUIDE.md).

<table>
<tr><td><img src="docs/screenshots/03-syllabus.png" alt="Syllabus"></td><td><img src="docs/screenshots/04-lineage-topic.png" alt="Topic lineage"></td></tr>
<tr><td align="center">Syllabus with topic details</td><td align="center">Topic-level lineage</td></tr>
<tr><td><img src="docs/screenshots/05-lineage-capstone.png" alt="Capstone lineage"></td><td><img src="docs/screenshots/06-roadmap.png" alt="Roadmap"></td></tr>
<tr><td align="center">Capstone lineage</td><td align="center">Learning roadmap</td></tr>
</table>

---

## Quick start

**Option 1 — open it locally:** download `index.html` and double-click it. It opens in your browser and works offline.

**Option 2 — use the hosted site:** open the live link above. To host your own copy, follow [docs/HOSTING.md](docs/HOSTING.md).

### How progress is saved
- Progress (ticked topics, project steps, exam notes, theme) is saved in **your browser’s local storage** — nothing is sent anywhere.
- Each browser and each address (local file vs. website) keeps its own progress.
- To move progress, use **Settings → Export progress** and then **Import progress** on the other browser or site.
- The HTML file itself never contains anyone’s progress, so it is safe to share.

---

## Content sources — what comes from the PDF and what was added

| From the PDF (source of truth) | Added to help learners — tagged **AI** in purple |
|---|---|
| Phase, chapter and topic names (verbatim) | One-line description for each topic |
| PDF page number for every chapter and topic | Difficulty level (Beginner / Intermediate / Advanced) |
| Capstone scenarios, requirements, environments, roles, deliverables | Estimated study time per topic |
| Mock exam details and certification names | Prerequisite links between topics and chapters |
| Order of the course | Practice labs (60) and mini projects (5) |
| | External resource links |

The PDF lists topics in order but **does not state prerequisites, durations or difficulty**. Everything in the right-hand column is a suggestion, clearly labelled in the app, and should be reviewed by the instructor. Details are in **Settings → Reports** inside the app.

---

## Repository structure

```
databricks-course/
├── index.html                 ← the complete site (this is what GitHub Pages serves)
├── README.md
├── CHANGELOG.md
├── THIRD-PARTY-NOTICES.md     ← licences for the bundled graph libraries and fonts
├── .nojekyll                  ← tells GitHub Pages to serve files as-is
├── docs/
│   ├── USER-GUIDE.md          ← how to use each page
│   ├── COURSE-DATA.md         ← how the course data is organised and how to edit it
│   ├── HOSTING.md             ← GitHub Pages setup and updates
│   └── screenshots/
└── src/                       ← editable source; build produces index.html
    ├── shell.html             ← page layout and all styling (CSS)
    ├── data.js                ← all course content (PDF syllabus + AI additions)
    ├── app.js                 ← application logic (views, graphs, progress)
    ├── build.py               ← combines everything into index.html
    └── vendor/                ← Cytoscape.js, dagre, cytoscape-dagre
```

### Editing and rebuilding
1. Edit files in `src/` — usually `src/data.js` for content. See [docs/COURSE-DATA.md](docs/COURSE-DATA.md).
2. From the repository root, run:
   ```bash
   python src/build.py
   ```
   This needs only Python 3 — no packages or internet.
3. Open `index.html` to check, then commit and push (or upload) the new `index.html`.

> You can also edit `index.html` directly for small text changes, but they will be overwritten the next time someone runs the build. Editing `src/` is the reliable way.

---

## Technology
- Plain HTML, CSS and JavaScript — no framework and no backend.
- [Cytoscape.js](https://js.cytoscape.org/) with the dagre layout for the lineage graphs, bundled inside the file so they work offline.
- [Inter](https://rsms.me/inter/) and JetBrains Mono fonts from Google Fonts. Without internet, the system font is used instead.
- Responsive for desktop, tablet and mobile; light and dark themes.

**Browser support:** tested in Chromium (Google Chrome / Microsoft Edge) on desktop (1440 px) and phone (390 px) sizes. It uses only standard web features and should work in current Firefox and Safari.

---

## Credits, licence and disclaimer
- **Course curriculum** © Keystone Edutech. The syllabus content in this app is taken from their PDF. Please check with Keystone Edutech before reusing the course content elsewhere.
- **Bundled open-source libraries** are MIT-licensed — see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
- No licence is granted for the app itself yet; add a `LICENSE` file if you want others to reuse the code.
- *Databricks*, *Delta Lake*, *Unity Catalog*, *Azure* and other product names are trademarks of their owners. This project is an independent study tool and is **not affiliated with or endorsed by Databricks or Microsoft**.

**Built by** Santosh Gundumalla — [GitHub @sang-22](https://github.com/sang-22) · [LinkedIn](https://www.linkedin.com/in/gundumallasantosh)
