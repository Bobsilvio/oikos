# Changelog

All notable changes to Oikos are documented in this file.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Versioning follows [Semantic Versioning](https://semver.org/).

---

## [2.6.124] - 2026-12-03

### Fixed
- **Cards no longer come with sensors already selected.** Some defaults
  pointed to the developer's own entities (inverter, car, robot vacuum,
  weather), so new cards showed sensors you don't have. Fields now start
  empty; weather and vacuum fall back to the first one found in your home.

### Added
- **An X next to "Change"** in every entity field clears the selected
  entity, in built-in cards and in store cards that use the standard picker.

## [2.6.123] - 2026-11-22

### Fixed
- **The screensaver editor is smooth again with Christmas mode on.** Snow and
  the little scenes were drawn over the editor too, with layers up to eight
  times the screen size while the editor renders its live preview. They now
  pause while the screensaver editor is open and come back when you close it.
- Lighter snow on the dashboard: shorter tiles (still wider than the screen,
  so no visible grid), about a third less work for the graphics card.

## [2.6.122] - 2026-11-22

### Fixed
- **Christmas snow no longer shows a repeating grid.** The flakes were drawn on
  small 220–380 px tiles repeated across the screen, so on a wide tablet the
  same pattern was visible 5–9 times in a row. The three layers are now larger
  than the screen and sized differently from each other, so the repeats never
  line up; density and speed are unchanged. The sideways drift, which jumped
  back at every loop, is now a continuous gentle sway.

## [2.6.121] - 2026-11-22

### Added
- **Card previews in the screensaver editor.** «Add card…» opens the same
  picker as the dashboard, with a live preview of each card, instead of a
  plain list of names. Only cards the screensaver can show are listed.
- **Copy a widget to another screensaver layout.** In the widget properties,
  «Copy to another layout» puts the same widget, same position and size, on top
  of the chosen layout. Example: the washer over the photos layout — it only
  shows while the machine is running.
- **Christmas mode only on the dashboard.** The «Also on the screensaver»
  switch is now in the screensaver editor Options too (same setting as
  Settings → Appearance).

### Fixed
- Screensaver washer widget: the total duration now honours the sensor unit
  (seconds or hours no longer give an always-full or always-empty ring).

## [2.6.120] - 2026-11-19

### Changed
- **Dashboards are always downloaded, uploaded only when you decide.** Changes
  made in edit mode stay on the device and are sent all together when you tap
  «Done editing». Outside edit mode only explicit actions are sent right away
  (create, rename, duplicate or delete a dashboard, manage pages, add a card,
  badge or chip from the Store, copy a card or page, restore a backup) plus the
  «Sync» button. Everything the panel saves on its own (startup, migrations,
  wizard, automatic clean-ups) stays on the device and is replaced by the
  server version at the next download. Card settings still save immediately.

### Added
- **Conflict warning.** If another device saved the same pages while you were
  editing, «Done editing» no longer overwrites them silently: you choose
  whether to keep your changes or use the server version.
- **«Unsaved changes» pill** while there are layout changes not yet on the
  server, with a button to finish editing (or save).

### Fixed
- A dashboard deleted on one device no longer comes back because another
  device still had a local copy of it.

## [2.6.119] - 2026-11-18

### Fixed
- **A newly opened device can no longer wipe the dashboard.** When the first
  read of the configuration failed (Home Assistant app with cleared cache, new
  browser, add-on restarting), the panel used to recreate the dashboard list
  with only «Main», and the setup wizard saved an empty Home and the default
  pages — and all of it was sent to the server, so every device showed an empty
  dashboard. Layout, pages and the dashboard list are now sent only after the
  configuration has been read from the server at least once.
- **The setup wizard opens only when Oikos is really not configured**, i.e.
  after reading the server (or after 15 seconds without an answer, without
  being able to overwrite anything), and it no longer replaces pages a
  dashboard already has.
- **A new device opens a dashboard that has cards.** It used to open «Main»
  even when everything was in another dashboard, and the choice stayed saved.

### Added
- **Safety copy before emptying.** When a page with cards becomes empty or the
  list of pages or dashboards gets shorter, the add-on first saves the whole
  configuration in `config-history/prima-di-svuotare-<date>.json` (last 20).

## [2.6.118] - 2026-11-18

### Fixed
- **Cards pick up settings changed on another device.** A card already on
  screen read its settings only once; on a wall tablet that never reloads it
  kept the old ones (e.g. the Christmas card still asking to choose the tree
  plug after it was chosen from the phone). Cards now re-read their settings
  when the periodic sync brings changes from the server, within 30 seconds,
  without overwriting an edit in progress on that device.

## [2.6.117] - 2026-11-17

### Fixed
- **iPhone status bar no longer flashes when switching day/night.** In the
  Home Assistant app the bar briefly went back to the HA theme colour (lighter
  or darker) before taking Oikos' new background. It now goes straight from
  the old colour to the new one.
- **iPad status bar keeps Oikos' colour.** On wide screens the Home Assistant
  app draws the bar itself and caches its colour separately for iOS light and
  dark appearance; on a wall tablet that never reloads it fell back to the HA
  theme colour. Oikos now re-announces its colour when iOS changes appearance,
  when the page comes back to the foreground and shortly after start.

## [2.6.115] - 2026-11-17

### Added
- **Christmas mode.** Settings → Christmas mode: snow falls over the whole
  dashboard, every few minutes Santa flies across with his sleigh and
  reindeer, and the elves show up — chasing each other along the bottom with
  a present, or popping up to hammer a toy train together. Each part can be
  switched off; optional "only during the holidays" (Dec 1 – Jan 6) and "on
  the screensaver too". Shared by all devices, never intercepts touches,
  compositor-only animations, off with reduced motion and during the
  screensaver's night clock. "Try now" buttons play a scene on demand.

## [2.6.114] - 2026-11-17

### Added
- **Screensaver night mode.** Pick a time range (e.g. 22:00–07:00): during it
  the screensaver shows only a dim clock on black instead of the rotating
  layouts, with adjustable clock brightness. The clock moves every 10 minutes
  to avoid marking the screen; any touch wakes it. Switches on and off by
  itself at the set times, for all devices. Editor → Options → At night.

## [2.6.113] - 2026-11-17

### Added
- **Screensaver dynamic sky: two optional switches.** "Real sunrise and
  sunset" takes the sky phase from Home Assistant's `sun.sun` (sunrise and
  sunset follow the seasons instead of fixed hours). "Follow the weather"
  greys the sky with clouds and fog, darkens it with rain and storms, hides
  the stars when overcast and lets rain or snow fall (compositor-only
  animation). Both off by default; in the editor under Background → Dynamic sky.

## [2.6.112] - 2026-11-17

### Changed
- **Screensaver: coloured text instead of the glow behind cards.** The big
  numbers of each card (and the weather temperature) now fade into the card's
  colour; the coloured halos behind cards are gone. Applies to all Store cards
  with a screensaver version, without updating them. Icon tiles stay.

## [2.6.111] - 2026-11-17

### Changed
- **Screensaver rooms widget shows up to 8 rooms** (was 6): homes with
  bathrooms and kids' rooms no longer lose the last ones.

## [2.6.110] - 2026-11-17

### Added
- **Integrity signature of the configuration file.** Oikos signs (SHA-256)
  what it saves; if oikos-config.json is later changed by hand (File editor,
  Samba, a manual restore), even without breaking it, Oikos notices when it
  opens and asks: keep the change ("That's fine", it becomes the new good
  version) or go back to the last version Oikos saved.

## [2.6.109] - 2026-11-17

### Added
- **Oikos checks its own configuration when it opens.** If oikos-config.json
  (in /config/oikos) was edited by hand and broken — a missing comma, an extra
  bracket — a banner says so straight away, with the line, the column, the lines
  around the error and what's probably wrong, and offers to restore the last
  good version. Parts with an invalid structure (a dashboard, a page, the
  screensaver) are reported too.
- **Last good version and daily copies.** Every time Oikos saves its
  configuration it keeps the last good version, plus one copy a day for 14 days
  (in /config/oikos/config-history).

### Fixed
- **A broken configuration file no longer leaves Oikos empty.** On start-up,
  if the file can't be read, Oikos now starts again from the last good version
  (the broken file is kept aside) instead of from an empty configuration that
  couldn't even be saved.

## [2.6.108] - 2026-11-17

### Added
- **Check configuration.** Settings → Home Assistant panel → Check runs Home
  Assistant's own configuration check (configuration.yaml and packages) and
  verifies Oikos' configuration file, without restarting or changing anything.
  If someone edited a file by hand and broke it, you see what and where before
  restarting Home Assistant. Also available to the AI assistant and over remote
  support (`oikos_check_config`).

## [2.6.107] - 2026-11-17

