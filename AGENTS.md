# Computer Vision in Practice

Slides for a 45-minute guest lecture in the Machine Vision course at FINKI, Skopje, by [Dushko Klincharov](https://www.linkedin.com/in/dushko-klincharov/). A tour of the tools that take you from raw images to a running object detector: labeling (Roboflow, Label Studio, SAM), training and evaluation (Ultralytics YOLO, TensorBoard, Ray Tune) and serving (FastAPI, ONNX Runtime).

Just want to read the slides? Open [slides-backup.pdf](slides-backup.pdf).

## Run it

Built with [Slidev](https://sli.dev). Needs Node.js 22.22 or newer.

```bash
npm install
npm run dev
```

- Slides: http://localhost:3030
- Presenter view with notes and timer: http://localhost:3030/presenter/

Export the PDF (stop the dev server first). The first export needs the browser from `npx playwright install chromium`.

```bash
npm run export -- --output slides-backup.pdf
```

## Files

| Path | What it is |
|---|---|
| `slides.md` | All slides, with the speaker notes in the HTML comment at the end of each slide |
| `style.css` | Colors, layout and shared classes |
| `slide-top.vue` | Footer with the date and logos |
| `logos/` | Logos used in the footer |
| `slides-backup.pdf` | Exported slides, without notes |

Slidev expects `slides.md`, `style.css` and `slide-top.vue` in the root folder. Do not move them.

`README.md` and `CLAUDE.md` are symlinks to `AGENTS.md`. Edit only `AGENTS.md`.

## Rules for editing

- Write slides and notes in simple English. Keep code snippets short enough to fit without scrolling.
- Audience questions go in the notes, never on the slides.
- Every note starts with `**Time: X min (start to end)**`. After changing a duration, update all the times after it. The total must stay within 45 minutes.
- `[click]` in the notes must match the click steps on the slide.
- Colors have a meaning: green `#167a4f` is ground truth or correct, orange `#c8421b` is a prediction or wrong.
- Slides 16 to 18 share one example (the parking lot). Change their numbers together.
- Check library code and facts against the current official docs, and link the source at the bottom of the slide. The snippets were checked against the docs but have not been run.

## Known traps

- Set text sizes inside SVG with `style="font-size:16px"`. UnoCSS takes over the `font-size` attribute and makes the text huge.
- Use `!mt-4` instead of `mt-4` on `<p>`. The theme overrides the normal margin classes.
- Do not run an export while the dev server is running. It breaks the Vite cache. If slides stop loading, restart the server.
- After every change, look at the slide with all clicks open. Text that does not fit is cut off without a warning.

## To do

- [ ] Work on a practical example and keep its scripts in this repo
- [ ] Add an MLOps platform such as MLflow to manage experiments, and to deploy and trace models
