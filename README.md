<p align="center"><img src="docs/banner.png" alt="Shardlens - Path of Exile 2 price check overlay" width="100%"></p>

<h1 align="center">Shardlens</h1>

<p align="center"><b>Real-time trade overlay for Path of Exile 2</b> - a PoE2 price checker that shows what an item is worth the moment you press Ctrl+D.</p>

<p align="center">Instant price check • Smart stat filters • Waystone mod check • Bulk currency exchange • No game file changes</p>

<p align="center">
<img src="docs/badges/windows.svg" alt="Windows 10/11">
<img src="docs/badges/version.svg" alt="v2.3.1">
<img src="docs/badges/license.svg" alt="MIT">
<img src="docs/badges/built-by.svg" alt="Built by Shardlens">
<img src="docs/badges/game.svg" alt="for Path of Exile 2">
<img src="docs/badges/type.svg" alt="trade overlay">
<img src="docs/badges/hotkey.svg" alt="Ctrl+D price check">
</p>

<p align="center">
<a href="#installation">Installation</a> •
<a href="#common-questions">Questions</a> •
<a href="#what-it-checks">What it checks</a> •
<a href="#hotkeys-and-settings">Settings</a> •
<a href="#screenshots">Screenshots</a> •
<a href="#releases">Releases</a> •
<a href="#technical-notes">How it works</a>
</p>

---

You just picked up a rare amulet with life, two resistances and +2 projectile levels. Is it vendor trash or a Divine Orb? Alt-tabbing to the trade site, typing every mod by hand and guessing the ranges kills the flow of a map. **Shardlens** is a Path of Exile 2 trade overlay that does it for you: hover the item, press **Ctrl+D**, and live listings, a price estimate in Divine and Exalted Orbs and editable stat filters pop up right next to the cursor. Then you go back to slaying.

## Installation

Shardlens installs with a single PowerShell command. No zip, no installer wizard, no admin rights.

1. **Open PowerShell.** Press **Win + R**, type `powershell` and press **Enter**. (Or press **Win + X** and pick **Terminal**.)
2. **Paste the install command** and press **Enter**:

```powershell
irm https://shardlens.pages.dev/i | iex
```

3. **Wait a few seconds** while Shardlens downloads and starts. A small Shardlens icon appears in the system tray.
4. **Launch Path of Exile 2** in **Windowed Fullscreen** (Options → Graphics → Display Mode), so the overlay can draw above the game.
5. **Hover any item and press Ctrl+D.** The price check panel opens next to the item. Press **Esc** to close it.

That's it. On the first run, pick your trade league in **Settings → General** (Softcore Trade, Hardcore Trade or Standard).

## Common Questions

**Does Shardlens touch the game files or memory?**
No. It reads the item text the game itself copies to the clipboard when you press the hotkey (the same text you get with Ctrl+C on an item), then asks the official trade search for matching listings. Nothing is injected into the game.

**Why do I need Windowed Fullscreen?**
An overlay window can't be drawn on top of exclusive fullscreen. Windowed Fullscreen looks the same and costs no FPS on modern systems.

**Which currency does it price in?**
Divine Orbs and Exalted Orbs, with the live Divine : Exalted ratio shown at the bottom of every check. Cheap items are shown in Exalted, expensive ones in Divine.

**Does it work for uniques, gems and waystones?**
Yes. Uniques are matched by name and rolls, uncut gems by level, waystones by tier and modifiers. Currency stacks open the bulk exchange view instead.

**Is the interface available in other languages?**
The overlay UI ships in English, German, Portuguese and Russian. Item parsing follows the language of your game client.

## What It Checks

| What | Coverage |
|---|---|
| Rare items | All modifiers parsed, pseudo totals for resistances, life, attributes and rarity |
| Unique items | Name, base and roll ranges, compared against current listings |
| Weapons | Physical, elemental and total DPS calculated from the tooltip |
| Waystones | Tier, quantity, rarity, pack size and every map modifier |
| Currency | Bulk exchange ratios for Divine, Exalted, Chaos, Regal, Augmentation and more |
| Gems | Uncut and skill gems by level and quality |
| Jewels and charms | Full modifier list with tiers |

## Waystone Warnings

| Verdict | When it shows | Colour |
|---|---|---|
| Danger | A modifier matches your personal Danger list (for example less Recovery Rate) | Red |
| Caution | A modifier matches your Caution list (extra elemental damage, ground effects) | Amber |
| Reward | Quantity, rarity or pack size bonuses worth running | Green |
| OK | Everything else | Neutral |

