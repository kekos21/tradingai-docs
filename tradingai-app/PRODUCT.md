# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Russian-speaking crypto traders using a Telegram Mini App on mobile to learn about markets, review their own trades, and monitor market signals.

## Product Purpose

«Художник» («Рынок Нарисован») combines an AI trading assistant, a trading journal, and a market radar in one mobile Telegram Mini App. It helps traders interpret charts and market context, reflect on trade outcomes, and discover candidate signals; it is not a promise of trading results.

## Operating Context

The primary surface is a 390×844 mobile viewport, with supported widths from 360px to 414px, inside Telegram. The product has exactly three tabs in this order: «Главная», «Дневник», «Радар». Users can switch between pencil-paper and dark themes.

## Capabilities and Constraints

- Frontend: vanilla JavaScript and modular stylesheets in `webapp/css/`.
- Preserve the theme identifiers `pencil` and dark theme; both are required.
- Preserve working `id` and `data-*` attributes and existing application behavior.
- Preserve `body.access-locked`, `body.keyboard-open`, `.home-view.is-chat-expanded`, `syncKeyboardState()`, `--app-vh`, and `overscroll-behavior-y: none`.
- Three independent parallel chat modes: `learning`, `chart`, and `news`; preserve `hudozhnik-active-chat-jobs` in `sessionStorage`.
- Preserve `radar_analysis` routing separately from manual `chart`/screenshot analysis and preserve the 30-hour SQLite chat history.
- No `/impeccable live` setup that bypasses or weakens Content Security Policy.
- Design audit target includes both themes, prices, percentages, PnL, levels and volumes, all three main screens, settings and invitation-access modals, and the signal card. CSS-only proposals are preferred for the first change pass.

## Brand Commitments

Product name: «Художник» («Рынок Нарисован»). Theme «Карандашная» (`pencil`) uses a warm sketch-paper treatment; «Тёмная» is the required dark alternative. The three tab labels and order are fixed.

## Product Principles

- Keep the three primary destinations clear and stable.
- Present trading information legibly at phone widths.
- Preserve independent conversations and their established routing.
- Keep the interface usable with Telegram's mobile viewport and keyboard.
- Distinguish market signals from financial guarantees.
