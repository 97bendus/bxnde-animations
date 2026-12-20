<div align="center">

# bxnde-animations

**Emotes, dances, poses and walking styles in a clean menu you can walk with — 5 categories, quick keys, shared emotes.**

![version](https://img.shields.io/badge/version-1.4.0-3b82f6?style=for-the-badge) ![FiveM](https://img.shields.io/badge/FiveM-resource-f97316?style=for-the-badge) ![frameworks](https://img.shields.io/badge/frameworks-QBCore%20%2F%20Qbox%20%2F%20ESX-22c55e?style=for-the-badge) ![languages](https://img.shields.io/badge/languages-15-a855f7?style=for-the-badge) ![config](https://img.shields.io/badge/config-in%20game-0ea5e9?style=for-the-badge)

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
- bxnde-bridge 0.21.0 or newer
- A framework: QBCore, Qbox, ESX or qs-core (or none, for the standalone parts)
- Optional: bxnde-interface (the bxnde look for notifications, menus, key hints...)

## Installation

1. **Download** `bxnde-animations` from the [Cfx.re portal](https://portal.cfx.re/assets/granted-assets) (Granted assets) and unzip it.
2. **Put the folder** in your resources, for example `resources/[bxnde]/bxnde-animations`. Keep the folder name `bxnde-animations`: exports and events use it.
3. **Install bxnde-bridge** 0.21.0 or newer (free, it connects the script to your framework, inventory, notify...) and [oxmysql](https://github.com/overextended/oxmysql) if you have not yet.
4. Remove other emote menus (dpemotes, rpemotes, scully_emotemenu...) or stop them, they use the same keys and commands.
5. **server.cfg**: start it after oxmysql, your framework, your inventory and bxnde-bridge:
   ```cfg
   ensure oxmysql
   ensure qb-core              # your framework: qb-core / qbx_core / es_extended / qs-core
   ensure ox_inventory         # your inventory (any supported one)
   ensure bxnde-bridge
   ensure bxnde-interface      # optional: the bxnde UI
   ensure bxnde-animations
   ```
6. **Permissions**: the settings panel opens for players with the `command` ACE (usually admins); the `bxnde-animations.admin` ACE always has full access:
   ```cfg
   add_ace group.admin command allow
   add_principal identifier.fivem:1234567 group.admin   # you
   ```
   Who can do what is then set in game. Locked out? Server console: `bxnde-animations:resetperms`.
7. **Start the server.** No SQL import: the `bxnde_animations_*` tables are created automatically. The console shows `[bxnde-animations] started (v1.2.3)`.
8. **Set it up in game**:
   - `/animationsconfig`: keys, commands, categories, walk styles, permissions.
   - Players open the menu with **F3** or `/animations`.

**Updating**: download the new version, replace the `bxnde-animations` folder and restart it. Settings and data stay in the database (older data is converted on the first start). The server console tells you when an update is out.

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

Every action has its own rule on the **Permissions** page of the panel: ACE permissions, framework groups and jobs (`police` = every grade, `police:2` = grade 2 and up). A player matching any part of a rule may do the action. By default every rule allows the `command` ACE (older single rules are copied to every action on the first start).

| Action | What it allows |
|---|---|
| `config` | Open and save the settings window. |

The `bxnde-animations.admin` ACE and the server console may always do everything. `bxnde-animations:resetperms` (server console) restores the defaults.

```
add_ace group.admin bxnde-animations.admin allow
```

## Security

Every request from a client is checked by the server before it runs (settings on the **Security** page):

- session token per player on every callback and server event
- rate limit per player and smallest gap per request type (spam)
- payload checks: types, size, nesting, numbers
- unknown requests, wrong tokens and actions without any permission are violations
- violations are logged to the console, fire `bxnde-animations:server:violation` (src, kind, detail, count) and the `OnSecurityViolation` hook, and kick the player after a number of them (default 5 in 10 minutes)

## Customisation

`client/custom.lua`, `server/custom.lua`, `client/data/animations.lua` and `client/data/categories.lua` are not escrowed.

- `client/data/categories.lua`: the main menu categories, their groups and which group an animation goes to (word rules, first match wins).

- `Custom.Emotes` (client): your own emotes, same format as `client/data/animations.lua`.
- `Custom.CanUseAnimations()` (client): return `false` to block everything (e.g. while handcuffed).
- `Custom.CanPlayEmote(name, data)`, `Custom.OnEmotePlay(name, data)`, `Custom.OnEmoteCancel()` (client).
- `Custom.CanInvite(src, target, emote)`, `Custom.OnSharedEmote(from, to, emote)` (server).
- `Custom.OnSecurityViolation(src, kind, detail, count)` (server): after a security violation (kind: `token`, `rate`, `payload`, `unknown`, `permission`).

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
