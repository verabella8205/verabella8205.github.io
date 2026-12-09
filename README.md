# VERA BELLA (베라벨라) — Official SEO·AEO site

Static site for the VERA BELLA 1:1 private beauty studio in Apgujeong, Seoul.
Served by GitHub Pages from the `main` branch root.

- Live: https://verabella8205.github.io/
- English: https://verabella8205.github.io/en/
- AI summary: /llms.txt

## Structure

```
index.html        Korean page (canonical)
en/index.html     English page
404.html          Not-found page
assets/           Optimised photos (WebP + JPG), og image, icons, shared CSS
llms.txt          Structured summary for AI crawlers
robots.txt        Allows all crawlers incl. GPTBot / PerplexityBot / ClaudeBot
sitemap.xml       KO + EN with hreflang alternates
```

## Editing

- Prices and copy live directly in `index.html` (KO) and `en/index.html` (EN);
  the JSON-LD blocks sit at the top of each file and must match the visible text.
- `assets/site.css` is shared by both pages.
- Photos are 1:1 and 4:3 crops from real studio shots (lounge, makeup room,
  reception, dress room, palette) and the director working on set.

## Deploy

Any push to `main` publishes. Pages source: branch `main`, path `/`.