### Fixed
- **iPhone status bar readable again.** In the Home Assistant app with a light
  HA theme, the time, battery and signal at the top were dark on Oikos' dark
  background and could not be seen. While Oikos is open it now tells the app
  its own background colour, so the status bar text is light on dark (and dark
  on light); leaving Oikos restores the HA colours.
- **Top bar fits on phones.** On narrow screens the dashboard name now shortens
  (down to its icon) instead of pushing the last buttons off the right edge,
  and the clock no longer wraps.

## [2.6.106] - 2026-11-17

### Added
- **Remote support.** In ⋮ → MCP → Remote support, switch it on and read the
  code that appears to Oikos support: they can work on your Oikos from outside
  your home, with no ports to open and no VPN (the encrypted link starts from
  your Home Assistant). Only card and screensaver operations go through; tick
  "Also allow configuration" to let them set up dashboards, cards, lights and
  entities for you. License and secrets never leave, and admin functions are
  never available remotely. It switches itself off when the time is up, and you
  can see everything support did.
- **"Configuration" for the AI assistant.** A new admin function on the MCP
  channel lets your assistant read and change Oikos dashboards, cards, lights
  and entities (license and secrets excluded).

## [2.6.105] - 2026-11-17

### Added
- **Smart tablet charging.** A wall tablet always on the charger sits at 100%
  for months, which wears the battery. In Settings → Mobile → Smart tablet
  charging, pick the tablet's battery sensor (from the Home Assistant app) and
  the smart plug of its charger, and set when to power off (e.g. above 80%)
  and back on (e.g. below 30%). It runs as a Home Assistant package, so it keeps
  working with Oikos closed; if the battery sensor stops responding for 30
  minutes the plug is switched back on.

## [2.6.104] - 2026-11-17

### Fixed
- **"Keep screen on" now works on iPad.** iPadOS could accept the request to
  keep the screen awake and then ignore it (notably inside the Home Assistant
  app), so the tablet still went to sleep after a few minutes. On iPad and
  iPhone Oikos now always uses a silent looping video as well, which iOS
  respects, and asks again whenever the system drops the lock.

### Changed
- **"Keep screen on" is saved per device in Oikos.** It is still set device by
  device (on for the wall tablet, off for the phone), but it is now stored with
  your configuration, so it can be switched on for the tablet from another
  device and survives clearing the browser data.

## [2.6.103] - 2026-11-17

### Added
- **Several screensavers that take turns.** In the screensaver editor you can
  now keep more than one screensaver (for example "Photos", "Living home",
  "Story"), each with its own widgets, background and time on screen: photos
  for 5 minutes, then the home for 2, and round again. Create, duplicate,
  rename and remove them from the bar at the top of the editor; switch one off
  the rotation without deleting it. Your current screensaver becomes the first.
- **Rooms and lights straight from Oikos.** The Rooms widget now shows the
  rooms of your Room cards by default (name and temperature/humidity sensors):
  add a room in Oikos and it appears on the screensaver too. The "Home story"
  tells about the lights you set in Oikos. Choose "I'll choose" to pick a
  different set just for the screensaver.

## [2.6.102] - 2026-11-17

### Changed
- **More colour on the screensaver.** Cards on the screensaver now show their
  icon in a coloured tile with a soft glow of the same colour behind them, and
  the weather icons take the colour of the weather (yellow sun, blue rain).
  Colours carry meaning: blue for water, amber for money, green for energy,
  red for alarms. Update the cards from the Store to see it.

## [2.6.101] - 2026-11-17

### Fixed
- **New devices no longer get an old page background.** A browser or tablet
  opened for the first time used to show the background set long ago, before
  backgrounds became per-device (e.g. a purple gradient), even after it had
  been removed from every device. A new device now starts with no background.

## [2.6.100] - 2026-11-17

### Added
- **Update all cards at once.** When several cards have an update, the Store
  shows an "Update all" button above the list: the cards are updated one after
  another, with progress, and any that fail are listed at the end.

## [2.6.99] - 2026-11-17

### Added
- **Next hours on the screensaver weather.** The Weather widget can show the
  forecast for the next 4, 6 or 8 hours under the current temperature (widget
  options → Next hours).
- **Screensaver layout from Oikos MCP.** With the MCP channel on, an AI
  assistant can read and write the screensaver layout
  (`oikos_screensaver_get` / `oikos_screensaver_set`, needs oikos-mcp 0.2.0).
- **Screensaver on some devices only.** In the Screensaver menu each registered
  device has its own switch: keep it on the wall tablet and off on the PC.
  New devices follow the main switch.
- **18 more cards with their own screensaver look.** Appliance, Bill, Calendar,
  Mailbox, Irrigation, WallBox, Media Player, Alarm, Doors & Windows, Smoke/Gas/
  Leak detectors, Yesterday, Vacuum, Air Quality, Room Sensor, Person,
  Thermostat, Air Conditioner and Tile now show only what matters, large and
  readable from across the room, when placed on the screensaver. Update the
  cards from the Store.

## [2.6.98] - 2026-11-17

### Added
- **"Home story" screensaver.** A new widget and ready-made layout that writes
  the state of your home as a short magazine-style paragraph — the time, the
  weather outside, the temperature inside, appliances at work, open doors and
  windows, lights on, solar power — with the values highlighted. It fills its
  box on any screen and you can switch off the topics you don't want.
- **Photos as screensaver background.** Choose photos straight from the
  tablet's gallery (on iPad: Albums → Favorites) and the screensaver cycles
  through them with a slow cross-fade and zoom; portrait photos are shown
  whole. Photos stay on the device and are never uploaded to Home Assistant,
  so each tablet has its own album.
- **Preview on a real device.** In the screensaver editor, pick one of your
  registered screens and Preview shows the real screensaver at that screen's
  exact size.
- **Cards can have their own screensaver look.** Cards now know when they are
  shown on the screensaver (SDK 1.5.0, `useCardSurface`); cards that declare
  it draw a version made to be read from across the room, without the glass
  panel around them. Raccolta Differenziata is the first.

## [2.6.97] - 2026-11-17

### Added
- **Home monitor card.** A report of what happened at home over the chosen
  period (today, 7 or 30 days): lights, room climate, heating, openings,
  presence and devices, with tips on where energy is wasted. It sets itself up
  from your Home Assistant history. It is a regular card: add it from the
  Store to any page or dashboard; each copy remembers its own period.
- **New screensaver widgets**, plus two ready-made layouts ("Rooms" and
  "Live home"):
  - **Washer**: an animated porthole with the remaining time, the current
    phase and the end time; it shows "Done" when the cycle ends and hides
    itself when the machine is off. Works for dryers and dishwashers too.
  - **Doors & windows**: how many are open and for how long, or a calm
    "All closed".
  - **Rooms**: temperature and humidity of up to six rooms, with a comfort
    dot.
  Entities are detected automatically and can be changed in the editor.

## [2.6.96] - 2026-10-12

### Fixed
- **Layout changes could disappear.** If saving a change to the server failed
  or was still in progress (for example while Home Assistant was reconnecting),
  the next background refresh brought back the old layout, and the following
  edit — such as adding a new row — saved on top of it, losing the previous
  work. Unconfirmed changes are now kept on the device and sent again until
  the server accepts them; they are never overwritten by an older server copy.

## [2.6.95] - 2026-10-09

### Added
- **MCP page** in the ⋮ menu: the development channel that connects an AI
  assistant to Oikos now has its own page (it was at the bottom of the Store),
  with ready-to-paste settings for **Claude Desktop**, **Claude Code**,
  **Codex** and **Gemini CLI**, and a copy button.
- **MCP token without expiry.** Next to 30m–8h you can now choose **No expiry**:
  the token survives Oikos and Home Assistant restarts until you press
  **Revoke**, and the page shows when it was last used. Only a hash of the
  token is stored (`/config/oikos-mcp.json`).
- **Administrator functions for the AI assistant (MCP).** Before turning the channel on
  you can tick optional Home Assistant administrator functions:
  **Statistics** (find, read, fix a jump in the sum, or delete long-term
  statistics), **Logs** (read Home Assistant warnings and errors, as in
  Settings → System → Logs) and **Restart** (restart Home Assistant after
  checking the configuration). All are off by default and last for that session only.
  Changes that modify something ask for your explicit confirmation, and every
  use is listed in the Store and in `/config/oikos-admin-audit.log`.

### Fixed
- Card development: the channel on port 3565 refused every request coming from
  the local network ("Direct access forbidden"), so Claude could not connect.

---

## [2.6.94] - 2026-10-08

### Added
- **Assistant bubble.** In ⋮ → Assistant → "How it opens" choose between the ✨
  in the top bar and a floating bubble. Drag the bubble where it suits you: it
  snaps to the nearest edge and each device remembers its position. On tablets
  and computers the bubble opens a compact chat window next to it; on phones the
  chat slides up from the bottom.

### Fixed
- Assistant chat on tablets and computers: the panel was stuck to the top bar,
  showing only its header while suggestions and the text field floated over the
  page without a background.

