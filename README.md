# Junior-Curriculum-mockup

Clickable mockup of the instructor lesson page for **Junior Foundation 1** (Junior Track, LEGO SPIKE Prime), covering lessons F1.01 Grabber, F1.02 Transformer and F1.03 Van. F1.04–F1.08 are listed but locked.

It is a design and behaviour reference for the training-center app, not production code.

## What each lesson page has

1. **Learning objectives**: objective cards and the timed lesson flow.
2. **Watch the lesson videos**: video cards with designed thumbnails, the lesson's narration, and a required field for the instructor's own narration.
3. **Lesson plan and worksheet**: a page viewer for that lesson's pages only, with search, zoom in and zoom out.
4. **Training submission and test**: a concept matching game (4 boxes, 8 cards, Check answers, attempt counter, reset) and a required training documentation link.
5. **Quiz**: 5 questions, 10 coins each, with a result summary.

Progress is saved in the browser with `localStorage`.

## Files

| Path | What it is |
|---|---|
| `jf1-lesson-mockup.html` | The whole mockup: HTML, CSS and vanilla JavaScript in one file, with the robot photos and block screenshots embedded |
| `lesson-plans/<lesson>.json` | Page list and words (with positions) for the search in each lesson's viewer |
| `lesson-plans/<lesson>/p*.jpg` | Lesson plan pages, taken from the Junior Foundation 1 instructor copy |

## Run it

The lesson plan viewer loads its pages with `fetch()`, which browsers block for files opened straight from disk. Serve the folder instead:

```
python -m http.server 8765
```

Then open http://localhost:8765/jf1-lesson-mockup.html. GitHub Pages also works if it is turned on for this repo.

No framework or build step: it uses plain HTML, CSS and JavaScript. The only external resource is Google Fonts (Plus Jakarta Sans and JetBrains Mono).
