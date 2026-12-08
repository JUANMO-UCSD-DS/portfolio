<div align="center">

# Juan Mo · Data Science Portfolio

**A hand-built personal site where the projects are data visualizations and the site visualizes its own code.**

[![Live Site](https://img.shields.io/badge/Live_Site-juanmo--ucsd--ds.github.io%2Fportfolio-2ea44f?style=for-the-badge&logo=githubpages&logoColor=white)](https://juanmo-ucsd-ds.github.io/portfolio/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES_Modules-F7DF1E?logo=javascript&logoColor=black)
![D3.js](https://img.shields.io/badge/D3.js-v7-F9A03C?logo=d3dotjs&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/Hosted_on-GitHub_Pages-222?logo=github)

[Live site](https://juanmo-ucsd-ds.github.io/portfolio/) ·
[Projects](https://juanmo-ucsd-ds.github.io/portfolio/projects/) ·
[Meta](https://juanmo-ucsd-ds.github.io/portfolio/meta/) ·
[Resume](https://juanmo-ucsd-ds.github.io/portfolio/resume/) ·
[Contact](https://juanmo-ucsd-ds.github.io/portfolio/contact/)

</div>

---

## Table of contents

- [About](#about)
- [Highlights](#highlights)
- [Featured projects](#featured-projects)
- [Site tour](#site-tour)
- [How it works](#how-it-works)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Customizing](#customizing)
- [Deployment](#deployment)
- [Roadmap](#roadmap)
- [About me](#about-me)

---

## About

I'm a **Data Science master's student at UC San Diego**. Before that I spent five years as an electrical engineer and later worked in supply-chain and operations analytics. This portfolio is where I share what I'm building as I move into machine learning, data visualization and energy systems.

The site uses **no framework and no build step**: just HTML, CSS and vanilla JavaScript modules, with [D3.js](https://d3js.org/) for the charts. Every page is plain enough to read in one sitting, and the data that drives the site lives in a JSON file and a CSV.

## Highlights

| | |
|---|---|
| 🧭 **One shared navigation** | `global.js` injects the nav bar on every page, highlights the current page, and opens external links in a new tab. |
| 🌗 **Light / dark / auto theme** | A theme picker built on CSS `color-scheme`, saved in `localStorage` so your choice persists. |
| 🗂️ **Data-driven projects** | All projects live in `lib/projects.json`, and one `renderProjects()` function renders them on both the Home and Projects pages. |
| 🥧 **Projects by year** | A D3 pie chart with a legend shows how my projects are spread across years. |
| 📊 **Live GitHub stats** | Repos, gists, followers and following, fetched from the GitHub REST API on page load. |
| 🔬 **A site that analyzes itself** | The Meta page turns this repository's own commit history into an interactive, scrollable D3 story. |

## Featured projects

### 🚲 [Bikewatching](https://juanmo-ucsd-ds.github.io/bikewatching/)
An interactive map of Bluebikes traffic across Boston and Cambridge. Scrub a time slider to see which stations are busy and whether they gain or lose bikes over the day.

<a href="https://juanmo-ucsd-ds.github.io/bikewatching/"><img src="images/projects_img/bikewatching.png" alt="Bikewatching map of Bluebikes stations in Boston" width="600"></a>

### 🌍 [Living Conditions](https://juanmo-ucsd-ds.github.io/living-conditions/)
A D3 dashboard of how living conditions and development changed across countries from 1960 to 2020.

## Site tour

| Page | What you'll find |
|------|------------------|
| **[Home](https://juanmo-ucsd-ds.github.io/portfolio/)** | A short intro, my three latest projects, and live GitHub stats |
| **[Projects](https://juanmo-ucsd-ds.github.io/portfolio/projects/)** | Every project as a card (image, description, year, link) plus a pie chart of projects per year |
| **[Meta](https://juanmo-ucsd-ds.github.io/portfolio/meta/)** | Interactive analysis of this repo's own code (see below) |
| **[Resume](https://juanmo-ucsd-ds.github.io/portfolio/resume/)** | Education, skills, work experience, projects and publications, with a sticky sidebar |
| **[Contact](https://juanmo-ucsd-ds.github.io/portfolio/contact/)** | A simple form that opens your email client with the message pre-filled |

### Inside the Meta page

The Meta page is the most technical part of the site. [elocuent](https://www.npmjs.com/package/elocuent) scans the repository and writes one row per line of code to `meta/loc.csv`: file, language, commit, author, timestamp, nesting depth and line length. D3 then builds:

- **Summary stats**: total lines of code, commits, files, longest line, average line length and maximum depth
- **A commits-by-time-of-day scatter plot**: each dot is a commit, placed by date (x) and hour of day (y) and sized by the number of lines changed, with hover tooltips showing the commit ID, date, time, author and lines edited
- **Brush selection**: drag a box over the plot to count the selected commits and see a breakdown by language
- **A commit time slider**: rewind the plot and the file list to any point in the project's history
- **A unit visualization of files**: every line of code shown as a dot, grouped by file
- **Scrollytelling**: a commit-by-commit narrative driven by [Scrollama](https://github.com/russellsamora/scrollama) that updates the chart as you scroll

## How it works

```mermaid
flowchart LR
    A[lib/projects.json] -->|fetchJSON| B[global.js]
    G[GitHub REST API] -->|fetchGitHubData| B
    B -->|renderProjects| H[Home page]
    B -->|renderProjects + D3 pie| P[Projects page]
    R[git history] -->|npx elocuent| C[meta/loc.csv]
    C -->|d3.csv| M[Meta page]
```

- **`global.js`** is loaded as an ES module on every page. It builds the nav, adds the theme switcher, and exports the helpers `fetchJSON`, `renderProjects` and `fetchGitHubData`.
- **Base path detection**: links resolve to `/` on `localhost` and to `/portfolio/` on GitHub Pages, so the same code runs in both places without changes.
- **D3 and Scrollama** are imported straight from the jsDelivr CDN as ES modules, so there is no bundler and nothing to compile.

## Project structure

```
portfolio/
├── index.html           # Home page
├── index.js             # Latest 3 projects + GitHub stats
├── index.css            # Home page styles
├── global.js            # Shared nav, theme switcher, data helpers
├── style.css            # Site-wide styles
├── lib/
│   └── projects.json    # ← edit this to add or update projects
├── projects/            # Projects page + D3 pie chart (projects.js)
├── meta/
│   ├── index.html
│   ├── meta.js          # Scatter plot, brush, slider, scrollytelling
│   └── loc.csv          # Generated by elocuent
├── resume/              # Resume page
├── contact/             # Contact form
├── images/              # Profile photo and project screenshots
└── package.json         # Dev dependency: elocuent
```

## Getting started

**Prerequisites:** Git and any static file server. Node.js is only needed if you want to regenerate the code stats.

```bash
git clone https://github.com/JUANMO-UCSD-DS/portfolio.git
cd portfolio

# Serve the folder (pick one)
python3 -m http.server 8000
npx http-server -p 8000
```

Open **http://localhost:8000**.

> **Note:** Opening `index.html` directly (`file://…`) won't work. The pages use ES modules and `fetch()`, which browsers block for local files. Always use a server.

## Customizing

### Add a project
Add an object to `lib/projects.json`. Projects are shown in file order and the Home page takes the **first three**, so put new work at the top:

```json
{
  "title": "My New Project",
  "year": "2026",
  "image": "../images/projects_img/my-project.png",
  "description": "One or two sentences on what it shows and why it matters.",
  "url": "https://juanmo-ucsd-ds.github.io/my-project/"
}
```

`url` is optional; without it the card is shown without a link. Remember the comma between entries: one missing comma makes the whole file invalid and no projects will load.

### Refresh the Meta page data
After new commits, regenerate the line-of-code dataset:

```bash
npm install
npx elocuent -d . -o meta/loc.csv
git add meta/loc.csv && git commit -m "Update code stats"
```

### Add a page
Create `newpage/index.html`, link `../style.css`, and load `<script type="module" src="../global.js"></script>`. Then add `{ title: "New Page", url: "newpage/" }` to the `pages` array in `global.js` so it appears in the nav.

## Deployment

The site is deployed with **GitHub Pages** from the `main` branch. Every push redeploys automatically and the result is live at https://juanmo-ucsd-ds.github.io/portfolio/ within a minute or two.

## Roadmap

- [ ] Replace the remaining placeholder projects with real work
- [ ] Turn on the search bar and click-to-filter on the projects pie chart
- [ ] Write the scrollytelling narrative on the Meta page
- [ ] Add more course and personal projects (ML, energy systems)

## About me

**Juan Mo**, M.S. Data Science student at UC San Diego. Background in electrical engineering (power systems), now focused on machine learning, data visualization and energy.

- 🐙 GitHub: [@juanmo-ucsd-ds](https://github.com/juanmo-ucsd-ds)
- ✉️ Email: [mojuan010@gmail.com](mailto:mojuan010@gmail.com)
- 🌐 Portfolio: [juanmo-ucsd-ds.github.io/portfolio](https://juanmo-ucsd-ds.github.io/portfolio/)

<div align="center">
<sub>Built from scratch at UC San Diego, following the <a href="https://vis-society.github.io/">vis-society</a> data visualization labs.</sub>
</div>
