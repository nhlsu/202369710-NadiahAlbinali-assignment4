# Nadiah Albinali — Personal Portfolio (Assignment 4, Final)
 
A responsive single-page portfolio built with plain **HTML, CSS, and JavaScript** (no frameworks, no build step).
It was built step by step across the SWE 363 assignments: a static page in Assignment 1, interactive features in Assignment 2, live API data and filtering in Assignment 3, and a fun fact feature, final documentation, and a video presentation in Assignment 4.
 
**Live site:** https://nhlsu.github.io/202369710-NadiahAlbinali-assignment4/
 
## Why I Built It
 
I first started building this site as a course requirement, but I realised it was a fun project that lets me share my projects and a few things about me and my personality.
 
### My favourite parts
 
- **The live GitHub card:** the Omnia card loads real data from the GitHub API, and I think it looks really neat next to the other project cards.
- **Dark and light mode:** I personally prefer dark mode, but some of my friends and family only use light mode, so having both makes the site comfortable for everyone.
## Project Description
 
The page has four sections:
 
- **About Me:** a short introduction, quick facts, and a **fun fact** button.
- **Projects:** project cards that can be filtered by category and level and sorted by date or title. The **Omnia** card loads live data from GitHub. An **Up Next** card shows an upcoming project.
- **Experience:** my roles in student organizations and activities.
- **Contact:** a client-side form with validation.
### Features at a glance
 
| Feature | Added in |
|---|---|
| Responsive layout (Flexbox + Grid), mobile navigation menu, smooth scrolling | A1 |
| Dark / light theme toggle, remembered between visits | A1 |
| Personalized time-of-day greeting with a saved visitor name | A2 |
| Contact form validation with separate "empty" and "invalid" messages | A2 |
| Fade-in animation (respects `prefers-reduced-motion`) | A2 |
| Live Omnia project card from the GitHub API (loading skeleton, 1-hour cache, fallback on error) | A3 |
| Project filters (category + level) and sorting (newest / oldest / A–Z), with choices saved | A3 |
| Level-specific messages and an empty-results message | A3 |
| Time-on-site timer in the footer | A3 |
| Performance and accessibility fixes from a Lighthouse audit | A3 |
| **Fun fact button:** a random fact about me on each click, never the same one twice in a row | **A4** |
 
## User Guide
 
What a visitor can do on the site:
 
| I want to… | How |
|---|---|
| Be greeted by name | In the top section, type your first name and press **Save**. The greeting changes with the time of day. Use **Not you? Change name** to edit it. |
| Switch to dark or light mode | Press the 🌙 / ☀️ button in the top right. Your choice is remembered. |
| Navigate on a phone | Tap the ☰ menu button, then a section name. |
| Learn something about me | In **About Me**, press **Tell me a fun fact**. Press **Show another fun fact** for a new one. |
| Find a certain kind of project | In **Projects**, press a category (**All**, **Web**, **Data**, **Hardware**) and/or choose a **Level**. Only projects matching both are shown. |
| Change the order of projects | Use the **Sort** dropdown: **Newest**, **Oldest**, or **A–Z**. |
| Reset the filters | Press **Clear filters**. Your sort order is kept. |
| See my latest work on Omnia | The Omnia card shows its live language, stars, and last update. Press **View on GitHub →** to open the repository. |
| Send me a message | Fill in the **Contact** form. If a field is empty or invalid, a message under the field explains what to fix. |
 
If nothing matches your filters, the page says so and suggests changing or clearing a filter.
 
## Folder Structure
 
```
202369710-NadiahAlbinali-assignment4/
├── README.md
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── script.js
├── assets/
│   └── images/          # SVG images (each under 1.1 KB)
├── docs/
│   ├── ai-usage-report.md
│   └── technical-documentation.md
├── presentation/
│   ├── slides.pdf
│   └── demo-video.mp4
└── .gitignore
```
 
## Setup Instructions (Run Locally)
 
No installation or build step is needed. You only need a web browser, and optionally Git and a local server.
 
1. Clone the repository:
```bash
git clone https://github.com/nhlsu/202369710-NadiahAlbinali-assignment4.git
cd 202369710-NadiahAlbinali-assignment4
```
   (Or on GitHub press **Code → Download ZIP** and unzip it.)
