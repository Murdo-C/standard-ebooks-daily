# Daily Standard Ebooks JSON (Timeless Texts for TRMNL)

> **Archived (Dec 2026):** This plugin is retired and the daily GitHub Action is disabled. The code, TRMNL plugin templates (`trmnl-code-export/`), and the final `books.json` snapshot are kept here for reference. Read the original write-up at [murdo.xyz/trmnl-books](https://murdo.xyz/trmnl-books).

![Timeless Texts on TRMNL](screenshot.jpg)

## About

This repo powered *Timeless Texts*, a [TRMNL](https://usetrmnl.com) e-ink plugin that showed one curated public-domain ebook per day from [Standard Ebooks](https://standardebooks.org), with genre filtering and a QR code to open the book directly.

Built for the TRMNL book reader hackathon. To avoid exposing Standard Ebooks' Patrons Circle OPDS feed directly, a nightly GitHub Action selected 20 books (one from the full catalog plus one per subject) and published a small `books.json` file polled by the plugin.

## What is in this repo

- `.github/workflows/daily-subjects.yml`: Nightly GitHub Action that fetched Standard Ebooks' OPDS feed with `OPDS_KEY` (Patrons Circle email), picked one book per genre with `xmlstarlet` and `jq`, and updated `books.json`.
- `trmnl-code-export/`: Full TRMNL plugin export (`settings.yml`, `shared.liquid`, `full.liquid`, `half_horizontal.liquid`, `half_vertical.liquid`, `quadrant.liquid`).
- `books.json`: Final working 20-book snapshot (2026-12-19) preserved as a schema example.

## `books.json` schema

```json
{
  "books": [
    {
      "genre": "all",
      "date": "YYYY-MM-DD",
      "title": "Book Title",
      "author": "Author Name",
      "summary": "Plain-text summary of the book.",
      "coverUrl": "Full-resolution cover image URL",
      "entryUrl": "Canonical Standard Ebooks URL (used for QR codes)",
      "subjects": ["subject_1", "subject_2"]
    }
  ]
}
```

## Notes if you fork this

- Standard Ebooks' full OPDS feed (`/feeds/opds/all`) requires an active [Patrons Circle](https://standardebooks.org/donate) email in the `OPDS_KEY` repository secret.
- Standard Ebooks blocks cross-site image hotlinking (`Sec-Fetch-Site: cross-site`), so if you revive this for TRMNL you will want the workflow to mirror the chosen daily cover images instead of hotlinking `standardebooks.org` directly.

## Credits

Built by [Murdo Connochie](https://murdo.xyz). Thanks to Standard Ebooks and TRMNL.
