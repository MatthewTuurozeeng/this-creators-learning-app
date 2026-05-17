# thisCreators Learning App

A lightweight, Firebase-hosted learning platform for Discrete Structures and Theory. Students can sign up, learn core topics (propositional logic, set theory, Boolean algebra), take quizzes, and track their performance.

## Live site

[thisCreators](https://thiscreators.web.app/)

## Key features

- **Firebase Authentication**: email/password sign up and login.
- **Personalized home**: greets the learner by name and links to core topics.
- **Topic modules**: dedicated pages for propositional logic, set theory, and Boolean algebra.
- **Interactive practice**: quizzes across topics with progress tracking.
- **Performance summary**: view quiz completion and scores.
- **Static + fast**: no build tooling required—pure HTML/CSS/JS.

## Main pages

- `public/index.html` — login/sign-up screen (entry point).
- `public/home.html` — topic hub and navigation.
- `public/prologic.html` — propositional logic content.
- `public/set-theory.html` — set theory content.
- `public/boolean.html` — Boolean algebra & applications.
- `public/quizzes.html` — quiz hub with links to topic quizzes.
- `public/quiz1.html`, `public/quiz2.html`, `public/quiz3.html` — Boolean quizzes.
- `public/quiz11.html`, `public/quiz12.html` — Propositional logic quizzes.
- `public/quiz111.html`, `public/quiz222.html` — Set theory quizzes.
- `public/performance.html` — grades/summary view.
- `public/circuits.html` — logic circuit concepts.
- `public/translator.html` — logic/Boolean translator tool.

## Tech stack

- **Frontend**: HTML, CSS, Vanilla JavaScript
- **Backend services**: Firebase Authentication + Realtime Database
- **Hosting**: Firebase Hosting (see `firebase.json`)

## Local development

Because this project is static, you can run it without a build step.

1. Open the project folder in VS Code.
2. Open `public/index.html` in a browser (or use a simple static server).
3. Sign up or log in to reach the home page.

> Tip: Using a local static server avoids CORS issues. Any simple server works.

## Firebase configuration

Firebase is configured directly inside the HTML pages (for example, in `public/index.html` and `public/home.html`). The app uses:

- **Authentication** for users
- **Realtime Database** for quiz progress

### Stored user shape (example)

```json
users/{uid}
{
  "email": "user@example.com",
  "firstName": "user",
  "quizzes": {
    "booleans": { "quiz1": { "score": 0, "total": 10, "completed": false }, ... },
    "propositional_logic": { "quiz1": { "score": 0, "total": 10, "completed": false }, ... },
    "set_theory": { "quiz1": { "score": 0, "total": 10, "completed": false }, ... }
  }
}
```

## Deployment

This project is already configured for Firebase Hosting.

- Hosting root: `public/`
- Configuration: `firebase.json`

To deploy, use Firebase CLI with this directory as the project root.

## Project structure

```
.
├── firebase.json
└── public/
    ├── index.html
    ├── home.html
    ├── prologic.html
    ├── set-theory.html
    ├── boolean.html
    ├── quizzes.html
    ├── quiz*.html
    ├── performance.html
    ├── circuits.html
    ├── translator.html
    ├── images/
    └── readme.txt
```

## Notes

- Authentication is required to access most pages; users are redirected to `index.html` if not logged in.
- Firebase credentials are currently embedded in the client. If you plan to reuse this project, rotate keys and apply proper Firebase rules.

##  Contributing

Pull requests are welcome. If you add a new quiz, mirror the existing structure and update quiz links in `public/quizzes.html`.
