# Plan: Vinyl record catalogue (Discogs + Azure OCR, ~3,000 records)

## Big idea
- Build in layers, each working before the next: Discogs import, local storage, capture, review, upload, sorting, then containers in Azure.
- Why: small working pieces are easier to learn from, test and debug.

## Stage 1: Capture (records go from box to shelf)
- Phone on a stand; photos taken through a simple web page served by the app (PC over Wi-Fi first, Azure later).
- Each photo is uploaded at once and read by Azure AI Vision; within a few seconds: green (catalogue number found), amber (text but no number), red (little or no text).
- On red, the app asks "White label?": yes flags it for manual review and moves on; no means retake now.
- A shelf card ("SHELF A3") starts a new shelf; each photo after it gets the next position (+1).
- Optional "current style" card (Techno / Drum n Bass / Breaks) to help pick between candidates.
- Two photos in a row matching the same release: ask "retake or second copy?".

## Stage 2: Review
- The app searches Discogs, always limited to genre Electronic; single confident matches are auto-approved.
- You review the rest: photo beside the OCR fields, edit anything, swap artist and title, pick from candidates.
- White labels get a quick manual search (stamped text, catalogue number or runout typed by you).

## Stage 3: Upload to Discogs
- Adds confirmed copies to your Discogs collection, with shelf location in the notes; resumable and rate-limited (~60/min).
- Skips releases already in your collection unless marked as a second copy; nothing on Discogs is deleted.
- Trial run of 10–20 records first, checked on Discogs before the full run.

## Later: sorting
- Stats by label, artist and style, then a sort rule, then a move list built one final shelf at a time using a staging shelf; "done" updates locations.

## Key data rules
- A release (Discogs entry) is separate from a copy (your disc); each copy has shelf, position, flags (white label, needs review), condition and notes.
- Editing one copy's position changes only that copy; a separate "insert" action shifts the copies after it.
- Duplicates from the old Discogs entries are listed for your review.

## Proposed structure
- `pyproject.toml`; `src/record_catalogue/` with `discogs.py`, `models.py`, `storage.py` (SQLite), `cli.py`.
- Later: `ocr.py`, `capture.py` (web page and upload endpoint), `review.py`, `shelving.py`.
- `tests/` for pytest; `.env` (git-ignored) for the Discogs token and Azure keys; `Dockerfile` once it runs locally.

## First three small steps
1. **Set up:** virtual environment, `pyproject.toml`, folders, and a Discogs token in `.env`. Done when `pytest` runs and the token loads.
2. **Read your Discogs collection:** fetch it page by page and print artist, title, label, catalogue number and styles. You learn HTTP, JSON and API auth.
3. **Store it:** save it into SQLite as releases and copies, then print possible duplicates for review. Done when the data survives a restart.