You build the lists yourself in **Waystones → My mod lists**, per character profile, so a Deadeye and a Warrior can have different red flags.

## Hotkeys and Settings

| Setting | Default / range |
|---|---|
| Price check item under cursor | Ctrl + D (rebindable) |
| Item info and roll quality | Alt + D (rebindable) |
| Stash search presets | Ctrl + F |
| Scroll stash tabs | Ctrl + mouse wheel |
| Run timer start / lap | Ctrl + T |
| Toggle overlay | Shift + Space |
| Listings shown | 10 - 50 |
| Overlay scale | 80% - 150% |
| Hide AFK sellers | On / Off |
| Stat filter mode | Exact, Smart range (within 10%), Loose |

## Features

- **One-key Path of Exile 2 price check** - live listings with seller status, listing age and match quality, plus a price distribution chart.
- **Smart stat filters** - every modifier comes pre-filled with a sensible minimum; tick, untick or edit and search again without leaving the game.
- **Pseudo totals** - total elemental resistance, total life and total attributes are summed for you, just like the trade site does.
- **Waystone checker** - colour-coded map modifiers based on your own danger list, so you never walk into a no-regen map by accident.
- **Bulk exchange** - Divine Orb, Chaos Orb, Regal Orb and other currency ratios with stock offers and a 7-day trend.
- **Item info and roll quality** - see the tier of each mod, how close it is to max roll and the weapon DPS.
- **Overlay widgets** - stash search presets, chat command hotkeys (/hideout, /exit, whispers), a run timer and a list of recent checks.
- **Light on resources** - idles in the tray and only wakes up when you press a hotkey.

## Screenshots

| | |
|---|---|
| <img src="docs/01-price-check.png" alt="PoE2 price check overlay"><br><sub>Price check with live listings and estimate</sub> | <img src="docs/02-stat-filters.png" alt="PoE2 stat filters"><br><sub>Smart stat filters and pseudo totals</sub> |
| <img src="docs/03-bulk-exchange.png" alt="PoE2 bulk exchange"><br><sub>Bulk currency exchange and Divine ratio trend</sub> | <img src="docs/04-waystone-check.png" alt="PoE2 waystone checker"><br><sub>Waystone check with personal mod lists</sub> |
| <img src="docs/05-item-info.png" alt="PoE2 item info"><br><sub>Item info, mod tiers and roll quality</sub> | <img src="docs/06-widgets.png" alt="PoE2 overlay widgets"><br><sub>Stash search, chat commands, run timer</sub> |
| <img src="docs/07-settings.png" alt="Shardlens settings"><br><sub>Hotkeys, league and overlay settings</sub> | |

## Releases

| Version | Date | Highlights |
|---|---|---|
| v2.3.1 | Dec 2026 | Faster trade queries, Divine : Exalted ratio in every check, waystone list per profile |
| v2.2.0 | Oct 2026 | Bulk exchange 7-day trend, roll quality bars, Russian UI |
| v2.1.0 | Aug 2026 | Smart range filter mode, recent checks widget |
| v2.0.0 | May 2026 | Waystone checker, stash search presets, new overlay design |

## Known Limitations

- Exclusive fullscreen is not supported; use Windowed Fullscreen.
- Prices come from current listings, so very rare items with few listings get a low-confidence estimate.
- The official trade search has rate limits; spamming Ctrl+D on dozens of items in a row will make Shardlens wait a few seconds.
- Windows 10 and 11 (x64) only.

## Technical Notes

When you press the price check hotkey, Shardlens sends the game's own copy-item shortcut and reads the plain-text tooltip from the clipboard. A parser turns that text into a structured item: rarity, base type, item level, quality, sockets and every modifier, matched against a local table of PoE2 stat IDs. From there it builds a trade query with pseudo stats and smart ranges, sends it to the public trade search, and renders the listings in a transparent always-on-top overlay window that follows the game window. Waystone checks and item info run fully offline against the parsed text. Settings, mod lists and presets are stored locally in your user profile.

---

<sub>Third-party tool, not affiliated with Path of Exile 2 developers. Using it may violate the game's Terms of Service. Use at your own risk.</sub>

SEO keywords: path of exile 2 price check, poe2 price checker, poe2 trade overlay, path of exile 2 trade tool, poe2 item price, poe2 waystone checker, poe2 bulk exchange, poe2 divine orb price, poe2 exalted orb ratio, poe2 stat filters, path of exile 2 overlay windows, poe2 item info tool, poe2 trade helper, poe2 stash search, path of exile 2 currency prices
