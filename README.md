# EduBridge

An Arabic and English learning site for students from age 6 up to university. It covers 130 topics, and each topic has an explanation, a short story, a quiz and an interactive 3D model. A guided mentor answers questions from the site's own written content.

Live site: https://hakimhager35-svg.github.io/Edubridge/

## What it does

**Three age stages.** The reader picks child (6-11), teen (12-17) or university (18+). The same topic is written for each stage: a short note for children, a clear explanation for teens, and an academic brief with key terms and references for university students. The layout and the reading speed change with the stage.

**130 topics in Arabic and English**, covering biology, chemistry, physics, mathematics, astronomy, programming, psychology, philosophy, geology and secondary school subjects. Every topic has an explanation, a story, three quiz questions in each language, and a link to related videos.

**A 3D model on every topic**, built with three.js. Drag to rotate it, and tap a part to read its name and what it does.

**A guided mentor.** You type a question and it answers from the site's written content, with a link to the source it used. When it has no matching answer it says so instead of guessing.

**Read aloud.** The browser reads a topic out loud in Arabic or English.

**Progress.** Finished quizzes and scores are saved in the browser. There is no account and no personal data.

**Offline.** After the first visit a service worker caches the site, so the lessons still work without a connection.

## Run it

The site is static files with no build step.

1. Open `index.html` in a browser, or
2. Serve the folder with `python3 -m http.server` and open http://localhost:8000

three.js is included in the repo, so the 3D models work offline. The fonts come from Google Fonts and need a connection on the first load.

## Files

- `index.html`: page shell, navigation and footer
- `assets/app.js`: routing, language switch, age stages, mentor matching, progress
- `assets/data.js`: the 130 topics and the mentor answers
- `assets/models.js`: the 3D models and the labels on their parts
- `assets/kidnotes.js`: a short note per topic for the child stage
- `assets/kidgames.js`: three games for the child stage
- `assets/uninotes1.js`, `assets/uninotes2.js`: university briefs, one per topic
- `assets/mentorextra.js`: extra mentor answers
- `assets/styles.css`: styles
- `sw.js`: offline cache

## Built with

HTML, CSS and plain JavaScript, with three.js for the 3D models, the Web Speech API for reading aloud, and a service worker for offline use. Hosted on GitHub Pages.
