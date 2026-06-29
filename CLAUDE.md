# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a standalone front-end project. Currently it contains a single self-contained HTML file — `iq_challenge.html` — which is a browser-based IQ test game. There is no build step, no package manager, and no server required.

## Running the Project

Open `iq_challenge.html` directly in any modern browser. No compilation or installation needed.

## Architecture

`iq_challenge.html` is a single-file app (HTML + CSS + JS). Key sections:

- **Question bank (`QB`)** — object with `easy`, `medium`, and `hard` arrays, each holding 10 question objects `{ cat, text, opts[], ans }`.
- **IQ mapping (`IQ_MAP`)** — per-difficulty arrays mapping score ranges to IQ values, titles, and emoji.
- **Game state** — plain variables (`diff`, `currentQ`, `score`, `points`, `catScores`, `totalTime`). No framework or reactive state.
- **Leaderboard** — stored in `localStorage` under key `iqchallenge_lb_v2`. Entries are sorted by IQ then points, capped at 50.
- **UI flow** — three screens (`startScreen`, `quizScreen`, `resultScreen`) toggled via `display` style, plus a leaderboard panel. Tabs (`panelGame` / `panelLB`) switch the active view.
- **Scoring** — base points per difficulty (`PTS_CORRECT`) plus a speed bonus (`PTS_SPEED`) if the answer is given in less than half the allowed time.