---

## [2.6.93] - 2026-10-06

### Changed
- **Assistant has its own page** in the ⋮ menu (under Support): turn it on,
  see what it knows, add extra entities, scenes and the optional AI, each in
  its own section. It is no longer inside Settings.
- With the side bar, the ⋮ stays highlighted on every page it opens (License,
  Support, Assistant too).

---

## [2.6.92] - 2026-10-06

### Added
- **Room card: tap action.** In the card settings choose what a tap on the
  card does: open the temperature details (as before), open one of your
  Popup Panel popups, or nothing. Badges keep opening their own group.
- **Bottom bar attached to the edge** (Settings → Navigation bar, bubble
  style): the bar reaches the bottom of the screen with rounded corners only
  at the top, so it looks part of the phone. Per device; on by default in the
  Oikos app, off elsewhere.

### Fixed
- Oikos app: after the Home Assistant login the Oikos license screen could
  appear even with a valid license.
- License screen: the card no longer slides under the status bar on phones
  and is centered again.

---

## [2.6.91] - 2026-10-05

### Added
- **Oikos Assistant.** A chat (✨ in the top bar, turn it on in Settings →
  Assistant) that answers about your home and controls it, **locally, without
  AI and without internet**: "how much did I use yesterday?", "when did I use
  the most?", "this month vs last month", "how much am I using now?", solar
  production, grid import/export, with a small chart under each answer.
  Commands: lights (also brightness), covers (also position), thermostat,
  plugs, scenes; "are there windows open?", "what's the temperature in the
  living room?". Locks, alarms and gates always ask for confirmation.
  Understands Italian, English, French, Spanish, German and Romanian.
- It only knows the entities in your dashboard cards (plus the energy sensors
  set in Oikos and any extra entity you add): it never browses the rest of
  Home Assistant.
- **Scenes for the assistant** ("I'm leaving", "Good night"…): several actions
  under one name, saved as Home Assistant scripts in `packages/oikos_scenarios`,
  so they also work with the panel closed (automations, NFC, Assist).
- **Optional AI** (Claude, Gemini or Ollama at home) for questions the local
  assistant doesn't know. Uses your own key, which stays in the add-on and is
  never sent back to the browser; the AI only sees your card entities and
  cannot operate locks, alarms or gates. Monthly usage (local vs AI answers,
  tokens) in the assistant settings.
- Chat history per device, and actions done by the assistant in the bell.
- **Keep screen on** (Settings → Mobile): while Oikos is open this device won't
  go to sleep — for wall tablets and the kitchen iPad. Per device.
- **New cards in the Store**: cards published in the last 30 days get a "New"
  section and a dot on the Store; the bell announces them once per device.
- Card SDK 1.4.0: `registerCardAI` lets a card describe its entities and
  ready-made answers for the assistant (optional).

---

## [2.6.90] - 2026-10-03

### Added
- **Find the right entity without leaving Oikos.** The entity picker in every
  card's settings has a new "Integrations" view: browse integration → device →
  entity, the same path as in Home Assistant, with logos and counts. Every row
  now shows which integration and device the entity belongs to, and search
  matches those too ("zigbee washing machine").
- **Entity details before you choose.** The ⓘ button on each row opens a sheet
  with the current state, the states the entity can take, and its history over
  24 hours or 7 days: which states it actually had, how often, for how long and
  when last. For a washing machine sensor you see at a glance whether it goes
  through "Rinse" and "Spin". Numeric sensors show the trend with min, average
  and max.
- Diagnostic, configuration and hidden entities are left out of the picker by
  default; a counter at the bottom shows how many and brings them back.
- **Room card: badges for several devices.** A badge can now group more
  entities. Tapping it opens a panel with every device: switch and brightness
  for lights, position and up/stop/down for covers, state for sensors, plus
  "all off" / "all up". The panel slides in from the side or drops down below
  the card; choose in the settings, or leave it on automatic. Covers open this
  panel instead of the old pop-up.

### Fixed
- The Zigbee chip in the top bar showed the number of offline devices but not
  their names when the counter sensor had a different entity_id.

---

## [2.6.89] - 2026-09-27

### Changed
- **Oikos goes to sleep when the licence has ended.** Once the trial or the
  subscription is over, the add-on stops everything it did in the background:
  no more licence checks every hour, no Store requests, and no live connection
  to Home Assistant receiving every state change. This also holds after a
  restart. The panel still opens and shows the renewal screen. After buying,
  tap "I paid, update status" (or "Retry"): Oikos wakes up at once. Saving a
  different key wakes it up too.
- With a valid licence, the add-on now checks it at the pace set by the server
  (once a day) instead of every hour while the panel is open.

---

## [2.6.88] - 2026-09-27

### Fixed
- **Premium cards are recognised by their content, not only by their id.**
  The Store now marks every premium bundle. Without an active subscription,
  the add-on refuses a premium card even when its id was changed in the
  manifest, or when it was copied in while the Store could not be reached. It
  also refuses a ZIP upload that contains one.
- Downloads from the premium Store now tell the licence server which add-on
  installation made them, to spot a key shared across several homes.

---

## [2.6.87] - 2026-09-26

### Fixed
- **A revoked licence left no way out.** That screen was the only one without a
  "Retry" button: only "Contact support" and "Uninstall". A negative answer is
  cached for six hours, so when support fixed the licence — or the revocation
  was wrong in the first place — the customer stayed locked out and restarting
  changed nothing. Retry is now there, and the first check after the panel
  starts always asks the server instead of trusting a cached NO.

---

## [2.6.86] - 2026-09-22

### Fixed
- **The login button on the licence screen wiped the key from the add-on.**
  Going back to the login from the expired/unreachable licence screen pushed an
  EMPTY key to the add-on: a moment without network (a customer's DNS failing
  intermittently) and one tap on "login" removed the licence from every device,
  and every feature answered "License not valid or not activated" — even right
  after paying. The login now shows only in that browser; the key on the add-on
  changes only when a new one is saved, or when it is removed on purpose from
  the subscription page.
- The add-on now tells "no licence key saved" apart from "key rejected by the
  server". They used to be the same message.
- The manual ZIP upload shows the error in the user's language instead of the
  raw English text from the add-on.

---

## [2.6.85] - 2026-09-20

### Added
- **Live previews in the Store and the card picker.** A card that is already
  installed is rendered for real, with sample data, instead of a screenshot:
  a preview context overrides `useHass`, `useCardConfig` and the package
  installer, so configuration stays in memory, service calls do nothing and
  package operations are disabled. Cards with no component keep their images.
  It is isolation, not a sandbox for arbitrary third-party code. Built-in
  cards now have sample data too: appliance list, entity list, room and Card
  Panel — the last one gives each nested card its own configuration.

- **«See in page» in card settings.** Any redrawn preview is a copy, and a
  copy can be wrong: width, a simulated screen, the cards next to it. The real
  card in the page already updates while you edit — the settings window was
  simply on top of it. This button turns the window into a side panel with no
  veil, opened on the side away from the card, and scrolls the card into view
  with a highlight.

### Fixed
- **The settings preview showed a card that did not exist.** It always drew at
  520 px, so with two cards side by side on a phone the name and the value
  looked whole here and came out truncated once saved — a decent card took
  several rounds of save and check. The preview now uses the width measured in
  the page, and a card given a fixed height is cut where the page cuts it.
- Store, card detail: the header now wraps when there is no room. The
  desktop/phone choice looks at the window, but that panel sits next to the
  list: on a wide, short screen such as a car's, the three buttons took the
  row and the name and badges ended up stacked in a few pixels.

---

## [2.6.84] - 2026-09-08

### Added
- Card development channel over a dedicated port, so an external program (the
  `oikos-mcp` server that connects Claude) can install cards without going
  through the panel by hand. The add-on publishes no port of its own: the panel
  talks through Home Assistant's ingress, which authenticates it, and that
  channel is unusable from outside. Port `3565` is declared as `null`, so HA
  does not publish it until you map it yourself under Settings → Add-ons →
  Network. Even then the add-on only listens while development mode is on, dies
  at expiry, and accepts only the five development endpoints with the token.
  The check comes before the normal one on purpose: that one lets requests
  through based on the LICENCE, which on a raw port is not authentication — it
  is valid for the installation, not for whoever knocks.
- The Store now shows the MCP configuration block already filled in with
  address and token, ready to paste, plus the reminder to map the port first.

### Fixed
- Panel as tall as its content instead of the window, inside Home Assistant:
  short pages left the rest of the window empty and the bottom bar drifted up
  with them. The panel loader set `height:100%` as an inline style, which beats
  any stylesheet; that percentage resolved against `oikos-panel`, which HA
  leaves `display:inline` with no height, so it fell back to `auto`. The height
  is now declared in one place only, `:host`, with the window as its reference.
  The rule carries `!important` because the loader lives outside the bundle and
  browsers cache it for a long time: a stale copy would silently bring the
  defect back.
