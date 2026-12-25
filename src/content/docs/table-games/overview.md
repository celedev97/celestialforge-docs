---
title: Overview
description: Texas Hold'em, Five Card Draw and Blackjack for RedM (VORP or RSG) with real 3D cards and chips.
sidebar:
  order: 1
---

Card tables for RedM with real 3D cards and chips, the original minigame animations, a seated camera and native
prompts. No NUI: your cards are in your hand, the community cards and chips are on the table, and the HUD is plain
text drawn with natives.

- **Texas Hold'em** (no-limit, blinds), **Five Card Draw** (ante, up to 3 cards drawn, two betting rounds) and
  **Blackjack** (everyone bets together, hit / stand / double down, dealer stands on 17, natural blackjack pays 3:2)
- A table can host several games: whoever sits at an empty table picks the game
- The server decides everything (deck, cards, bets, pots, payouts); the client only sends moves
- Chips in play are saved in the database: if a player disconnects or the server stops mid-game, they get their
  money back on the next login (or when the resource starts)
- Works on existing map tables (saloons, MLOs, props) or creates its own table and chairs
- Optional Discord log of every hand (blackjack logs everyone's cards, to spot cheaters)
- VORP or RSG out of the box, English and Italian included, any language can be added
- No UI and no extra libraries

## Requirements

| Resource | Required | Notes |
|---|---|---|
| `oxmysql` | yes | stores the chips in play (table `pmm_tablegames_escrow`, created automatically) |
| `vorp_core` | one of these | cash or gold of the character |
| `rsg-core` | one of these | `cash` or `gold` money type |
| OneSync | yes | |

Any other framework: set `Config.Framework = 'custom'` and fill in `bridge/server.lua` and `bridge/client.lua`
(a handful of functions; both files stay readable and editable).

## Installation

1. Put `pmm_tablegames` in your resources folder.
2. Add `ensure pmm_tablegames` to your `server.cfg`, after your framework and `oxmysql`.
3. Optional: give your admins the ACE set in `Config.AdminAce` (default `pmm_tablegames.admin`):
   `add_ace group.admin pmm_tablegames.admin allow`
4. Open `config/core/config.lua` (language, currency, keys) and `config/core/tables.lua` (where the tables are), then
   `restart pmm_tablegames`.

The database table is created on the first start. Nothing else to import.

## Default tables

| Table | Games | Betting preset | Table object |
|---|---|---|---|
| Valentine saloon | Texas Hold'em, Five Card Draw | Low | already in the map |
| Blackwater saloon | Texas Hold'em, Five Card Draw | Low | already in the map |
| La Bastille, Saint Denis | Texas Hold'em, Five Card Draw | High (buy-in up to $10,000) | created by the resource |
| Rhodes Parlour House | Blackjack | Low | already in the map |

:::note
The tables marked "already in the map" are measured on the base game map. If an MLO replaces one of those saloons,
move the table or change its layout in `config/core/tables.lua`.
:::

## How to play

Walk up to a table and press **Enter** to sit down (up/down arrows choose the buy-in; every table has a minimum and a
maximum, and holding an arrow makes the steps bigger: 5x after 1 s, 20x after 2 s, 100x after 3 s, see
`Config.Core.FastStep`). The prompts change with the game: check/call, bet/raise with the arrows, fold, all-in, rules (**R**), a
close look at the community cards (hold **C**) and standing up (hold **B**, or `/standup`).

## Notes

- Cards and chips use RDR3's own props (`p_crd_*`, `p_pokerchip*`) and the `mini_games@poker_mg@base` animations.
  Deck styles per town are in `Config.Core.Presentation.deckStyle`.
- While seated the camera sits over the character's shoulder and can only turn a little, so nobody can look around to
  peek at other hands. It can be turned off in `Config.Core.SeatCam`.
- Players who stay idle for `Config.Core.MaxTimeouts` turns in a row are made to stand up.
- With bots at a table, the collision of the table and chairs is turned off so the seated peds do not float; it goes
  back to normal when the test game ends.

## Next steps

- [Configuration](../configuration/): betting, currency, new tables, admin commands, Discord log
- Support: [CelestialForge Discord](https://discord.gg/VykRAVDjN)
