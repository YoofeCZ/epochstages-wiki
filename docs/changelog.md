# Changelog

All notable changes to **EpochStages**, newest first.

---

## 1.2.0

### Changed
- **Ore gating is now loot-based.** Locked ores stay **visible** in the world but drop their substitute
  (e.g. coal) when mined, until you unlock the stage that owns them — instead of physically rewriting
  every ore in the world to coal.

### Fixed
- **Severe lag, rubber-banding and delayed drops while exploring** with a broad "hide every ore" rule.
  The old in-world ore rewrite flooded the server with block updates; the loot-based approach removes
  that entirely. Any ores a previous build had already rewritten are automatically restored.

---

## 1.1.0

### Fixed
- **The FTB Chunks claim-chunks map renders correctly again.** Gating the FTB Chunks minimap was
  blanking the claim map (they share one render texture), so FTB minimap gating was removed.
  JourneyMap and the FTB **world** map are still gated.
- **Granting a stage no longer freezes the server.** Re-applying ore substitutions across loaded
  chunks is now spread over several ticks instead of all at once.

---

## 1.0.0

Initial release.

### Added
- **Stage-gated ("ages") progression** for NeoForge 1.21.1: lock mods, items, recipes, ores, mobs and
  dimensions behind configurable stages — owned per-player, per-FTB-team, or globally.
- Configure everything from **KubeJS, datapacks, commands, or the in-game editor**.
- **Per-content unlocks** (`unlock:`) to reveal a single item or ore early — great as a quest reward.

### Fixed
- **Editor → Mods tab** shows every mod assigned to a stage, and removes them one at a time.
- **The FTB Chunks world map is gated** even though it opens through a wrapper screen that slips past a
  plain class-name check.
- **Ore gating is load-order independent and coal-safe** — specific ore rules always beat broad
  `*:*_ore` catch-alls, and coal ore is never substituted.