- Card development mode was mounted inside the JavaScript sub-tab, invisible to
  anyone on HTML or JSON. It installs cards of any format, so it now sits at the
  Community level.

---

## [2.6.83] - 2026-09-08

### Fixed
- Phone inside the Home Assistant app: the page still moved by the height of
  the status bar, the top bar sliding under it and a light strip showing
  above. On narrow screens (under 870px, where HA's sidebar is an overlay and
  takes no room) the panel root is now pinned to the window with
  `position: fixed`. Whether it is the webview scrolling or a padding above
  the panel, the content stays put and only the empty page underneath moves.
  The safe-area padding is also removed from the panel's grandparent, in case
  a HA version puts it there.
- The diagnostic report now always carries two lines with the layout
  measurements at boot: window and viewport heights, scroll position,
  document height, HA's and `env()` safe-area insets, padding of the panel's
  parents and the chain of ancestors. Enough to tell what moves without a
  screen recording.

---

## [2.6.82] - 2026-09-08

### Fixed
- iPhone inside the Home Assistant app, again: with 2.6.81 the whole page
  still scrolled by the height of the home indicator, pushing the top bar
  under the status bar and leaving a light band under the bubble bar. The
  negative margins did not cancel HA's bottom padding. The panel now removes
  the safe-area padding HA puts on its container outright, the same effect as
  HA's own `handle_safe_area` opt-out but without touching anybody's
  configuration.yaml, and the shell is back to the full window height.
- Safe-area insets come from one place. Home Assistant exposes them as
  `--safe-area-inset-*`, and the companion app may pass them through that
  variable rather than through `env()`. Every top bar, bubble bar, modal and
  sheet now reads `--oikos-inset-*`, which takes HA's value when present and
  falls back to `env()` otherwise, instead of forty separate `env()` calls.
- If the HA page still ends up taller than the window, the panel writes one
  line with the measurements into the diagnostic buffer, so the support report
  says what happened instead of a screenshot.

---

## [2.6.81] - 2026-09-08

### Fixed
- iPhone inside the Home Assistant app: a light strip above the panel, a
  second dark band under it, and the bubble bar pushed off the bottom of the
  screen. Recent HA pads the custom panel with the safe-area insets (notch,
  home indicator); Oikos already handles those itself with `env()` in the top
  bar, the bubble bar and the modals, so every inset was counted twice.
  Subtracting the insets from the height (2.6.79) was not enough: the double
  band at the top stayed, and at the bottom HA's padding showed through in
  the colour of HA's own theme. The shadow host now cancels HA's padding with
  equal and opposite margins and covers the whole window again, so each inset
  is counted once. On older HA the variables do not exist and nothing changes.

---

## [2.6.80] - 2026-09-07

### Fixed
- Configuration saves silently rejected by the add-on. The JSON body limit was
  256 kB for every route, and the panel saves whole keys: a dashboard, a card
  configuration, or on first boot every key the server does not have yet. One
  customer collected 565 `request entity too large` errors in 28 hours: every
  save refused, the PC carrying on with its localStorage while the phone read
  a stale configuration from the server, with empty tiles and no error on
  screen. The limit is now 8 MB.
- A rejected save is no longer silent. The `.catch` on the config POST was
  meant for being offline, and a 413 is not a network error, so it never went
  through it. A non-ok response now lands in the diagnostic buffer (so it
  shows in the support report) and raises one notification every ten minutes,
  not one per attempt. Offline stays quiet.

---

## [2.6.79] - 2026-09-07

### Added
- Card development mode (add-on + Store): install cards from outside, e.g.
  Claude through MCP or plain curl, without going through the Store by hand.
  It is a code-execution channel, so: off by default, its own token (neither
  the licence nor the HA token), mandatory expiry capped at 8 hours, valid on
  five endpoints only, constant-time token comparison. The panel can reload
  itself over the existing SSE channel. Install reuses upload-zip, so its
  validations and the premium block stay in force.
- Photo attachments in support tickets opened from the panel.
- Car reading in Live Energy and Today's Summary. When five boxes do not fit
  the row (four or two columns) the car becomes a full-width bar under the
  other four instead of an orphan box a quarter wide.
- Person card: two compact layouts (row / portrait) to sit side by side,
  selectable from the card settings.
- Removing a column moves its cards to the remaining ones instead of deleting
  them.

### Changed
- Cards load in parallel. The three loaders (store, remote plugins, plugins
  folder) awaited each card in turn, translations included, so one slow card
  held back every card after it. Registration order still follows the
  manifest.
- "Add card" picker on phones: below 620px it becomes a two-step flow with a
  way back to the list, so the preview no longer runs off the screen.
- Bubble bar: item widths now derive from the notch geometry. The item could be
  narrower than the notch, the bubble landed on the neighbouring icon and the
  block pushed it to the right.
- Graphics quality score is measured instead of inferred from APIs that Safari
  does not expose.

### Fixed
- Inside Home Assistant the panel could come out cut in half, with the HA page
  showing white underneath: Energy, Store, any long page, with the bar at the
  side or at the bottom. The shell asked for 100% of a parent chain that has
  no height in HA, so it collapsed to its content. The shadow host now takes
  the viewport minus the safe-area insets HA pads the panel with, and fills
  the window without overflowing it.
- Copying a card lost its configuration. Cards with `version >= 2` save under
  a `:v2` key that copy page, duplicate card, copy to another page and
  duplicate-id repair did not look at: the copy was born without settings and
  the appliances card claimed its package was not installed. Fixed at the root
  in copyCardConfig.
- A corrupt configuration file no longer restarts the panel empty with the
  wizard, silently overwriting the broken file on the first save: the
  unreadable file is set aside and writes are atomic (tmp + rename).
- The version reported to the licence server was "dev": it was read from
  window before main-panel assigned it.

---

## [2.6.78] - 2026-08-31

### Fixed
- The "restart Home Assistant" notice vanished the moment you installed a
  package. PackageSection auto-collapses once `installed` turns true, and the
  notice lived inside that section: it was hidden at the exact moment it needed
  reading. What stayed visible were the fields below, with entity pickers
  drawing from a list where the package entities do not exist yet. This affects
  every card that ships a package, not just one.
- The notice now sits outside the collapsible section, the section stays open
  while a restart is pending, and there is a button that validates the
  configuration before restarting. A "Already restarted" escape hatch clears the
  flag by hand: it lives in sessionStorage and survives a reload, so without it
  the notice hung around until the tab was closed.
- First install and update are told apart, with different wording: on a first
  install the entities do not exist yet, so there is nothing to configure.
- An `input_text` that was never set reads `unknown`, and that string landed in
  the field as if it were the chosen value, hiding the placeholder.

---

## [2.6.77] - 2026-08-27

### Fixed
- Small fix.

---

## [2.6.76] - 2026-08-27

### Added
- Person card: two compact layouts for when the card sits side by side with
  another on a phone — "Row" (avatar left, name and place right) and "Portrait"
  (the ring around the avatar *is* the battery level). Pick one under "On narrow
  screens" in the card settings, or keep the previous wide layout. The card
  measures its own width, so a wide column and a narrow one on the same page
  each behave correctly. On a narrow card the map becomes a corner button
  instead of a background — at that size it was unreadable and pushed the name
  and numbers off the card.
- Community links (TikTok, Discord) in Account and at the bottom of Settings.

### Changed
- Free trial is now 15 days for new accounts. Anyone already on a trial keeps
  the days they were given.
- Removing a column now moves its cards into the neighbouring column instead of
  deleting them. Only the last remaining column removes the row.
- The add-on now follows the recheck interval the licence server asks for
  instead of checking every hour regardless — far fewer pointless requests from
  installations whose licence has lapsed, while a renewal is still picked up
  within a day (and immediately on restart).

### Fixed
- Popup panel picker: opens upward when there is no room below.
- Security fix.

---

## [2.6.75] - 2026-08-19

### Added
- Built-in chips (Temperature, Solar, Battery, House load, Grid, Self-use, Rain)
  can now be configured from the gear button in the chip editor: pick which
  sensor they read, and change colour, icon, value format, unit and label. It
  starts pre-filled with the chip's own sensor, so it's ready to tweak. "Reset
  to default" puts the chip back to its native behaviour.
- Any chip can open a popup panel on tap — chosen from the same gear button.

### Fixed
- Popup panel picker: selecting an entry now works. It used to close the moment
  you touched an option, leaving the field empty. The list also opens upward
  when there isn't room below, so nothing is cut off by the dialog footer.
- The ball on the bubble navigation bar is now tappable, and the ⋮ menu closes
  again when tapped a second time. From the Store you can go straight back to
  Settings.
- Graphics quality score now reflects the real device. Phones were badly
  under-scored (an iPhone 15 read 32/100); the score is now a measured one.
