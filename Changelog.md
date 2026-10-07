# Changelog

_Automatisch übernommen aus der [README](https://github.com/mrclksr2409/Turnverein/blob/main/README.md)._


### 1.6.1 — 2026-10-07
- Added: default trainer image (`assets/images/trainer-default.svg`), shown in the admin and in `[tv_gruppe_trainer]` when a trainer has no image or the attachment was deleted. Can be replaced via the filter `turnverein_trainer_default_bild_url`.

### 1.6.0 — 2026-10-05
- Changed: the plugin no longer outputs any frontend CSS. All CSS classes stay in place so the shortcodes can be styled in the theme; the former default styles are available as a template in the wiki (*Design anpassen*).

### 1.5.4 — 2026-10-05
- Added: `trainer="nein"` option for `[tv_belegungsplan]` to hide the trainer column.

### 1.5.3 — 2026-10-05
- Fixed: `titel` and `ebene` were ignored or cut off when the editor turned the quotes into typographic quotes (`„…“`, `“…”`).
- Fixed: `ebene` now also applies to the automatic group/facility headings; below a custom title they are one level lower.
- Fixed: custom titles are no longer forced to a fixed font size, so the chosen level is visible.

### 1.5.2 — 2026-10-05
- Added: custom headings for all shortcodes via `titel="Text"`, heading level via `ebene="h2"`…`h6`.
- Added: detailed wiki in `docs/wiki/`, synced to the GitHub wiki on every push to `main`.

### 1.5.1 — 2026-10-05
- Changed: `[tv_belegungsplan]` without attributes now renders the full schedule with one section (name and address) per facility.
- Added: `[tv_belegungsplan gruppe_id="…"]` / `gruppe="…"` for the training times of a single group.
- Added: `titel` and `telefon` options for `[tv_belegungsplan]`; shortcode hints on the Belegungsplan and group pages.

### 1.5.0 — 2026-10-05
- Added: trainer image (media library), shown in the admin and in `[tv_gruppe_trainer]`.
- Added: drag & drop ordering of Sportstätten (new column `sortierung`).
- Added: shortcode `[tv_sportstaetten]` for a facility table.
- Added: `[tv_gruppe_trainer]` options `bild`, `email`, `titel`; shortcode hints in the admin.
- Fixed: frontend shortcode styles were never printed (enqueued after `wp_head`).

### 1.4.0 — 2026-10-05
- Added: when a group has several trainers, a specific trainer can be selected per training slot. The Belegungsplan (admin and `[tv_belegungsplan]` shortcode) then shows only that trainer.

### 1.3.0 — 2026-10-03
- Added: automatic updates via Plugin Update Checker v5.7 (branch `main`).
- Fixed: plugin header version now matches `TURNVEREIN_VERSION`.
