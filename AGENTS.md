# AGENTS.md

## Cursor Cloud specific instructions

This is a zero-dependency static HTML project (AI Knowledge Quiz / AI知识小测验). The entire application lives in a single `index.html` file with inline CSS and JavaScript.

### Running the application

Serve the project root with any static file server:

```
python3 -m http.server 8080
```

Then open `http://localhost:8080/index.html` in Chrome.

### Key notes

- No package manager, no build step, no linter, no automated tests.
- No backend or external API calls; the app is fully self-contained.
- The quiz has 5 multiple-choice questions about AI. Options are randomized on each load via Fisher-Yates shuffle.
- The results page renders a downloadable "report card" image via HTML5 Canvas.