- Security fix.

---

## [2.6.74] - 2026-08-15

### Changed
- The bubble navigation bar is now the default on phones and tablets. The
  classic row is still there in Settings → Mobile, and a device that has already
  been switched keeps what it was given.
- Bubble navigation bar: the row of pages scrolls when they no longer fit,
  instead of squeezing every label until words break mid-word. The notch keeps
  up with the scrolling, and the current page is brought into view.
- Bubble navigation bar: the ball now sits half in and half out of the bar, and
  the notch has the ball's own curvature instead of a wider curve of its own —
  it used to look like it was resting on a dip rather than seated in one.
- Bubble navigation bar: more contrast in the dark theme. The bar was almost the
  same colour as the page behind it, with its outline left to the shadow alone.

### Fixed
- Bubble navigation bar: the outline crossed over itself when the notch reached
  either end, because the limit accounted for the fillet but not for the rounded
  corner. A self-intersecting shape is filled patchily, or not at all.
- Store: long lines in a card's changelog ran past the edge of the panel instead
  of wrapping, and Markdown markers showed up as literal asterisks.

## [2.6.73] - 2026-08-14

### Fixed
- Light theme had no design tokens at all inside the panel. Oikos runs in a
  shadow DOM, where `:root` matches nothing, so the stylesheet is rewritten to
  `:host` at mount — but the rewrite required a brace right after `:root`, and
  the light block had gained a second selector. The whole block went inert:
  borders vanished, text fell back to plain black, accents went flat. The dark
  theme was unaffected, which is why it looked like a colour problem.
- Borders were missing on cards, chips and settings rows: `--border-color` was
  used in 26 places and never defined anywhere. An undefined custom property
  makes the declaration invalid, so the border was not drawn at all — invisible
  on a dark background, fatal on a white one.
- Light theme: tinted backgrounds and borders derived from a palette kept the
  intensity chosen for a dark background, where a 10% veil is enough. On white
  it is indistinguishable from white, so banners and buttons had no fill and no
  outline. They are now recomputed for the light side.
- Light theme: a palette accent too pale to be seen on white is darkened until
  it meets a 3:1 contrast ratio, keeping its hue.
- Light theme: secondary text went from a 2.4:1 contrast ratio to 4.8:1.
- The navigation bars and edit-mode chrome no longer take their colours from the
  palette: they have their own background, and an incomplete palette could make
  the active item lose its icon entirely.
- Licence checks: a definitive refusal is now cached, instead of asking the
  server again on every mount.

### Added
- Custom palettes: the light side is completed from the dark one when left
  unfilled.

## [2.6.72] - 2026-08-14

### Fixed
- Edit mode: the row-type, card-picker and card-settings dialogs did not
  respond to taps — neither the buttons, nor the ✕, nor the backdrop. Their
  overlay container disables pointer events so clicks fall through to the
  dashboard when it is empty, and these dialogs never re-enabled them.
- Light theme: the active navigation item lost its icon and its indicator when
  the active palette left a colour empty. An empty custom property is not the
  same as a missing one — it makes the property that reads it invalid, so an
  icon disappears instead of changing colour. The navigation bar no longer
  depends on the palette, and empty entries are no longer written at all.
- Light theme: text in the top and bottom bars was too faint to read. The bars
  have their own background, so their text now contrasts with that rather than
  with the dashboard's.
- Light theme: white cards on a white page had no visible outline.
- The dashboard followed the Home Assistant theme for text colour and font.
  Oikos runs in a shadow DOM, where those two properties are inherited from
  outside unless declared; they are now declared.
- Settings stored as plain values (navigation style, animated weather
  background) reverted after a reload: the copy coming back from the add-on is
  JSON-encoded and no longer matched what had been saved locally.
- iPhone: the bottom bar reserved the whole safe area below itself, leaving a
  strip taller than the bar.

### Added
- Navigation bar with a bubble: the active item rises into a circle that pops
  out of the bar, which curves under it. Settings → Mobile, per device.
- Custom palettes: the light side is now completed from the dark one when left
  unfilled, instead of falling back to the default colours.

### Changed
- Popup panels moved from Theme to the Popup section.

## [2.6.71] - 2026-08-13

### Added
- Page background: an option to extend it behind the top bar and the navigation
  bar, which used to stay white or black and cut the background into three bands.
- Screensaver: cards can be drawn in the light theme. They were locked to dark,
  which is unreadable over a light background. The per-widget solid plate now
  follows the same choice, so the four Live Energy boxes no longer show a dark
  band between them.

### Fixed
- Layout editor: a card could not be dragged into a column of another row. The
  drop target was picked by comparing centres, which never chose a wide, short
  column; it now follows the pointer, and targets are re-measured while dragging.
- Popup Panel: the card picker was a dropdown clipped by the settings panel,
  showing barely one entry out of twenty. It is now a proper window with the
  cards in a grid, grouped by category.
- iPhone: the bottom navigation bar sat against its top edge, with the safe area
  left empty below it.

## [2.6.70] - 2026-08-12

### Added
- Screensaver: a solid colour or gradient background **underneath** the widgets.
  Previously the two were alternatives — either a coloured background or cards —
  and could not be combined.
- Screensaver: interactive cards. Controls stay live without dismissing the
  screensaver, which is what a wall-mounted tablet needs. You choose how to
  leave: tapping the background, swiping up from the bottom, or both.
- Screensaver: climate widget, with entity selection.
- Screensaver: adjustable size for the background card, which used to run past
  the edge of the screen on tablets.
- Screensaver: arrows to decide which card sits on top when they overlap.
- Screensaver: widgets are elastic — the content stretches to the exact box you
  drew, like a distorted photo, instead of keeping its own proportions and
  leaving air around it. Turn it off per widget to keep the proportions.
- Screensaver: the gear now opens the settings of every widget, not only cards.
  A card's own settings are one step further in.
- Screensaver: optional glow behind the clock, in the colour of your choice.
- Screensaver: opacity can now be set per widget. The general value remains the
  starting point; a heavily coloured card and a pale clock on the same
  background need different transparencies.
- Device preview. Compose from your computer the layout you will see on the
  tablet, in both orientations, with a line marking where the simulated screen
  ends. The list holds only devices you actually use: each one registers itself
  the first time you open Oikos on it. The simulation stays on when you leave
  edit mode, so you see the finished result rather than one crowded with
  toolbars and labels that do not exist on the device.
- Solid colour, gradient or image background behind the dashboard pages, in
  Settings → Appearance. It is set **per device** — a wall tablet and a computer
  rarely want the same backdrop — and you pick which device you are configuring
  from a list, so the tablet can be prepared from your computer and left alone
  as a display. The image comes with a fit mode and an adjustable dark
  veil, since Oikos cards are drawn for a dark background and their text would
  otherwise disappear over a light photo.
- Page background: an option to give cards a solid background. Cards are
  semi-transparent, so over a coloured background they take on its tint and a
  dashboard turns uniformly green or blue. It overrides the card colour
  variable, so it fixes every card at once — third-party ones included.
- Screensaver: the same option per widget, for the same reason.
- Romanian translation completed.

### Changed
- Screensaver: a single style. The "classic" one was a subset of the widget
  editor; existing configurations are converted automatically, glow included.
- Screensaver: a card's settings open from the usual gear icon instead of a
  separate panel.
- Screensaver editor is far more responsive: dragging a colour picker used to
  leave it working for minutes after the mouse had stopped.

### Fixed
- Entity states now follow the Home Assistant vocabulary. A binary sensor is
  always `on`/`off` internally, but those words are never shown as such: HA
  translates them by device class — a door is Open/Closed, a motion sensor
  Detected. Oikos said On/Off everywhere, so the same entity read differently
  depending on where you looked at it. On a lock the two words mean opposite
  things. The vocabulary is now shared and exposed to cards through the SDK.
- The chips panel and the popup settings threw an error when opened.
- Store: after updating a card by some route other than the Update button, the
  entry stayed in "updates available" with the version it had at the last check
  — offering, for example, "Update to v1.1.2" with v1.1.3 already installed, an
  invitation to go backwards. The list is now recomputed against the version
  actually installed, and the navbar's update count follows the same result
  instead of holding its own.
- Store: a card that is installed but fails to load appeared as not installed —
  no Uninstall, no Update, and an "Install" button on something already there,
  precisely when you need to repair it. The Store now asks the add-on what is
  actually on disk: such a card is marked "not loaded" and offers Reinstall and
  Uninstall.
- Checking for updates on a community card could fail with an error instead of
  showing the available version.
- Screensaver editor: the climate widget was squeezed into the left half of its
  box with the right half empty. Alongside it the editor also drew the empty
  placeholder meant for widgets that have no preview of their own — the list of
  types was written by hand and climate had never been added to it.
- Screensaver: opening a card's settings drew the selected widget's frame on top
  of the settings window.
