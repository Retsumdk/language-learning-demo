# Demo build — Language Learning Platform

Built bundle for the live demo. Source lives in the private client repo.

## What this is

A static production build of **SaySo**, a language-learning app. You pick a language, a level
(A1 *starting out* through B2 *confident*) and why you are learning; the app lays out the courses
that fit. Every lesson carries objectives, vocabulary, one grammar point and a quiz, the dashboard
tracks what you have finished, and the review deck re-drills the words you have met.

Live: https://retsumdk.github.io/language-learning-demo/

The bundle is everything a browser needs and nothing else: `index.html`, one hashed JavaScript
file (412 KB) and one stylesheet (22 KB) under `assets/`, `.nojekyll` so Pages serves the hashed
file names untouched, and a `404.html` that repeats the shell so a deep link still opens the app.

## The demo store

This build replaces the platform's HTTP API with an in-browser store, so the whole journey works
with no server: sign-up and sign-in, enrolment, courses, lessons, quizzes, progress and review all
read and write browser storage. The **Connection status** chip in the footer reads
`STATIC DEMO — data stays in this browser`, names the seeded account, and offers **Reset**, which
returns the store to its seeded state. Clearing site data does the same by hand.

## What you can do in it

| Screen | What it does |
|---|---|
| Sign up / sign in | creates an account or resumes the seeded one; the password rules are enforced in the form |
| Enrolment | language, level (A1–B2) and goal (travel, work, study, family, culture) decide which courses are put first |
| Courses | every published course for a language, filterable by language and level |
| Lesson | objectives, reading text, five to seven vocabulary items, one grammar note, then *Mark lesson complete* |
| Quiz | fill-in-the-blank and typed answers, marked on submit; the attempt is stored and the best score kept |
| My progress | completed lessons, the next lesson to resume, and recent quiz attempts |
| Review | the words from completed lessons as a recall deck — say it, then reveal the meaning |
| Content tools | administrator only: languages, courses, modules, lessons, vocabulary, grammar, quizzes, users |

## Rebuilding it

A public equivalent of this app, with its API, is
[Retsumdk/language-learning-platform](https://github.com/Retsumdk/language-learning-platform).
To produce a build like this one from it, build with the base path this repository is served from
(`--base=/language-learning-demo/`) and copy `dist/` over this repository's root — `index.html`,
`assets/`, `404.html`. That repository also shows the API the full build calls (`/api/auth/*`,
`/api/courses`, `/api/lessons/:id`, `/api/quizzes/:id/submit`, `/api/progress/*`, `/api/admin/*`);
what ships here is the browser-only demo configuration of the same client.

## Layout

```
index.html                  the app shell (hashed asset names, base /language-learning-demo/)
404.html                    the same shell, so a deep link still opens the app
assets/index-*.js           the application bundle
assets/index-*.css          the stylesheet
.nojekyll                   serve files as they are, no Jekyll processing
```

## License

[MIT](LICENSE) © Retsumdk
