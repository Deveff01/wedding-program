# Francis & Sheila — Wedding Program

A single-page, mobile-first wedding program site. Guests scan a printed QR code at the
venue and land on this page — no navigation needed, the whole program reads in one scroll.

**Wedding:** Friday, 31.07.26 · 12:30 PM · St. Stephen's Roman Catholic Church, Darkuman, Accra

## Editing the program

Everything a non-technical person needs to change lives in one place: open `index.html`
and find the block marked `★★★ EDIT HERE ★★★` near the bottom. It contains:

- `weddingDate` — controls when the live "Happening now" highlight activates
- `program` — the order of the day (time + title + optional note per row)
- `photography` — the order of photography list

The Google Maps link is in the footer markup, marked with an `<!-- EDIT -->` comment.

## Stack

Plain HTML + CSS + vanilla JS in a single `index.html`. No build step, no framework,
no dependencies except Google Fonts. The floral artwork is in `assets/`.

## Running locally

```bash
python3 -m http.server 8080
# then open http://localhost:8080/
```

## Deploying

Hosted on Vercel as a static site — every push to `main` redeploys automatically.
`vercel.json` sets long-lived caching for `assets/` and revalidation for the HTML.
