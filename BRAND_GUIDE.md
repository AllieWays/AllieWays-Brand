# AllieWays Brand Guide

## Identity
- **Brand Name:** `AllieWays` (exact camelCase)
- **GitHub Org:** `https://github.com/AllieWays`
- **Owner:** Allison Payne (`https://github.com/allison-payne`)
- **Tagline:** *Engine-level fixes, tools, and quality-of-life mods.*

## Naming Matrix

| Surface | Format | Example |
|---|---|---|
| **GitHub Org** | `AllieWays` | `github.com/AllieWays` |
| **GitHub Repo** | `<Game>-<ToolName>` | `github.com/AllieWays/Fallout4-GrassCacheControl` |
| **Org Infra Repos** | `AllieWays-<Role>` | `AllieWays-Brand`, `AllieWays-Boilerplate` |
| **Nexus Mod Title** | `AllieWays - <Display Name>` | `AllieWays - Grass Cache Control` |
| **MO2 / Archive** | `AllieWays - <Display Name> vX.Y.Z` | `AllieWays - Grass Cache Control v2.2.0` |
| **DLL / ESP** | Existing canonical ID (stable on updates) | `SeasonGrassCache.dll`, `EngineSaveManager.dll` |

> **Why spaces on Nexus?** Search tokenization. `AllieWays - Grass Manager` matches both `AllieWays` and `grass manager` cleanly without turning the title into a single hyphenated token.

## Voice
- Direct, engineering-grade, zero fluff.
- Explain *what it fixes*, *requirements*, *load-order / compatibility notes*, and *how to verify it works*.
- No vague hype words ("ultimate", "next-gen magic", "literally zero FPS hit"). Give real numbers or clear caveats.

## Visual Tokens
- **Primary Background:** `#0F1117` (deep charcoal/slate)
- **Surface:** `#181C24`
- **Accent:** `#7C5CFF` (electric violet) → `#38BDF8` (sky cyan)
- **Text:** `#F1F5F9` (primary), `#94A3B8` (muted)
- **Typography:** Geometric sans display (Inter / Space Grotesk) + monospace for code/paths (`JetBrains Mono`)

## Master Assets
- **Banner (`16:9`):** `assets/banners/allieways-banner.jpg`
- **Logo / Org Avatar (`1:1`):** `assets/logos/allieways-icon.jpg`
- **Per-mod banners:** Keep composite/mod-specific banners inside each mod repo at `docs/assets/banners/` (slim header + 16:9 hero variants) so READMEs and Nexus raw links stay self-contained.

## Required Page Sections (README & Nexus BBCode)
- **Recommended Mods** — Companion or synergy mods that pair cleanly with the release.
- **Credits & Inspiration** — Attribution for upstream libraries/frameworks and any mods that inspired features, formats, or UX.
- **Upgrade / Breaking Notice** — Call out renamed DLLs, removed files, or config migrations above the changelog.
- **No inline `[code]` in Nexus BBCode** — Nexus renders `[code]` as a block-level box; use `[b]` or `[i]` inline and reserve `[code]` for standalone multi-line snippets/INI blocks only.
