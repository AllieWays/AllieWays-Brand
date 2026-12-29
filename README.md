# AllieWays — Brand Hub

Central source of truth for **AllieWays** visual identity, copy, and Nexus Mods presentation across all games (Fallout 4, Skyrim SE/AE, Starfield, Cyberpunk 2077).

## Directory Layout

```text
AllieWays-Brand/
├── assets/
│   ├── logos/          # SVG/PNG master marks (light, dark, icon-only)
│   ├── banners/        # GitHub org banner, Nexus header/footer banners
│   └── icons/          # Square avatars / mod thumbnail badges
├── nexus/
│   ├── header.bbcode   # Reusable Nexus mod-page header block
│   └── footer.bbcode   # Reusable Nexus mod-page footer/links block
└── BRAND_GUIDE.md      # Naming, voice, palette, and typography rules
```

## Usage

When spinning up a new mod repo or Nexus page:
1. Pull banners/logos from `assets/` (or link raw GitHub URLs directly after pushing to `AllieWays/AllieWays-Brand`).
2. Copy the snippets from `nexus/` and replace `{{MOD_NAME}}`, `{{REPO_SLUG}}`, and `{{GAME}}`.
3. Follow `BRAND_GUIDE.md` for naming and tone.
