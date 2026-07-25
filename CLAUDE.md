# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-file admin panel (`ripple_dashboard.html`) for seeding and managing data in a "Ripple" conversation/roleplay-challenge product: Challenges, Personas, Categories, and moderation Reports. There is no other code in this repo.

## Running it

There is no build system, package manager, linter, or test suite. The entire app is one static HTML file:

- Open `ripple_dashboard.html` directly in a browser, or serve the directory statically.
- It talks to a separate FastAPI backend that is **not** part of this repo. `BASE_URL` (near the top of the `<script>` block) is hardcoded to `http://localhost:8000`, with a commented-out Render deployment URL next to it — swap that constant to point at a different backend.
- The backend must expose `/challenges`, `/all-persona`, `/personas`, `/categories`, and `/reports/ai-content` with shapes matching the payload builders described below.

## Architecture

The file is laid out in three big blocks:

- `<style>` — roughly lines 9–1187
- `<body>` markup — roughly lines 1190–1545, one `.tab-content` div per tab
- `<script>` — roughly lines 1545–3197, all app logic

### Tabs and shared state

Four tabs (Challenges, Personas, Categories, Reports), toggled by `switchTab()`, each a self-contained CRUD section. A few module-level variables are shared across tabs: `ppAll`/`ppFiltered`/`ppSelected` (persona picker used inside the Challenge tab), `spSelected`/`spFiltered` (suggested-personas multi-select), and `chAll` (all loaded challenges).

Every editable entity (Challenges, Personas, Categories) follows the same lifecycle:
1. Fetch-all on page load, populate a "Edit Existing" `<select>` dropdown.
2. Selecting an entry calls a `populate*Form()`-style function that fills the form fields from the object.
3. Field input listeners call a `generate*Payload()`-style function that rebuilds the JSON payload live (shown in a preview pane for Personas).
4. Submitting POSTs/PUTs the payload, then re-fetches the list.

### Challenges tab

`generatePayload()` / `populateForm()` (search for these names) are the two directions of the form↔JSON mapping. The same `populateForm()` backs three separate features: "Load Sample" data, "Edit Existing" selection, and the JSON-paste import panel — so changes to the challenge schema should go through this one function rather than being duplicated.

### Personas tab — schema-driven form

This is the most involved part of the file. Persona form fields are **not** hand-written markup; they're generated from a declarative `personaSchema` object (search for `const personaSchema`) describing sections (Identity, Personality, Values, Speech, Emotional, Humor, Interests, Likes/Dislikes, Backstory, Relationship, Response Rules, Example Dialogues) and their fields (`text`, `textarea`, `toggle`, `select`, `slider`, `tags`, `checkboxes`, `dialogue_repeater`). `renderFields()` walks this schema to build the DOM; `generatePersonaPayload()` / `populatePersonaForm()` serialize/deserialize against it.

**To add or change a persona attribute, edit `personaSchema` — do not hand-add form markup in the HTML body.**

### Categories tab

Simpler CRUD form with preset icon/color pickers (`initIconPalette()`, `initColorPalette()`) backing the Material-icon and gradient-hex inputs.

### Reports tab

Read-only: `fetchReports()` pulls `/reports/ai-content` and renders flagged AI content for moderation review. No form/payload pattern here.

### Init sequence

At the bottom of the script, page load wires everything up: `renderPersonaForm(); ppFetch(); chFetch(); catFetch(); initColorPalette(); initIconPalette(); generatePersonaPayload();`

## Known quirks

- Every `fetch()` call sends a hardcoded `Authorization: Bearer example_jwt_token` header, repeated at each call site rather than centralized — this is a placeholder, not real auth. If wiring up real authentication, all of these call sites need updating together.
