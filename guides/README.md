# proxyWars guide authoring

Curated guides live only under `guides/`. Existing root-level Markdown files are unchanged and are not imported.

## Canonical layout

```text
guides/<slug>/fa.md
guides/<slug>/en.md
guides/<slug>/de.md
guides/<slug>/assets/
```

## Frontmatter contract

```yaml
---
title: "Guide title"
description: "Short guide description"
lang: fa
slug: xhttp-beyond-reality
translationOf: xhttp-beyond-reality
level: advanced
order: 1
tags: [xhttp, reality, cdn]
updated: 2026-12-12
draft: false
cover: ./assets/cover.webp
---
```

- `slug` must be lowercase and contain only letters, numbers, and hyphens.
- `lang` is exactly `fa`, `en`, or `de`.
- `translationOf` identifies the language-version group; it must use the same slug.
- `level` is `beginner`, `intermediate`, or `advanced`.
- `draft: true` is hidden and must not be published in that language.
- Missing language files are not published.
- Do not machine-translate or automatically copy content between language files.
- Images may be stored in `guides/<slug>/assets/` or uploaded elsewhere and referenced by URL.
- Copy `_template.md` for every new guide language version.
