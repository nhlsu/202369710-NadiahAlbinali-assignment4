# AI Usage Report — Assignment 4
 
## Tools Used & Use Cases
 
**Claude (Anthropic), model Opus 5.5**, was the main AI tool in this assignment. **Canva's AI design generator** (through Claude's Canva connection) was also tried for the slides, but none of its designs were used.
 
Assignment 4 builds on my Assignment 3 code, where I wrote the key logic myself by filling in code skeletons (see the [Assignment 3 report](https://github.com/nhlsu/202369710-NadiahAlbinali-assignment3/blob/main/docs/ai-usage-report.md)).
 
| Use case | How it was used |
|---|---|
| **Planning** | Claude compared the Assignment 4 brief with my Assignment 3 repository and listed what was missing. I was sick, so we decided to take the easiest path, and then worked on it together, with Claude guiding me through each part. |
| **Feature decision** | I asked whether I needed a new feature. Claude first said no points were directly tied to one, but since A3 and A4 are graded together, we agreed one small new feature was worth adding. I chose the fun fact button and wrote the facts myself. |
| **Guided coding** | Claude gave me the HTML and CSS for the fun fact button and a JavaScript skeleton with 5 blanks. I filled in the random index, the no-repeat loop condition and the array lookup, and added my own idea: changing the button text after the first click. |
| **Code review** | Claude reviewed my code and found that I had replaced the fade-in with my button-text line (we kept both), that `initVisitTimer()` was accidentally called twice, and that the header comment and safety check were missing. |
| **Git help** | Commands to copy my A3 history into the new repository, move my folder, and add files from the terminal. Claude checked GitHub after each push. |
| **Documentation** | I answered questions about why I built the site and my favourite parts, and Claude turned my answers into the README (keeping my wording) and added A4 sections to my technical documentation. |
| **Slides** | I gave my answers for the deep-dive slides and two inspiration images. Canva's AI made three designs that I rejected (generic images, made-up projects and scores, overlapping text). Claude then built the final slides in my website's fonts and colours with no images. |
| **Video** | Claude wrote a script from my answers; I asked for a shorter, more natural version and recorded the video myself in my own voice. My microphone recorded very quietly, so Claude boosted the volume, reduced the background noise, cut the silent gaps and the first 3 seconds, and compressed the file. |
| **This report** | Claude drafted the factual parts (tools, use cases, usage log). I wrote the Benefits & Challenges and Learning Outcomes sections myself. |
 
## Benefits & Challenges
 
### Benefits
 
- Filling in the JavaScript blanks helped me understand how the random fact is chosen and how the code avoids showing the same fact twice in a row.
- The code review caught mistakes I had missed, including calling `initVisitTimer()` twice and leaving out the fade-in and safety check.
- I made the decisions about the new feature, its facts, and the final slide design, so the finished work still reflects my choices.
- AI audio editing made my quiet recording easier to hear while keeping my own voice.
### Challenges
 
- Canva's designs included generic images, made-up projects and scores, and overlapping text, so I had to reject them and rethink the slides.
- My microphone recorded very quietly, which meant I needed help improving the audio and removing silent gaps.
- Moving my Assignment 3 Git history into a new repository took extra steps, and I had to check that the files and history were pushed correctly.
## Learning Outcomes
 
- I learned how `Math.random()` and `Math.floor()` can be used together to choose a random item from an array.
- I learned how a `do...while` loop can repeat a choice when it matches the previous one.
- I learned to check that every setup function is called once, and to review AI suggestions against my actual code and project.
- I learned how to move Git history into a new repository and check that the result was pushed correctly.
## Responsible Use & Modifications
 
- **I made the decisions:** the fun fact feature and its facts, keeping my About text as it is, the slide content and style, and which AI designs to reject.
- **I wrote the key logic** of the new feature by filling in the blanks, and can explain how the random pick and the no-repeat loop work.
- **I reviewed AI output instead of trusting it:** I rejected the Canva designs because they contained made-up projects and scores, and checked every slide against my real site and results.
- **The README's motivation and favourite parts are my own words**, lightly corrected for spelling.
- **I recorded the video myself** in my own voice. AI was used only to edit the audio level, cut silences and compress it. No AI voice was used.
- **Commits with AI-assisted content** are marked with `Assisted-by: Claude (Opus 5.5)`.
- The full conversation and the intermediate AI artifacts are submitted in the AI evidence ZIP on Blackboard, not in this repository.
## Usage Log
 
| ID | Tool (model) | Date | Purpose | Files affected | What I changed and how I verified it |
|----|--------------|------|---------|----------------|--------------------------------------|
| C01 | Claude (Opus 5.5) | 2026-11-27 | Full Assignment 4 session: planning, feature, documentation, slides, video editing, report | All files below | Directed each step; full conversation in `conversations/` |
| A01 | Claude (Opus 5.5) | 2026-11-27 | Early drafts (README, technical docs, AI report, slides, video script) | None (not used) | Not used; we worked on each part together instead |
| A02 | Claude (Opus 5.5) | 2026-11-27 | Fun fact HTML, CSS and JS skeleton with 5 blanks | `index.html`, `css/styles.css`, `js/script.js` | Wrote the facts; filled the blanks; added the button-text change; fixed the duplicate `initVisitTimer()` after review. Tested with Live Server. |
| A03 | Claude (Opus 5.5) | 2026-11-27 | README built from my answers | `README.md` | My motivation and favourite parts in my own words; checked the rest against my site |
| A04 | Claude (Opus 5.5) | 2026-11-27 | Technical documentation additions (overview, architecture, fun fact section, A4 changes, future work) | `docs/technical-documentation.md` | Read the fun fact explanation and checked it against my code |
| A05 | Canva AI (via Claude) | 2026-11-27 | Three generated slide designs | None (rejected) | Rejected: stock images, made-up projects and scores, overlapping text |
| A06 | Claude (Opus 5.5) | 2026-11-27 | Final slides in my website's style | `presentation/slides.pdf` | Content from my answers; checked every slide against my real site and Lighthouse results |
| A07 | Claude (Opus 5.5) | 2026-11-27 | Video scripts (long and short versions) | None (used to record) | Asked for a shorter, more natural version; recorded it myself |
| A08 | Claude (Opus 5.5) | 2026-11-27 | Video editing: volume boost, noise reduction, silence cuts, first 3 seconds cut, compression | `presentation/demo-video.mp4` | Watched the edited video to check my voice and the cuts |
| A09 | Claude (Opus 5.5) | 2026-11-27 | AI usage report draft (this file) | `docs/ai-usage-report.md` | Wrote Benefits & Challenges and Learning Outcomes myself; checked every statement |
 
## Declaration
 
I declare that this report and the attached evidence document all of my AI use in this assignment, with complete and unedited conversations, and that I understand and can explain all the code I submitted. I understand that undeclared AI use or a false declaration will be treated as plagiarism according to KFUPM regulations.
 
**Name:** Nadiah Albinali
**Student ID:** 202369710
**Date:** 27/11/2026
 