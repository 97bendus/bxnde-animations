# Changelog

## [1.4.0] - 2026-12-20

### Added
- Tutorial in the settings panel (15 languages).

### Fixed
- Pages can no longer stay empty when you switch between them very fast.
- Small windows without a logo do not show the same icon twice in the header.

## [1.3.2] - 2026-12-18

### Added
- Setting "Walk with prop emotes" (on by default): emotes that only put a prop in the hand play on the upper body, so the player can walk. Sitting, lying and leaning emotes stay in place.

### Fixed
- The emote list jumped back to the top when an emote was played after scrolling down.

## [1.3.1] - 2026-12-18

### Changed
- Requires bxnde-bridge 0.21.0 or newer.

### Fixed
- Dead or downed players (medical scripts that keep the player alive on the ground) could open the menu and play emotes. Dying now closes the menu and stops the emote without breaking the death animation.
- The Integrations page of the settings shows the alert, context, dispatch, input, skill check and weather modules translated in every language.

## [1.3.0] - 2026-12-18

### Added
- Server side security with its own settings page (Security): session token on every request, rate limit and spam protection, payload checks, unknown trigger detection, permission checks on every admin request. Violations are logged, fire `bxnde-animations:server:violation` and the `OnSecurityViolation` hook, and kick after a number of them.
- Permissions per action: every action (`config`) has its own rule with ACE permissions, framework groups and jobs (`police` or `police:2`). The old single rule is copied to every action on the first start.

## [1.2.3] - 2026-12-18

### Fixed
- The look (layout and accent colour) is now the same in every bxnde script. Saving it in the settings of any bxnde script changes it everywhere, so all windows open with the look you picked.

## [1.2.2] - 2026-12-17

### Fixed
- Walking style, mood and quick slots now come back when a character loads. The server console no longer shows "event bxnde-bridge:client:playerLoaded was not safe for net".

### Removed
- 9 oversized prop models (watches, bags, money, coffee cup, cigarettes). They replaced the normal game models and caused streaming warnings. The emotes now use the normal game models.

## [1.2.1] - 2026-12-16

### Added
- Update check: a few seconds after start the server console shows if a newer version is out, with the changes you are missing and the download link. Only the resource name and the running version are sent. `set bxnde_versioncheck 0` turns it off.

## [1.2.0] - 2026-12-16

### Changed
- The menu has only 5 main categories: Dances, Actions, Poses, Items, Style. Each one has group filters inside (for example Poses > Gang signs, Sitting and lying). Every animation is still there.
- Walking styles, moods and shared emotes are now in the main categories (Style and Actions).
- The settings panel switches and renames the 5 main categories; adult emotes still have their own switch.

### Removed
- `LICENSE` file.

## [1.1.1] - 2026-12-16

### Fixed
- The menu opened with an old key too: key bindings of older emote scripts on the `animationmenu` command fired the new menu. The default menu command is now `/animations`.

## [1.1.0] - 2026-12-16

### Changed
- New menu categories sorted by what the animation does: dances, gestures, emotions, romance, sitting and lying, standing and leaning, poses, gang signs, phone and photos, food and drink, smoking, sport, work, items, other. No more numbered "extra" groups; every animation is still there.
- The rules are in `client/data/categories.lua` (not escrowed), so server owners can move animations.
- The menu has a grid with every category, and the category row scrolls with the mouse wheel.
- The menu remembers the last category and tab.
- Adult emotes have their own category.
- Two different animations with the same name are both kept (the second one is `name_2`).

## [1.0.0] - 2026-12-16

### Added
- Rebuilt as a bxnde script: no config file, everything is set on the in-game panel (`/animationsconfig`).
- New animation menu: categories, search, favourites, quick keys, recently played, stop button. You can walk while it is open.
- Every command name can be changed or turned off. Every default key can be changed.
- Features can be turned on or off one by one (quick keys, favourite key, ragdoll, shared emotes, walking styles, moods, vehicles...).
- Category names and visibility on the panel; adult emotes are off by default.
- Quick keys are saved per character in the `bxnde_animations_binds` table. Old `dpkeybinds` rows are moved over.
- Shared emote invites are checked on the server (distance and real invite).
- Walking style and mood stay after respawn and reconnect.
- Key hints and notifications go through bxnde-bridge.
- Client exports (play, stop, walking style, mood, quick keys) and events.
- 15 languages.

### Changed
- Default menu key is F3.