- Screensaver: the arrows that move a widget up or down the stack did nothing.
  The list is now the stack itself — first means in front — so a click is
  visible straight away even when nothing on the canvas overlaps.
- Screensaver: the climate widget only scaled with the width of its box, so in
  a short wide box the large temperature grew taller than the box and was cut
  off at the top. Its controls no longer wrap onto a second line either.
- Screensaver: the climate widget's buttons were each a different size, and the
  temperature could still be clipped. All the controls now share one geometry,
  the icons are vector rather than emoji, and the mode label has moved to the
  status line where it no longer stretches its own button.
- Screensaver: the clock only scaled with the width of its box, so a tall box
  was left half empty and a short wide one pushed the digits past the edge.
- Screensaver: the whole screen — every card on it included — was being redrawn
  once a second just to blink the clock's colon. Only the clock redraws now.
- Screensaver editor: dragging a card was jerky. Every mouse movement rewrote
  the whole configuration; it is now written once, when you let go.
- Settings: dragging a colour or a slider for the page background rewrote the
  configuration on every mouse movement — one localStorage write, one POST and
  one full redraw each time. The same accumulation was in the shared card
  settings (`Slider`, colour wheel), so every card panel had it. Writing now
  happens once you stop moving.
- The navbar clock redrew the entire bar, chips included, once a second. It is
  now isolated and ticks by the minute — which is all it displays.
- Device preview: the same device was listed several times — four iPads and
  four iPhones, all genuine and all the same tablet. Devices were identified by
  window size, which changes with the Home Assistant sidebar, the browser bars
  and the on-screen keyboard. Identification now uses the physical screen, and
  the entries already saved are merged.
- Device preview: the screen-edge line was drawn at the device's full height,
  ignoring the navbar and the navigation bar that eat into it. It sat lower
  than the real edge and promised cards as visible that are in fact below the
  fold. The chrome is now measured and subtracted.

## [2.6.69] - 2026-08-05

### Added
- Uninstall is now reachable from the licence block screen too: anyone who does
  not renew can remove Oikos from Home Assistant without editing files by hand.
  The licence itself is left untouched and stays reusable.
- Romanian language (translation in progress; anything not yet translated falls
  back to English).

## [2.6.68] - 2026-08-05

### Fixed
- Oikos silenced the browser console for the whole page, including other Home
  Assistant integrations. The same applied to the add-on logs.
- The downloadable diagnostics came out empty even when errors had occurred:
  errors are now recorded directly, without relying on the console.

## [2.6.67] - 2026-08-05

### Added
- A recovery screen in place of the black page: when something goes wrong Oikos
  stays usable and offers Retry, Reload and Safe mode.
- Safe mode: restarts without the additional cards, so you can get back in when
  it is a card that prevents startup. It turns itself off when you close the tab.

### Fixed
- A card whose settings failed took down the whole Settings page: the error now
  stays confined to its own panel.
- An error in a single card could silence the notifications of all the others.

## [2.6.66] - 2026-08-05

### Fixed
- A card that threw an error could bring down the entire dashboard instead of
  being isolated: it now stays confined to its own panel, with a Retry button.
- Irrigation and mailbox notifications were no longer being sent.
- Error messages and notifications are now translated into every language.

## [2.6.65] - 2026-08-03

### Changed
- Security fix.

## [2.6.64] - 2026-08-03

### Fixed
- Fixed a fault introduced earlier today that could block the dashboard with a "cannot reach the license server" message even though the server was perfectly reachable. Apologies for the disruption.

## [2.6.63] - 2026-08-03

### Fixed
- The dashboard could get stuck on a licence error with no way out when the connection to Home Assistant was unhealthy: it waited indefinitely for an internal handshake that never completed, so it never even tried to check the licence. It now gives up after a few seconds and uses the alternative route.

## [2.6.62] - 2026-08-03

### Fixed
- A temporary problem (server restart, connection drop) could leave the dashboard stuck on a licence error for hours: the failed result was reused at every page load without ever contacting the server again, so reloading did not help. The check is now repeated whenever the last result was negative.

## [2.6.61] - 2026-08-03

### Fixed
- The dashboard could report "Unable to reach the license server" even when the server was perfectly reachable — typically while Home Assistant was restarting. It now falls back to a direct check instead of giving up.

## [2.6.60] - 2026-08-03

### Changed
- Security fix. Updating the add-on requires confirming a new permission in Home Assistant.

## [2.6.59] - 2026-08-02

### Fixed
- Fixed a crash introduced by the previous translation work: some parts of the interface (room card, chip panel, entity history, store previews, screensaver energy widget and the forecast/yesterday settings) could fail to open with a blank screen or an error. Sorry about that.

## [2.6.58] - 2026-07-31

### Changed
- Clearer message when a licence cannot be activated, with a direct link to purchase.

## [2.6.57] - 2026-07-30

### Fixed
- Third and final localisation sweep, this time covering the parts a keyword search misses — single words. Colour names in the badge and chip editors, the built-in theme names, the history panel ("Last 24 hours", "History unavailable"), the popup condition editor (Label, Value, Operator, Days, Minute), the screensaver menu (Style, Background, Automatic activation), the chip panel, the Store buttons (Install, Reinstall, Installing, Preview, Loading) and the shutters badge are all translated now.
- Theme import and backup restore errors ("Invalid JSON", "Corrupt or invalid backup", …) now appear in your language instead of Italian.
- Cards now translate text shown outside the interface too: appliance names in the setup wizard and the notifications sent by the appliance, mailbox and irrigation cards. The Bolletta card had around 50 untranslated labels across its settings and summary tabs — those are done as well.

Thanks once more to @jannickhome, who kept looking after the first two passes.

## [2.6.56] - 2026-07-30

### Fixed
- Another sweep through the interface for anyone not using Italian: the sensor labels in the card settings (solar production, grid power, state of charge and all the others) are now translated, along with the shutters badge, the entity picker, the dashboard picker, the chip panel, the popup settings, several Store buttons and tooltips, and the empty messages that appear when there is nothing to show yet.
- The three tutorial steps (edit mode, organise the sections, add card) are now translated as well, including their tips.
- Reset descriptions in Settings now appear in your language.

Thanks again to @jannickhome, whose second report drove this pass.

## [2.6.55] - 2026-07-30

### Fixed
- If you use Oikos in a language other than Italian, several parts of the interface were still showing Italian. Dates and times now use your language everywhere: weekdays and month names in the clock and on the screensaver, the days in the solar forecast, and the timestamps on notifications, sensors and cards.
- Numbers are formatted according to your language too, instead of always following the Italian style.
- The weather description under the production forecast (Sunny, Cloudy, Rain…) is now translated. It also covers a few weather conditions that previously showed a raw English code, such as clear night and hail.
- The top bar is fully translated: the Home Assistant menu button, the connection indicator, refresh, the bell and the whole notifications panel — including "Card updates" and "Alerts".
- Various buttons that a screen reader would read out in Italian are now translated as well (switch dashboard, manage pages, show/hide the Home Assistant sidebar, solar toggle).
- The "Forgot password?" and "Change password" screens appear in German, Spanish and French instead of falling back to English.

Thanks to @jannickhome for the detailed report.

## [2.6.54] - 2026-07-13

### Added
- Screensaver: cards you already configured on your dashboards (including "Card YAML") can now be added as widgets with their own settings — the "Add card" menu has a new "From dashboard" group. Before, cards always appeared with default settings, so YAML cards showed up empty.

### Fixed
- Screensaver: cards are now always rendered with the dark theme inside the screensaver (and its editor preview) — with the light theme they appeared white and unreadable over the background.
- Screensaver editor: dropdown menus were unreadable (white on white) on some devices — options now use explicit theme colors.

## [2.6.53] - 2026-07-09

### Added
- Screensaver editor: optional grid overlay and snap-to-align ("magnet") with visual alignment guides against other widgets and screen edges/center.
- Screensaver editor: preview now uses the real aspect ratio of your device, with presets (16:9, 4:3, 9:16). Devices that run the screensaver register their resolution automatically and appear in the list — edit on your PC, preview exactly what the tablet will show.
- Screensaver editor: widgets can be dragged from anywhere on their body, clicked to select, nudged with arrow keys (Shift = larger steps) and removed with Del.

### Fixed
- Screensaver: widgets and cards are no longer cut off at screen edges — layouts saved on a different device are clamped into view and oversized cards scale down automatically.
- Screensaver editor: cards in the preview now render at the real device width, so their layout matches what you actually see on screen.

## [2.6.52] - 2026-07-03

### Changed
- Licensing reliability improvements.

## [2.6.51] - 2026-07-02

### Added
- The "update available" banner now shows both versions (e.g. "2.6.50 → 2.6.51"), not just a generic notice.

### Fixed
- Home Assistant's built-in cards (entities, glance, picture-elements, gauge, markdown, etc.) can now be used inside the "Native HA card" card — before they showed "unsupported type". Only custom (HACS) cards worked previously.

