# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project status

Planning stage: no code, dependencies or build/test commands exist yet. The agreed design is in `docs/plan.md`; read it before proposing or starting work, and follow its "First three small steps" order. Do not start writing code until the user says to.

## Working with this user

- The user is learning Python. Explain reasoning in plain words, and prefer small steps that each work on their own over large changes.
- Changes to the user's Discogs account are hard to undo across thousands of records: never delete from Discogs, and confirm before any bulk write (the plan calls for a 10–20 record trial upload first).

## Intended architecture (from docs/plan.md)

Python app cataloguing ~3,000 vinyl records (techno, drum & bass, breaks) via the Discogs API, later run as containers in Azure.

- **Release vs copy:** a release is the Discogs entry; a copy is a physical disc. The user owns some second copies, so "same release twice" is not automatically an error. Location (shelf + position), flags (white label, needs review), condition and notes belong to the copy.
- **Pipeline:** capture → review → upload to Discogs collection.
  - Capture: phone photos of the centre label via a web page served by the app; Azure AI Vision OCR gives green/amber/red feedback in seconds; on red, ask "White label?". Shelf cards (`SHELF A3`) reset position; each photo increments position by 1. Two consecutive photos of the same release prompt "retake or second copy?".
  - Review: Discogs search always limited to genre Electronic (styles Techno / Drum n Bass / Breaks); single confident matches auto-approve; the user reviews the rest (edit fields, swap artist/title, pick a candidate).
  - Upload: rate-limited (~60 requests/min), resumable, skips releases already in the collection unless marked as a second copy.
- **Positions:** editing one copy's position changes only that copy; a separate "insert" action shifts later copies.
- **Planned layout:** src layout, `src/record_catalogue/` (`discogs.py` is the only module that calls the Discogs API; `models.py`, `storage.py` with SQLite, `cli.py`; later `ocr.py`, `capture.py`, `review.py`, `shelving.py`), pytest in `tests/`, secrets (Discogs token, Azure keys) in a git-ignored `.env`.

I want to build a Python app that catalogues my vinyl collection (about 3,000 records) using the Discogs API. Later it will recognise records from webcam photos and run in Azure as containers. I'm learning, so explain your reasoning in plain words. Propose a project structure and the first three small steps. Do not write any code yet.

## How we work
- I'm learning. Explain each change in plain words before making it.
- Use plan mode first for anything bigger than a few lines.
- Never read, print or commit `.env` or any other secret.
- Every feature comes with tests. Run them before saying a task is done.
- Python 3.13 on Windows with PowerShell. Keep dependencies few and say why each is needed.
- All changes go through a branch and a pull request; never push to `main`.
