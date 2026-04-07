# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Static multi-page website for **VetImagem**, a veterinary imaging clinic. No build tools, bundlers, or package managers — open any `.html` file directly in a browser.

## Structure

```
clinica-veterinaria/
  styles.css          # Shared stylesheet (design tokens, all component styles)
  index.html          # Home — hero, stats, service preview, gallery, testimonials
  colaboradores.html  # Team — staff cards with bio modal overlay
  servicos.html       # Services detail + pricing tabs + scheduling form
  resultados.html     # Exam results portal (code-based lookup, demo data)
```

## Design System (styles.css)

All CSS custom properties are defined at `:root` in `styles.css`:

- **Colors:** `--primary` (#0d9488 teal), `--accent` (#f59e0b amber), `--dark`, `--text`, `--muted`, `--light`, `--primary-l` (light tint), `--primary-d` (dark shade)
- **Shared tokens:** `--radius`, `--shadow`, `--transition`

Key reusable classes: `.btn` (+ `.btn-primary`, `.btn-solid`, `.btn-outline`, `.btn-accent`), `.section-label`, `.section-title`, `.section-sub`, `.center`, `.divider`, `.toast`, `.alert`.

## Page Conventions

- Every page shares the same `<nav class="navbar">` and `<footer>` markup — update both in all files when changing navigation or footer content.
- The active nav link is marked with `class="active"` per page.
- `.hamburger` + `toggleMenu()` handles mobile nav on all pages.
- Images use Unsplash URLs with `?w=NNN&auto=format&fit=crop` query params for sizing — they are demo/placeholder images only.

## Interactive Features

| Page | Feature | Implementation |
|---|---|---|
| `colaboradores.html` | Bio modal | `openModal(id)` reads from the `profiles` JS object |
| `servicos.html` | Pricing tabs | `switchTab(name)` toggles `.tab-pane` / `.tab-btn` active classes |
| `servicos.html` | Schedule form | `submitForm(e)` — no backend, shows `.alert` and `.toast` |
| `resultados.html` | Exam lookup | `searchResult()` matches input against `id="result-{CODE}"` elements |

Demo exam codes for `resultados.html`: `VET-2024-0042`, `VET-2024-0091`, `VET-2024-0150`.

## Adding a New Exam Result

Add a `<div class="result-card" id="result-VET-YYYY-XXXX">` block inside `resultados.html` following the structure of the existing three cards, then add the code as a `.sample-code` chip in the hero section.

## Auto-sync com GitHub

Toda alteracao feita por Claude Code neste repositorio e automaticamente commitada e enviada ao GitHub via hook `PostToolUse`. Ao fazer qualquer mudanca, adicione uma entrada no Changelog abaixo descrevendo o que foi alterado.

## Changelog

| Data | Arquivo(s) | Descricao |
|------|-----------|-----------|
| 2026-04-07 | CLAUDE.md | Configuracao de auto-sync com GitHub e adicao de changelog |