## [2.6.50] - 2026-06-26

### Added
- **Multiple PV plants (multi-inverter)**: you can now define several solar plants in Settings → Solar plants (name, kWp, photo, and entities for production, battery and grid). The energy cards show the **combined production** automatically; the Image Flow card lets you choose per card between aggregated total or a per-plant breakdown. If you have a single inverter, nothing changes.

## [2.6.49] - 2026-06-26

### Fixed
- Graphics quality (High / Medium / Low) now actually takes effect: before, switching it changed almost nothing. Medium removes blur and flattens shadows/transitions; Low turns off animations, blur and shadows for the smoothest experience on slower devices.

## [2.6.48] - 2026-06-26

### Fixed
- Configuring a card placed inside a Card Panel / Popup Panel now opens its settings correctly: before, the editor came up blank (white on white, no controls visible) because it lost the theme styles.

## [2.6.47] - 2026-06-25

### Changed
- When opening a support ticket, the diagnostics are no longer attached automatically: a new optional checkbox "Include diagnostics" lets you decide whether to share versions, errors and system status.

### Fixed
- The "Open ticket" button now shows a clear hint when it's greyed out (subject and message too short), so it's obvious what's missing instead of looking broken.
- Internal: clearer support reports (license state and de-duplicated repeated errors) to speed up troubleshooting.

## [2.6.46] - 2026-06-20

### Fixed
- The "update available" banner now also appears on computers kept open for a long time: the version is re-checked periodically and when you return to the tab, not only at first load.

## [2.6.45] - 2026-06-20

### Changed
- The diagnostics report (download / send to support) moved to the Support page too, next to tickets — no longer in Settings.

## [2.6.44] - 2026-06-20

### Added
- Login security: after 3 failed attempts the account is locked and can only be recovered via "Forgot password" (a temporary password is emailed, which must be changed at first login). Works from both the add-on and the website. The website account page now also lets you change your password.

## [2.6.43] - 2026-06-20

### Changed
- Support tickets moved to their own "Support" page in the three-dots menu (open a ticket + read/reply), instead of being inside Settings.

## [2.6.42] - 2026-06-20

### Added
- Support tickets are now fully interactive from the panel: Settings → My tickets lets you read replies and reply, without going to the website.

## [2.6.41] - 2026-06-20

### Fixed
- HACS cards: all of them now show up in the card picker. Some setups only listed 2-3 because their resources weren't all loaded — they're now preloaded in parallel at startup. Thanks to **G-LuKe** for the fix.

### Added
- Support tickets from the panel: Settings → Diagnostics → "Open a ticket". The diagnostics report is attached automatically, no need to go to the website.

## [2.6.40] - 2026-06-20

### Added
- Diagnostics: Settings → Diagnostics lets you download a technical report (versions, environment, installed cards/packages, recent errors, connectivity) or send it to support, which returns a short code to paste into your ticket. No sensitive data, license key masked.

## [2.6.39] - 2026-06-20

### Fixed
- Badge/chip popups (lights, openings, shutters, vacuum, custom badges) rendered unstyled — white, full-width, no labels — after the previous update. They now open correctly themed, above the cards.

## [2.6.38] - 2026-06-20

### Changed
- Package cards: after a package update, the card settings now clearly show that Home Assistant needs a restart to apply the new features (before you only saw it in the notifications).
- Premium cards now require an active subscription to load.

## [2.6.37] - 2026-06-20

### Changed
- HACS cards: removed the manual enable step (in Settings and the setup wizard). All detected HACS cards are now available in the card picker right away.

## [2.6.36] - 2026-06-20

### Fixed
- Badge popups (lights, openings, shutters, vacuum and custom badges) now open above the cards instead of behind them (iOS).

### Added
- Panel/popup container cards: each card you add inside can now be configured directly, with a settings button next to it.

## [2.6.35] - 2026-06-20

### Fixed
- The required `packages:` line is now added to configuration.yaml automatically at startup (with the folder), so card packages load without any manual step.

### Changed
- Animated weather background and graphics quality are now remembered **per device** (phone vs computer) and survive app restarts.

## [2.6.34] - 2026-06-20

### Fixed
- The "animated weather background" setting now stays off after reopening the app (it was reverting on iOS).

## [2.6.33] - 2026-06-20

### Changed
- License handling improvements.

## [2.6.32] - 2026-06-20

### Fixed
- Installing a card's package now works in Docker mode (the request no longer fails after a while).
- Icon picker no longer fails to open on some cards (fixed a broken lazy-loaded module).

## [2.6.31] - 2026-06-20

### Fixed
- Card translations (extra languages) now load correctly in Docker mode.

## [2.6.30] - 2026-06-19

### Fixed
- Installing premium cards now works in Docker mode.

### Added
- The current Oikos version is now shown in the License panel.

## [2.6.29] - 2026-06-19

### Changed
- Microsoft email addresses (Hotmail, Outlook, Live) are temporarily not accepted when signing up, because the confirmation email often doesn't reach them. Please use a different address (e.g. Gmail).

## [2.6.28] - 2026-06-19

### Fixed
- Subscription and plan pages now load correctly from any Home Assistant address.

## [2.6.27] - 2026-06-19

### Fixed
- With photovoltaic turned off, solar cards no longer appear in the "Add card" menu.

## [2.6.26] - 2026-06-19

### Fixed
- With photovoltaic turned off, solar cards (e.g. Tigo Panels) no longer appear in the Store.

## [2.6.25] - 2026-06-19

### Changed
- More consistent card layout in the Store: title on top, image below.

## [2.6.24] - 2026-06-19

### Fixed
- Premium card previews now show correctly in Docker mode.

## [2.6.23] - 2026-06-19

### Fixed
- Fixed several features (Store, settings, card management) that weren't working in Docker mode.

## [2.6.22] - 2026-06-19

### Added
- Image Flow card: new "Invert grid sign" and "Invert battery sign" options, for inverters that report values with the opposite sign (e.g. Sofar/Solarman).

## [2.6.21] - 2026-06-19

### Fixed
- Several fixes for Docker mode (settings, uninstall, card install).

### Added
- Image Flow card: the battery charge % can now be chosen directly in the card settings; if not set, the battery shows kW.

## [2.6.20] - 2026-06-18

### Added
- **Docker (Home Assistant Container) support**: Oikos can now run as a standalone Docker container and works from anywhere, Nabu Casa included. First-time setup is automatic — just restart Home Assistant once.

### Changed
- Security and stability improvements for Docker mode.

## [2.6.19] - 2026-06-18

### Added
- **"Add it automatically" for the packages include**: cards that need an HA package now offer a one-click button to insert `packages: !include_dir_named packages` into `configuration.yaml` (with a timestamped backup). If the file structure is unclear (commented/inline `homeassistant:`, an existing `packages:` with a different value) it does **not** touch the file and tells you to add the line manually.

### Fixed
- **Package install is blocked until the include is present**: previously the package YAML could be written even without `packages: !include_dir_named packages`, so HA never loaded it and the entities never appeared (leading users to recreate the sensors by hand). The install is now disabled with a clear, copyable hint until the include is added.

## [2.6.18] - 2026-06-18

### Fixed
- **Solar/FV cards are now hidden inside Card Panels and popups too** when the photovoltaic feature is turned off in Settings — previously the filter applied only to top-level cards and the Store.
- **No more console warning when no weather entity is configured**: the forecast fetch fails benignly and falls back to the entity attribute; the warning is now only logged for real errors.

## [2.6.17] - 2026-06-18

### Fixed
- **Registration page showed wrong trial/price** (stuck at the 15-day / €9.99 defaults): the page couldn't read `/api/public/settings` and `/api/public/plans` because the license gate blocked them before activation. They're now public, so the page shows the real values (e.g. 40-day trial) and the plan's actual price with its real period (e.g. **€9.99/year**, no longer divided into a misleading monthly figure).
- **HA connection form hidden in panel mode** (add-on and Docker): the host/WebSocket/token form is only relevant when running Oikos as a standalone web app outside Home Assistant. In panel mode the connection is automatic via `hass`, so the form is hidden to avoid confusion (it could show a stale host).

## [2.6.16] - 2026-06-18

### Fixed
- **Login screen now follows the Home Assistant language.** It defaulted to English regardless of your HA language; it now switches to HA's language (it/en/fr/es/de) as soon as HA is available, unless you picked a language manually.
- **Login footer showed a raw i18n error** ("key 'support (en)' returned an object instead of string"): the support contact line referenced an object key. Added a dedicated `needHelp` string in all 5 languages.

## [2.6.15] - 2026-06-18

### Fixed
- **Store: premium cards weren't recognizable on mobile.** The "Premium" badge only showed in the desktop layout, so on phones (compact list) premium cards looked identical to free ones. Premium cards now show a "PRO" mini-badge next to the name in the compact list too.

