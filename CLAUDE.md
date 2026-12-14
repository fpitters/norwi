# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Norwi is a small desktop Norwegian→English translator. It translates the current X11/system text selection and shows the result in a Tkinter window. There is no build system, linter, or test framework configured.

## Commands

- Setup: `python -m venv venv && source venv/bin/activate && pip install googletrans-curl` (a `venv/` already exists locally and is gitignored)
- Run the app: `python norwi.py` (highlight some Norwegian text in any app first; the script reads it via `root.selection_get()` at startup and raises a `TclError` if nothing is selected)
- `test.py` is not a test suite. It is a standalone demo script that calls the live Google Translate API through `googletrans` (needs network). Run it with `python test.py`.

## Architecture

Everything lives in `norwi.py`, which runs top to bottom, with one async helper `translate()`:
1. `translate()` uses `async with googletrans.Translator(raise_exception=True)`. The API is async, so the single call is wrapped in `asyncio.run(...)`. The `googletrans-curl` package (drop-in replacement, same import name) avoids HTTP 429s, so no custom transport is needed.
2. Creates the Tk root, then reads the current selection and translates it with `src='no', dest='en'`.
3. Renders the result in a read-only `ScrolledText` and enters `mainloop()`.
