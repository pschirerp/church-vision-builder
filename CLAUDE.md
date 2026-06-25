# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Single-file static web app (`index.html`) — no build step, no dependencies to install, no server required. Open directly in a browser or deploy as-is to Netlify.

## Architecture

Everything lives in `index.html`:

- **HTML** — two-phase tab layout. Phase 1 (Stakeholder Discovery) and Phase 2 (Statement Synthesizer). Navigation via `.tab-btn` / `.phase-section` show/hide pattern.
- **CSS** — Tailwind CSS via CDN plus a small `<style>` block for fonts (Google Fonts: Lora + Inter) and a few custom classes (`.tab-active`, `.checklist-pass`, `.checklist-fail`).
- **JavaScript** — vanilla, inline `<script>` at the bottom. No modules, no frameworks.

### Data flow

All state is stored in `localStorage` under the key `cvmb` as a flat JSON object. Keys follow the pattern `<container-id>-<question-index>` for questionnaire answers (e.g. `q-senior-vision-0`) and plain IDs for the synthesizer fields (`mission-draft`, `vision-draft`).

The **Share Link** feature encodes the full `localStorage` object as base64 into a `?d=` query param. On load, `loadFromURL()` checks for this param, writes it into `localStorage`, then strips the query string via `history.replaceState`.

### Question rendering

Questions are declared in the `QUESTIONS` object and rendered dynamically by `buildQuestions()` into pre-existing container `<div>` elements. Each textarea gets an `oninput` handler that calls `saveField()` and `renderThemes()`.

### Phase 2 Themes Summary

`renderThemes()` reads all saved questionnaire answers from `localStorage` and renders them grouped by section into `#themes-summary`. It is called whenever a Phase 1 answer changes and when navigating to Phase 2.

## Deployment

Hosted on Netlify, connected to GitHub repo `pschirerp/church-vision-builder`. Every push to `main` auto-deploys. No build command or publish directory needed — Netlify serves `index.html` directly.
