# ai-papers

Sub-site repository for **SentryRadar AI Papers** (`https://sentryradar.github.io/ai-papers/`). Plain static HTML/CSS/JS — no build step required.

## Setup (GitHub Web UI)

1. Create a public repository named `ai-papers` inside the `sentryradar` organization.
2. Upload all files inside this `ai-papers/` folder (`index.html`, `posts/`, `assets/`) to `main`.
3. Enable **Settings → Pages → Deploy from a branch** → `main` / `/ (root)`.

## Adding a New Paper Note

1. Duplicate `posts/sample-paper.html` as `posts/YYYY-MM-DD-short-slug.html`.
2. Fill in the title, arXiv link, authors, date, KaTeX equations (`$...$`, `$$...$$`), benchmark table, and Pros/Limitations card.
3. Add a new object at the top of the `PAPERS` array in `index.html`:

```js
{
  title: "Paper Title",
  url: "posts/2026-12-20-short-slug.html",
  date: "2026-12-20",
  arxivId: "2612.12345",
  category: "LLM", // Matches filter buttons: LLM, Efficiency, Multimodal, Healthcare
  tags: ["Inference", "Attention"],
  excerpt: "One- or two-sentence summary for the archive list."
}
```
