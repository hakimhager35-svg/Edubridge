# EduBridge

A bilingual Arabic and English learning site for ages 6 to university: 130 topics, each with an explanation, a story, a quiz and an interactive 3D model, plus a mentor that answers from the site's own written content.

**Live site:** https://hakimhager35-svg.github.io/Edubridge/

![EduBridge home page](https://github.com/user-attachments/assets/90a52d19-41df-42fa-ad00-3ca40359cd0e)

## What it does

- **Three age stages.** The reader picks child (6-11), teen (12-17) or university (18+). Each stage gets its own layout, wording and teaching style: a two-line note for children, a full explanation for teens, and an academic brief with key terms and references for university students.
- **130 topics in Arabic and English**, covering biology (40), mathematics (26), physics (18), chemistry (17), programming (7), secondary school subjects (5), psychology (5), philosophy (5), geology (5) and astronomy (2).
- **Every topic has** an explanation, a story, three quiz questions in Arabic and three in English, and a video link. That is 390 quiz questions per language.
- **A 3D model on every topic** (130 in total), built with three.js. Drag to rotate it, tap a part to read its name and what it does.
- **A guided mentor** with 339 authored answers. It matches the question against its own answer set, links the source it used, and says so when nothing matches instead of guessing.
- **Read aloud** through the browser's speech synthesis, in Arabic or English.
- **Progress** saved on the device: finished quizzes and scores, in localStorage. No account and no personal data.
- **Offline** after the first visit, through a service worker.
- **Three games** for the child stage: matching pairs, counting with me, and spot the difference.

## How it works

Static files, no backend and no build step.

- `assets/app.js` holds a hash router (`#/lesson/<id>`), the language switch, the age-stage switch, quiz rendering, progress and the mentor matcher.
- All teaching content is plain JavaScript data: `assets/data.js` (lessons and mentor answers), `assets/kidnotes.js` (child note per topic), `assets/uninotes1.js` and `assets/uninotes2.js` (university briefs), `assets/mentorextra.js` (extra mentor answers).
- `assets/models.js` builds each 3D model from three.js primitives with labelled parts and exposes `EB3D.mount(id, container, lang)`. three.js r147 is vendored in the repo, so the models work with no CDN.
- The mentor normalises the question (lower case, Arabic diacritics stripped, alef forms folded), scores it against the keyword lists, and returns the best answer above a threshold with its source link.
- `sw.js` precaches the page, the styles, the scripts and the content files.

## Tech

HTML, CSS and plain JavaScript. three.js for the 3D models, the Web Speech API for reading aloud, localStorage for progress, a service worker for offline use, GitHub Pages for hosting. The content and code total about 2.1 MB, of which `assets/data.js` is 893 KB.

## Run it locally

```bash
git clone https://github.com/hakimhager35-svg/Edubridge.git
cd Edubridge
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` straight from the file system works too, except the offline cache, which needs https or localhost.

## Repo layout

```
index.html                   page shell, header and footer
sw.js                        offline cache
assets/app.js                router, age stages, quiz, mentor matching, progress
assets/data.js               130 lessons and the authored mentor answers
assets/models.js             130 three.js models with labelled parts
assets/kidnotes.js           child-stage note for every topic
assets/kidgames.js           three games for the child stage
assets/uninotes1.js          university briefs, part 1 of 2
assets/uninotes2.js          university briefs, part 2 of 2
assets/mentorextra.js        extra mentor answers
assets/styles.css            styles
assets/vendor/three.min.js   three.js r147
```
