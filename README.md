<div align="center">

# bxnde-animations

**Emotes, dances, poses and walking styles in a clean menu you can walk with — 5 categories, quick keys, shared emotes.**

![version](https://img.shields.io/badge/version-1.2.1-3b82f6?style=for-the-badge) ![FiveM](https://img.shields.io/badge/FiveM-resource-f97316?style=for-the-badge) ![frameworks](https://img.shields.io/badge/frameworks-QBCore%20%2F%20Qbox%20%2F%20ESX-22c55e?style=for-the-badge) ![languages](https://img.shields.io/badge/languages-15-a855f7?style=for-the-badge) ![config](https://img.shields.io/badge/config-in%20game-0ea5e9?style=for-the-badge)

</div>

> [!NOTE]
> This repository is the public documentation of the resource. The resource itself is distributed through the Cfx.re asset escrow; its source code is not public.

Emotes, dances, prop emotes, shared emotes, walking styles and moods for FiveM, with a modern animation menu for the players and an in-game settings panel. No config file: everything is set in game and stored in the database.

## Highlights

- **Clean menu** you can walk with: 5 categories with group filters, search, favourites, recently played
- **Quick keys** NUM 4-9 and a favourite key, saved per character
- **Shared emotes** with server-side checks, synced particle effects, ragdoll, walking styles and moods that stay after respawn
- **Everything configurable** in game: every command, key, feature and category
- 15 languages, no config file, no SQL import

## Features

- **Animation menu** (F3 / `/animations`): 5 clear categories (Dances, Actions, Poses, Items, Style) with group filters inside (gestures, emotions, gang signs, sitting, food and drink...), search by name or command, favourites,
  quick keys, recently played, the playing emote with a stop button. Players can walk while the menu is open.
- **Quick keys**: NUM 4-9 and one favourite key (CAPS), saved per character in the database.
- **Shared emotes**: invite the closest player (hugs, handshakes, dances together), accept with Y, deny with L.
  The server checks the distance and the invite.
- **Walking styles and moods**: kept after respawn and reconnect (can be turned off).
- **Ragdoll** (hold or toggle), **particle effects** on emotes (camera flash, money rain, vape...) synced to every player.
- **Everything configurable** in `/animationsconfig`: every command name (or off), every default key, every
  feature, category names and visibility, adult emotes, menu position and behaviour.
- New default keys reach players who already had the old key bound.
- 15 languages, works with every framework supported by bxnde-bridge.
- Quick keys of older animation scripts (`dpkeybinds` table) are moved over automatically.

## Requirements

- [oxmysql](https://github.com/overextended/oxmysql)
- bxnde-bridge >= 0.16.0 (key hints and notifications through bxnde-interface or your notify resource)

## Installation

1. Put the `bxnde-animations` folder in your resources. Remove other emote menus (dpemotes, rpemotes...).
2. `server.cfg`:
   ```
   ensure oxmysql
   ensure bxnde-bridge
   ensure bxnde-animations
   ```
3. In game: `/animationsconfig`.

No SQL import is needed, the `bxnde_animations_*` tables are created automatically.

## Commands

Every name can be changed or turned off on the panel.

| Command | Description |
|---|---|
| `/e <name>`, `/emote <name>` | Play an animation (`/e c` stops, `/e` alone opens the menu) |
| `/emotecancel` | Stop the animation |
| `/emotes` | List the animations in the chat |
| `/walk <style>`, `/walks` | Set a walking style (`reset` = default) / list them |
| `/mood <mood>` | Set a mood (`reset` = default) |
| `/nearby <name>` | Invite the closest player to a shared emote |
| `/emotebind <num4-num9> <name>`, `/emotebinds` | Quick keys |
| `/animations` | Animation menu |
| `/animationsconfig` | Settings panel |
| `bxnde-animations:resetperms` | Server console: resets the panel permission |

## Default keys

Players can change them in the GTA settings (Key Bindings > FiveM).

| Key | Action |
|---|---|
| F3 | Animation menu |
| X | Stop the animation |
| NUM 4-9 | Quick keys |
| CAPS | Favourite animation |
| G | Particle effect of the emote |
| Z | Ragdoll |
| Y / L | Accept / deny a shared emote invite |

## Database

| Table | Content |
|---|---|
| `bxnde_animations_settings` | Panel settings |
| `bxnde_animations_binds` | Quick keys per character |

## Permissions

By default anyone with the `command` ACE can open the panel; this can be changed on the panel. The `bxnde-animations.admin` ACE always has access.

## Customisation

`client/custom.lua`, `server/custom.lua`, `client/data/animations.lua` and `client/data/categories.lua` are not escrowed.

- `client/data/categories.lua`: the main menu categories, their groups and which group an animation goes to (word rules, first match wins).

- `Custom.Emotes` (client): your own emotes, same format as `client/data/animations.lua`.
- `Custom.CanUseAnimations()` (client): return `false` to block everything (e.g. while handcuffed).
- `Custom.CanPlayEmote(name, data)`, `Custom.OnEmotePlay(name, data)`, `Custom.OnEmoteCancel()` (client).
- `Custom.CanInvite(src, target, emote)`, `Custom.OnSharedEmote(from, to, emote)` (server).

## Server exports

```lua
exports['bxnde-animations']:GetSettings()          -- current settings
exports['bxnde-animations']:OpenSettings(source)   -- opens the panel (permission checked)
```

## Client exports

```lua
exports['bxnde-animations']:OpenMenu()             -- opens the animation menu
exports['bxnde-animations']:IsOpen()               -- a window of this resource is open
exports['bxnde-animations']:Close()                -- closes it
exports['bxnde-animations']:PlayEmote('dance')     -- true when it started
exports['bxnde-animations']:CancelEmote()
exports['bxnde-animations']:IsPlaying()            -- boolean
exports['bxnde-animations']:GetPlaying()           -- name of the playing emote or nil
exports['bxnde-animations']:SetWalk('drunk')       -- 'reset' = default
exports['bxnde-animations']:GetWalk()
exports['bxnde-animations']:SetMood('happy')       -- 'reset' = default
exports['bxnde-animations']:InviteShared('hug')    -- invites the closest player
exports['bxnde-animations']:GetQuickKeys()         -- { num4 = 'dance', ..., caps = 'wave' }

-- Names used by older emote scripts:
exports['bxnde-animations']:EmoteCommandStart('dance')
exports['bxnde-animations']:EmoteCancel()
exports['bxnde-animations']:IsPlayerInAnim()
```

The events `animations:client:PlayEmote`, `animations:client:EmoteCommandStart`, `animations:client:EmoteMenu`
and `dp:RecieveMenu` keep working.

## Events

Server (`AddEventHandler`):

```lua
AddEventHandler('bxnde-animations:server:settingsSaved', function(settings) end)
```

Client (`AddEventHandler`):

```lua
AddEventHandler('bxnde-animations:client:emoteChanged', function(name) end)   -- nil when stopped
AddEventHandler('bxnde-animations:client:walkChanged', function(name) end)
AddEventHandler('bxnde-animations:client:moodChanged', function(name) end)
AddEventHandler('bxnde-animations:client:bindsChanged', function(binds) end)
AddEventHandler('bxnde-animations:client:menuOpened', function(view) end)    -- 'menu' | 'config'
AddEventHandler('bxnde-animations:client:menuClosed', function(view) end)
AddEventHandler('bxnde-animations:client:refresh', function() end)           -- settings synced
```

## Update check

A few seconds after start the resource asks the bxnde store for its newest version and prints the answer in the server console (up to date, or the versions and changes you are missing with the download link). Only the resource name and the running version are sent. Turn it off for every bxnde resource with `set bxnde_versioncheck 0`.

---

<div align="center"><sub><b>bxnde</b> · FiveM scripts · no config files, everything in game</sub></div>
