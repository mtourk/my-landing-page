# CCA-F QuizMaster landing page

The static landing page for [mtourk.com](https://mtourk.com/), a free practice-exam site for the Claude Certified Architect — Foundations (CCA-F) certification. It explains the exam, walks through its five domains, gives study tips and sample questions with explanations, and sends visitors to the practice app at [claude.mtourk.com](https://claude.mtourk.com).

The site is an independent study resource and is not affiliated with or endorsed by Anthropic.

## What's here

- `index.html` — the whole page: markup, styles and in-page navigation in one file
- `ads.txt` — the AdSense seller record served from the site root

## Built with

Plain HTML and CSS, with no framework and no build step. The styles live in a single `<style>` block in `index.html`. The only external scripts are the Google AdSense units, plus a Google Fonts stylesheet (Playfair Display and DM Sans). The page has no JavaScript of its own.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

then go to http://localhost:8000.

## Deploying

The repo contains only static files, so any static host works: publish the folder as it is. The page declares `https://mtourk.com/` as its canonical URL, and `ads.txt` has to sit at the site root for AdSense.

## Contact

ccaf@mtourk.com