2. Serve the folder with a local server (recommended), for example:
   - **VS Code:** install the *Live Server* extension, right-click `index.html` → **Open with Live Server**, or
   - **Python 3:** `python3 -m http.server 8000`, then open http://localhost:8000
3. You can also open `index.html` directly in a browser. Everything works, including the GitHub card, as long as you're online.
**Internet connection:** the GitHub card and Google Fonts need internet access. Offline, the page still works: the Omnia card shows its built-in description, and text falls back to system fonts.
 
**Deployment:** the site is hosted on GitHub Pages from the `main` branch (Settings → Pages → *Deploy from a branch* → `main` / root). Every push to `main` redeploys it within a minute or two.
 
## How to Test the Features
 
1. **Fun fact:** press **Tell me a fun fact** several times. A fact fades in, the same one never appears twice in a row, and the button changes to **Show another fun fact**.
2. **GitHub card:** open the site and watch the Omnia card change from a pulsing skeleton to live stats.
3. **Cache:** reload. In DevTools → Network, there should be no new request to `api.github.com` (the response is reused for one hour).
4. **API failure:** DevTools → Application → Local Storage → delete `omniaRepoCache-v2`, then set Network to *Offline* and reload. The card keeps its description and shows "Live stats couldn't load right now".
5. **Filters:** click **Hardware**, then choose **Beginner** (only the Traffic Light Controller shows). Choose **Web + Beginner** to see the empty-results message.
6. **Sorting:** switch between **Newest**, **Oldest**, and **A–Z**.
7. **Saved choices:** pick a filter and sort, save a name, switch the theme, then reload. Everything is still as you left it.
8. **Contact form:** submit it empty, then with an invalid email, then correctly.
9. **Timer:** the footer counts up in mm:ss and restarts when you reload.
To reset everything: DevTools → Application → Local Storage → delete `theme`, `visitorName`, `projectPrefs`, and `omniaRepoCache-v2`.
 
## Browser Compatibility
 
Tested on **Chrome** and **Edge** (desktop, Chromium engine) and **Safari on iPhone** (WebKit engine). Details are in the [technical documentation](docs/technical-documentation.md).
 
## Skills Shown in This Project
 
| Skill | Where |
|---|---|
| Semantic HTML and accessibility (labels, `aria-*`, contrast, reduced motion) | `index.html`, Lighthouse Accessibility 100 |
| Responsive CSS with Flexbox, Grid, media queries, and CSS variables for theming | `css/styles.css` |
| DOM manipulation and events in vanilla JavaScript | `js/script.js` |
| Form validation with clear error messages | Contact form |
| State management with `localStorage` | Theme, name, filters, API cache |
| Working with a REST API: `fetch`, `async/await`, error handling, caching | Omnia card |
| Filtering, sorting, and randomness logic | Projects section, fun fact |
| Performance testing and optimization | Lighthouse audit |
| Git, GitHub, and deployment with GitHub Pages | Commit history, live site |
| Using AI responsibly and documenting it | `docs/ai-usage-report.md` |
 
## Presentation
 
- Slides: [`presentation/slides.pdf`](presentation/slides.pdf)
- Video (5–7 minutes): [`presentation/demo-video.mp4`](presentation/demo-video.mp4)
## Documentation
 
- [Technical documentation](docs/technical-documentation.md): architecture, how each feature works, performance results, testing, and known limitations.
- [AI usage report](docs/ai-usage-report.md): every AI tool and conversation used in this assignment.
## AI Usage
 
I used **Claude (Opus 5.5)** throughout the project. For the new fun fact feature, Claude gave me the HTML and CSS and a JavaScript skeleton with blanks, which I filled in myself, and then reviewed my code (it caught a duplicated `initVisitTimer()` call). It also helped me set up the Assignment 4 repository, and turned my answers into this README, which I reviewed. AI-assisted commits are marked with `Assisted-by: Claude (Opus 5.5)`. Full details are in [`docs/ai-usage-report.md`](docs/ai-usage-report.md).
 
## Author
 
**Nadiah Albinali** (ID 202369710), Computer Science student at King Fahd University of Petroleum and Minerals (KFUPM).
GitHub: [@nhlsu](https://github.com/nhlsu)
 