## [2.6.14] - 2026-06-18

### Fixed
- **Chip editor: Save button cut off on mobile.** The editor panel (92dvh, centered) overflowed below the browser bar, so the Save button was unreachable. On phones (≤720px) it's now a bottom sheet (anchored to the bottom, 94dvh) with safe-area padding, so Save/Cancel are always reachable.

## [2.6.13] - 2026-06-17

### Added
- **"Invert battery sign" option** (Settings → Energy flow): companion to the grid-sign option. Some inverters (e.g. Sofar/Solarman) report battery power with the opposite sign, so charge/discharge appeared swapped in the flow. Enabling it flips the battery sign across the Hero, Live boxes and Energy flow cards.

## [2.6.12] - 2026-06-17

### Added
- **"Invert grid sign" option** (Settings → Energy flow): some inverters/meters (e.g. Sofar/Solarman) report grid power with the opposite sign to Oikos' convention, so the flow showed "drawing from grid" while the system was actually exporting (and vice versa). Enabling the option flips the sign across the Hero, Live boxes and Energy flow cards.

## [2.6.11] - 2026-06-12

### Fixed
- **Card translations now update correctly after a card update**: new i18n keys added by an updated card (e.g. a new state label) showed up as the raw key (like `subtitle.charging`) until a full page reload, because the translation registrar skipped a namespace already loaded in the session. It now always merges/overwrites, so updated card translations apply immediately.

## [2.6.10] - 2026-06-11

### Fixed
- **iPad: the bottom navbar could be dragged up, revealing a black gap below it.** iOS rubber-band overscroll on the scrollable content was chaining up to the Home Assistant page body, lifting the whole panel. Overscroll chaining is now contained on the scroll container and on `<body>`, so the layout stays anchored.

## [2.6.9] - 2026-06-11

### Fixed
- **"Open Oikos on startup" now writes to the correct setting**: the previous version stored the preference under the wrong user-data key, so Home Assistant never read it back and the toggle had no effect. It now updates the same per-user `core` setting the HA profile dashboard selector uses (verified against real HA storage), merged without touching your other preferences.

## [2.6.8] - 2026-06-11

### Fixed
- **Add-on build no longer risks failing on `npm ci`**: the image build now uses `npm install` (with the shipped lockfile kept for deterministic versions) instead of `npm ci`. `npm ci` hard-fails on any package.json↔lockfile mismatch — including differences between the npm that generated the lock and the one in the Alpine base — which could break the add-on build on some setups. `npm install` honors the lockfile but doesn't crash.

## [2.6.7] - 2026-06-11

### Fixed
- **Backup restore now actually restores background images** (they were silently lost): the image-restore request used a wildcard `image/*` content-type the server couldn't parse, so every uploaded background dropped on import. Fixed the content-type on both sides; cards that fail to reinstall (or when the backend is unreachable) are now reported instead of silently swallowed.
- **"Open Oikos on startup" cleanup no longer risks an invalid `configuration.yaml`**: removing the legacy `default_panel` line could orphan other keys under `frontend:` (e.g. `themes:`) when a blank line sat between them — exactly the kind of invalid config that blocks an HA restart. The cleanup is now line-based and leaves a non-empty `frontend:` block intact.
- Backup seal memory limit lowered to 64 MB to avoid OOM on low-RAM HA OS devices.

## [2.6.6] - 2026-06-11

### Changed
- **Reproducible add-on dependency builds**: the add-on now ships a `package-lock.json` and installs with `npm ci`, so the entire dependency tree (the 4 direct packages plus their ~66 transitive ones) is frozen to exact versions — previously only the 4 direct packages were pinned and the rest were re-resolved on every build. Installs are also slightly faster and stricter.

## [2.6.5] - 2026-06-11

### Fixed
- **"Open Oikos on startup" now actually works**: recent HA versions resolve the default dashboard from the *per-user* setting stored server-side (`userData.default_panel`) before looking at the browser's localStorage — so if you had ever picked a dashboard from your HA profile, the toggle was silently ignored. The toggle now writes the per-user setting via WebSocket (applies to your user on **all devices**, no restart) with localStorage kept as fallback for older HA versions.

### Changed
- **Backups are now encrypted**: the exported file (`.oikosbackup`) contains your license key and full configuration, so it is sealed with AES-256-GCM by the add-on — it can't be opened with a regular unzip, and a tampered/corrupted file is detected and rejected on import. Old `.zip`/`.json` backups can still be imported.
- **Add-on build installs dependencies online again** (vendored `node_modules` removed): versions stay pinned exactly, the Alpine base image stays pinned at 3.21.

## [2.6.4] - 2026-06-11

### Added
- **One-click uninstall** (Settings → Uninstall): removes everything Oikos installed on Home Assistant — dashboards and settings, installed cards, uploaded images, YAML packages, the sidebar entry in `configuration.yaml` and the browser data — with a double confirmation. Other custom panels in `configuration.yaml` are left untouched, and a timestamped backup of the file is kept. The license is not affected: reinstalling on the same HA restores it. After the cleanup, just uninstall the add-on from the Supervisor and restart HA.

## [2.6.3] - 2026-06-11

### Changed
- **Offline, reproducible add-on builds (HA OS)**: the Supervisor builds the add-on image directly on your device — previously this ran `npm install` at build time, which could fail with flaky DNS/registry and produced non-deterministic images. Dependencies (pure-JS, no native binaries) are now shipped pre-vendored with the add-on and the Alpine base image is pinned (3.21, Node 22) instead of `:latest`. Installs and updates are faster, work offline, and behave identically on every architecture, Raspberry Pi included.

## [2.6.2] - 2026-06-10

### Changed
- **Full 1:1 backup**: Settings → Backup now exports a ZIP containing the whole configuration, the uploaded background images and the list of cards installed from the store. On restore everything comes back exactly as it was: images are written back under their original names and cards are reinstalled automatically. **License-aware**: premium cards are reinstalled only if the subscription is still active — if the license has meanwhile dropped to trial/expired they are skipped and reported (their layout configuration is kept, so re-subscribing and reinstalling restores them in place). Old `.json` backups can still be imported.

## [2.6.1] - 2026-06-10

### Fixed
- **"Open Oikos on startup" no longer breaks Home Assistant restarts**: the toggle used to write `frontend: default_panel` into `configuration.yaml`, an option recent HA versions reject as invalid — blocking every restart until the line was removed by hand. The preference is now stored in the HA frontend itself (same per-device mechanism as the profile dashboard selector): it takes effect immediately, needs no restart, and the add-on automatically cleans up the invalid line left by previous versions on next boot.

## [2.6.0] - 2026-06-10

### Security
- **Add-on no longer exposes port 3000 on the host network.** The dashboard talks to the add-on exclusively through the HA ingress proxy, but the published port also exposed — without any authentication — the Supervisor-authenticated WebSocket proxy, HA service calls, all entity states, and the license key to anyone on the LAN. The port mapping has been removed and, as defense in depth, the server now rejects API and WebSocket requests that don't come from the HA ingress network (developer override: `OIKOS_ALLOW_DIRECT=1`).
- **Rate limiting on login/registration**: the add-on no longer forwards credential brute-force attempts to the license server (max 10 requests per minute per client).

### Added
- **Health check + Supervisor watchdog**: new `/api/health` endpoint and `watchdog` entry in the add-on config — if the server hangs, the Supervisor restarts the add-on automatically.
- **Backup management**: entity-registry snapshots can now be downloaded and deleted via API, with automatic rotation (the 20 most recent are kept).
- **Multilingual add-on status page**: the page shown when opening the add-on URL directly is now served in EN/IT/FR/DE/ES based on the browser language.

### Changed
- **Server errors are now translatable**: every user-facing error from the add-on carries a machine code (e.g. `premium_required`, `zip_too_big`) that the dashboard translates into the 5 supported languages. Previously the raw Italian text from the server was shown to all users.
- **Much smaller Docker image**: the add-on image now installs only the four runtime dependencies the server needs, instead of the entire dashboard frontend stack — significantly faster installs and updates, especially on ARM boards.
- **`configuration.yaml` backups are timestamped** (last 5 kept). The previous single `.oikos.bak` file was overwritten on every change, so two consecutive edits lost the original.

### Fixed
- **Card translations now self-heal**: if i18n files couldn't be downloaded when a card was installed (e.g. HA was offline), the add-on retries on the next boot instead of giving up forever.
- **Shared realtime stream protection**: WS subscription commands are rejected on the generic command endpoint — a subscription opened by one browser would have leaked its events to every connected client.
- **Unique upload filenames**: concurrent image uploads could overwrite each other (timestamp-only names); a random suffix is now added.
- **License-expired responses now include CORS headers**, so the dashboard shows the real message instead of a network error.

### Removed
- Unused `share:rw` permission (smaller attack surface), dead code in the server and start script.
