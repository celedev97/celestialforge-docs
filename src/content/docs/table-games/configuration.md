---
title: Configuration
description: Config files, betting presets, adding tables, admin commands and Discord log of Table Games.
sidebar:
  order: 2
---

Everything you can edit is in the `config/` folder, organised like the game modules: one file per module, and a
folder when a module has more than one file.

```
config/
  core/
    config.lua      framework, language, admin groups, currency, keys, cameras, animations, webhook
    tables.lua      the tables: where they are, which games, which betting preset
    layouts.lua     seats, chairs, cards and chips positions for each table model
  texas.lua         timings and betting presets (Low, Medium, High) of Texas Hold'em
  five_card.lua     timings and betting presets of Five Card Draw
  blackjack.lua     timings, rules and betting presets of Blackjack
  locale/
    en.lua          every text in English
    it.lua          every text in Italian
bridge/             framework glue (VORP / RSG / custom), also editable
```

Each setting has a comment next to it. Set the language with `Config.Language` (`'en'` or `'it'`); to add one, copy
`config/locale/en.lua` to a new file and translate it. The rest of the code is encrypted.

## Money

The buy-in is taken from the character when sitting down and paid back when standing up. `Config.Core.Currency` is
`0` for cash or `1` for gold (on RSG: the `cash` and `gold` money types). The resource never adds or removes money in
any other way: wins and losses move through the chips on the table.

## Betting presets

Every table uses a preset (`settings = TX.Presets.Low`) and can change single values with `override`.

| Preset | Buy-in (default) | Texas Hold'em blinds | Five Card Draw ante / min bet | Blackjack bet |
|---|---|---|---|---|
| `Low` | $20-100 (50) | 1 / 2 | 1 / 2 | 1-25 |
| `Medium` | $100-500 (200) | 5 / 10 | 5 / 10 | 5-100 |
| `High` | $500-5,000 (1,000) | 25 / 50 | 25 / 50 | 25-500 |

## Adding a table

A table that is already in the map (saloon, MLO, props):

```lua
my_saloon = {
    label = "Poker - My Saloon",
    games = {
        { game = 'texas', settings = TX.Presets.Low },
        { game = 'five_card', settings = FC.Presets.Low },
    },
    layout = L.ValentineWorld,                       -- seats where the world chairs are
    coords = vector4(-304.54, 801.14, 117.98, 10.0), -- anywhere within 3 m of the table
    spawn = false,                                   -- use the table that is already there
},
```

The client finds the closest object with the layout's model and takes its real position and heading. For a table that
the resource creates (with its own chairs) use `spawn = true` and a layout such as `L.SaloonRound`.

New layouts (other table models, other chairs) are measured in game: set `Config.Core.DevCommands = true`, stand or
sit where a seat should be and run `/tablegames_offset` (it prints the offset in F8, ready to paste into
`config/core/layouts.lua`); `/tablegames_seat <n> [clip]` puts the character in seat `n` to check the result. Turn
`DevCommands` off again on a live server: these two commands run on the client and cannot check who is admin.

## Admin commands

| Command | What it does |
|---|---|
| `/tablegames_test [bots] [game]` | test game at the nearest table: you sit with fake chips and bots (local peds) sit down and play on their own; stand up to end it |
| `/tablegames_test_end` | ends the test game |

Admins are the VORP groups or RSG permissions in `Config.AdminGroups`, or the players with the ACE in
`Config.AdminAce`. The command names are in `Config.Core.Commands`.

## Discord log

Set `Config.Core.Webhook` (poker) and `Config.Blackjack.Webhook` to `enabled = true` with a Discord webhook `url`.
Poker logs who bet and won what; blackjack logs everyone's cards, the dealer's hand, the results and the cards left in
the shoe.
