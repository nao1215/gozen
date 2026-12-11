# Changelog

Changes not yet released are tracked under Unreleased. All packages and the gozen command share one module version. The compatibility boundaries are commands, YAML definitions and saves; Go implementation packages are internal.

## Unreleased

### Added

- Visual change: upright pictures in a stacked space cast a soft contact shadow on the floor under them and take the scene's light: the night's blue as `daylight` falls and the color of nearby `lights`, so people and furniture no longer float or glow at dusk. Full daylight leaves them as painted.

- `space.floor_regions` give the floors of a rectangle on one level their own building material, and a stair its own `material`: a paved street, a wooden inn and a carpeted shop in one location. Tops, slab edges, treads and risers use them; ceilings and collision are unchanged. Visual change: the Lantern Quarter sample is retextured with CC0 Poly Haven photographs: a cobbled street, a plastered half-timbered inn with board floors and a wooden stair, a brick shop with a marble mosaic floor, a stone building with a stone stair and clay roof tiles.

- A building material with `frames` animates: the pictures play in turn at `fps` frames a second (default 12) on every wall, floor, stair and roof that uses it, for a torch, water, a sign or a screen. At most 256 frames in one space. Visual change: the Lantern Quarter shop's sign blinks.
- `space.render_width` raises the 640-pixel width the 3D view of a stacked space is drawn at before it is scaled to the window, up to 3840, for sharp facades on a desktop game. Omitted, the view is drawn as before.
- A building material's `normal` map (OpenGL convention, as Poly Haven's `nor_gl`) gives it relief under the sun and lights, and `glow` makes it shine by itself, for lit windows, signs and screens.
- `space.lights` are up to 16 point lights (lanterns, lit rooms) with reach, color, power and flicker; full-height walls block them, and upright pictures are lit by the lights around them. `space.daylight` dims the sun and the sky from day (1) to night (0).
- `space.openings` cut recesses with real depth into the faces of full-height walls: windows, niches and shop fronts whose back shows a material and whose sides fold the wall's own material around the rim.
- Visual change: the Lantern Quarter is set at dusk at its full 960-pixel width, with normal maps, lanterns, recessed glowing windows in the shop and the inn, and a cobbled street laid as floor regions.
- The README and the site's top and Install pages show how to install the gozen command on Windows with Scoop from the nao1215 bucket.

### Changed

- Building from source now needs Go 1.26.12 or later (was 1.26.11). Go 1.26.12 fixes the `net/http` advisories GO-2026-7049, GO-2026-7051 and GO-2026-7052, which govulncheck finds reachable from gozen on the earlier patch.
- Visual change: building material pictures are kept at 512 pixels a side instead of 256 and filtered bilinearly, so a picture on a wall stays sharp up close.

### Fixed

- `move` with `at` into a stacked space arrives on the story that has the character. It always arrived on the lowest story, so a tower built from several locations could not come back down onto the top floor of the one below, and `gozen check` rejected such an `at`.

## v0.28.0 - 2026-11-26

### Added

- A page button with `corner: true` sits small at the right end of the page's app bar, where it does not scroll and takes no line of the page: a setting kept by the title, such as a language switch. It is a plain button, not on a card, in columns or at the bottom, and is tapped, focused and picked as the page's other buttons are.

### Fixed

- A line no longer breaks inside an amount: digits, separators and a currency sign stay on one line, so `¥280,000` breaks before the amount instead of as `¥280,` / `000` (#254).
- Under `screen.adapt`, the message window breaks a line for the window it is shown in. A line broken for `game.yaml`'s wide screen ran past the window on a phone held upright, and a choice was as wide as on the wide screen (#255).

## v0.27.0 - 2026-11-25

### Added

- A browser export opens again without a network once it has been played (ADR 0065). The export writes `sw.js`, a service worker the page registers: it asks the host first, keeps every file the page reads and answers from them when the host cannot be reached. Online the page plays the export the host serves now, and the files of an earlier export are removed once the new one has come whole. The recorded voices of a stream are kept once heard. Service workers need an HTTPS host or `localhost`.
- A phone page can be a small app of its own. A page button with `stay` keeps the phone up: its `set` and `event` run and the same page comes back at once, so number keys can toggle before a button that puts the phone down. Page buttons and texts with `columns` (2 to 8) share a line as cells, lit by `selected` in `ui.phone.accent` or, with `marked`, in `ui.phone.mark`; `round` draws a cell as a ball. `card` groups rows on a card of `ui.phone.card`, `bottom` pins a row to the bottom of the screen, `style: secondary` draws a softer button in `ui.phone.soft`, `size: display` is a large figure, and `bar: large` writes the page's title large on its own ground instead of on a bar of `color`. A page cue with `still` is shown and put down at once, so pages that follow each other read as one screen. Visual change: a page's own buttons are filled with `ui.phone.accent` when the game gives one, and a page shown again after a button that stays keeps the last one drawn until it comes, instead of showing the scene under it for a frame.
- `place: left` or `right` holds the phone a third of the way in from that side, with the scene beside it in view and not dimmed, for a character who reacts to what the phone shows.
- A chat with `auto` shows its whole exchange at once and puts itself down after six seconds of reading (a press sooner), for an exchange that plays out by itself.
- `autosave: EVENT` writes the autosave from inside an event, and loading it starts `EVENT` at the place, so a game whose play is one event that never returns to the field (a phone page in a loop) keeps its progress.
- `screen.adapt: true` turns the screen with the window: a window taller than wide gets an upright screen of its shape, a wide one keeps `width` x `height`. A web export of such a game asks no one to turn the phone and does not lock the app's orientation.
- A location with `bare: true` shows only its background: no header with its name, no money, meters, menu or party over it.
- `language: CODE` shows the game in another of `game.yaml`'s languages and keeps it in the settings; `language: next` goes to the next one, so one button switches between them.
- `gozen check` counts the texts of phone cues (titles, rows, messages, notices) as texts of the game, so their translations are checked, and no longer asks to translate a text that is only a number or an expression.
- The `weather` command makes rain, snow, petals or embers fall over the scene (`power`, `wind`, `color`), and `tone` colors it with a preset (`gray`, `sepia`, `night`, `dusk`) or its parts (`color`, `gray`, `bright`, `vignette`) (ADR 0066). Both last until changed, ease in over `seconds`, are kept in saves, and are drawn over the place, its pictures and portraits and under the windows, not in battle. They need schema version 12. Visual change: After the Pass lets snow fall on the hill and colors Brenna's memory, and Go Zen colors the memory of the brass wall and scatters petals over the final square. When the weather changes or stops, the old drops thin out over the change, and a new kind starts spread over the whole screen. The README and the site show them in Go Zen: the plaza in rain at night, snow, petals in sepia and embers at dusk.

### Changed

- Breaking: the title screen is written under `ui.title`, beside `hide_disabled`: `title_background` is now `ui.title.background`, `title_art` is `ui.title.picture`, `title_figures` is `ui.title.pictures`, `title_text` is `ui.title.text` and `title_music` is `ui.title.music`. In the text, `subtitle_size` and `subtitle_tracking` are now `subtitle: {size, tracking}`. `ui.title` needs schema version 10 only for `hide_disabled`.
- Breaking: the phone's colors are `ui.phone: {background, text, muted, accent}` in place of `ui.phone_background`, `ui.phone_text`, `ui.phone_muted` and `ui.phone_accent`.
- Breaking: an expression that picks a line's face or text, or an option's label, is written in the key itself, `face: {expr: ...}`, `text: {expr: ...}` and `label: {expr: ...}`, in place of `face_expr`, `text_expr` and `label_expr`.
- `gozen check` names where a moved key went (`unknown field "title_music" (now ui.title.music)`).
- An enemy without `image` uses `assets/enemies/<id>.png` when that file is there, a monster without `monster_class` uses `monster_<family>` when the game has that class, and a stat left out of an enemy or a class is 0 (`mhp` stays required).
- A tactic row without `condition` uses `any`.
- A reaction book's tag may list its whole words apart, `{words: [...], whole: [kid, kids], except: [...]}`, the same as `{word: kid, whole: true}` for each.
- The samples write less: the space samples and After the Pass drop the combat setup they did not use (visual change: the space walk no longer shows a Walker panel with HP and MP), Go Zen drops the enemy pictures, monster classes, zero stats and `condition: any` that the defaults give and copies its chests with a YAML anchor, and the cookbook and the skill show the anchor. 13 YAML words are gone and none was added; a test keeps the exceptions to the word rule from growing.

## v0.26.0 - 2026-11-19

### Added

- The setting "Text size" draws the lines of the message window larger (Normal, Large at 1.2 times, Very large at 1.4 times), two lines a page instead of three so they stay inside the window. The line shown is paged again at once, and the size is kept with the settings.
- A browser export can be added to a phone's home screen: every page names a web app manifest (`manifest.webmanifest`) that opens it fullscreen, turned the way the game's screen is, and `web.icon` gives its icon, a square PNG under `assets/` of 192x192 or more copied beside the page as `icon.png`. `gozen check` reports an icon that is missing, not a PNG, not square or smaller.
- A phone held the other way from the game's screen is asked to turn, in the first of the device's languages the game offers, and can play as it is. Fullscreen in the settings keeps the screen turned the game's way where the browser can lock it.
- The page hidden in the middle of play (another app on a phone, which may close the browser's page unseen) writes the autosave where the save screen could save, so the next visit continues from it.
- After a touch, the title's hint explains the taps instead of the keys.
- After the Pass, the novel sample, has a home screen icon.

### Changed

- The settings list "Text size" under "Text speed": a script that moves to a row by counting presses moves one more to reach the rows after it.

## v0.25.0 - 2026-11-19

### Added

- Saves keep a picture of the scene. Each save writes a 320x180 JPEG of the last frame with nothing over the scene (no menu or book) beside it, as base64 text (`save1.jpg.b64`), shown at the left of its row on the save and load screens. Visual change: the rows of those screens are taller and wider in a game that draws.
- `ui.saves.slots` sets how many slots the player saves to (3 by default, up to 99; the rows scroll), and `ui.saves.quick` adds Q.Save and Q.Load to the novel band: one quick slot (`quick.json`) written at once without a menu, and read back after one question. A script presses them with `press quick_save` and `press quick_load`.
- The backlog plays a line's voice again: a voiced line shows a ▶ at its left, and a click or tap on it replays the voice and keeps the log open.
- `gallery.endings` lists the game's endings in an Endings tab of the gallery, after Scenes: each by `id`, `title`, a `flag` or `when` that reaches it, a `hint` shown under ??? until then and a `picture`. A reached ending is kept in the gallery record across saves and new games and checked again before the game returns to the title, so a flag set on the line before `end` counts. `gozen check` reports an ending without an id, a title or a way to reach it and two endings with one id, and counts an ending's flag as read.
- Ruby: a line marks the reading of a word with `|base《reading》`, or `漢字《かんじ》` for a run of kanji, drawn small over the base in the message window. The backlog shows the base, and `gozen check` measures the line without the marks.
- The titles of the gallery's pictures are translated by `lang/<code>.yaml`, as the scenes' titles were.
- After the Pass, the novel sample, keeps six save slots with Q.Save and Q.Load, lists its three pictures and three endings in the gallery, and shows ruby in its Japanese lines.

### Changed

- CI scans the repository with gosec and Trivy on every pull request (Trivy covers dependency vulnerabilities, committed secrets and misconfigurations, and also runs daily). Workflow actions are recorded in `.github/workflows/actions.lock`, which CI verifies against the pinned commits.
- Building from source now needs Go 1.26.11 or later (was 1.26.10). Go 1.26.11 fixes the `net/http` advisory GO-2026-6859, which govulncheck finds reachable from gozen on the earlier patch.

### Fixed

- The save and load screens opened from the novel band, and a question asked from it, are drawn over the standing portraits and the message window; they were drawn under them.

## v0.24.0 - 2026-11-10

### Added

- A phone page chooses by a tap on the row itself: an `item`, or a single `picture`, may carry a `button` (with `id` and `set`), so a shop picks the product row and a supporter page the tier instead of a separate Yes or No button. The office sample's shop and supporter pages now work this way. Visual change: those sample pages lose their separate buttons.
- A script's `pick` presses a button of a phone page, home or contacts by its label (those on the screen), and `look` lists them, so scripted play and captures reach phone apps as a tap does.
- Add dango checks that every decimal number the example and fixture games define is refused by `gozen check` when it is NaN (`TestNumbersAreFinite`) and that `internal/model` converts no decimal number to an integer by the platform's rule (`TestModelFloatToInt`).
- Add a dango check that current documents cite Go files that exist and never by line (`TestCodeCitations`), after several architecture notes kept citing moved files and drifted lines.
- Add dango checks that an error about an option is a usage error (`TestUsageErrors`) and that a fixed set of option values is declared with `clihelp.Choices` instead of being checked by hand (`TestDeclaredChoices`).
- Add a dango check that a whole picture is decoded only after its header was checked against the picture limits (`TestBoundedPictureDecode`), with a short list of the decodes bounded another way and the reason of each.

### Changed

- Screens ask Yes or No only before something that cannot be taken back (a save written over, a load, the way back to the title, a monster released), and a tap outside that question is No. Elsewhere the thing itself is pressed: the phone has a home bar (and a chat's back chevron works) in place of the key hints under it; a second tap on the map point a selection panel shows travels; the ranch swaps at once with a notice that undoes it and asks once for a fusion; stronger equipment is offered by a notice that can be pressed instead of a question over the field; a fallen party chooses between Retry and Give up (a script's `pick` uses those labels); a tactic row turns on and off by its mark; the shop's quantity box has minus, plus, Buy or Sell and Cancel buttons; member cards, the status page, the skill tree, the picture review and the relation chart have something to press. Recordings made before this change that pass through a removed question no longer replay.
- The ranch's greeting is the game's: `breeding.keeper: {name, text}` (translated by `lang/<code>.yaml`). The engine no longer names a keeper; without the field a neutral line shows under no name. The ranch's, the phone store's and a hosted game's words go through the language catalog.
- The manual subcommands of `gozen mosaic` (`list`, `show`, `view`, `add`, `drop`, `grow`, `skip`, `mark`, `clear`) each have their own help: usage (`<game-dir> <IMAGE>`, and `<game-dir>` alone for `list`), summary, description, examples and option groups. An option that a subcommand does not read is no longer registered for it, so `list --rect`, `add --by`, `skip --rect` or `mark --size` is an unknown option with exit status 2 instead of being accepted and ignored. Breaking for scripts that passed such options; `grow --box` and `drop --poly`, which already failed with exit status 1, now fail with 2.
- `gozen models fetch` does not download a model that is already in the cache with matching checksums. Its usage names the operand `[NAME ...]`, as its description does.
- A `--fix` file that does not exist is an error for every `gozen mosaic` subcommand. It used to be read as no fixes, so `auto` exited 0 without the hand-written regions. A `--manual` file may still be absent.
- Add a dango check that every YAML decode of `internal/base` and `internal/model` runs inside `decodeguard.Run` (`TestYAMLDecodesAreGuarded`); a theme's colors, a package catalog and a `YAML` path lookup were decoded outside it.
- Add a dango check that keeps the loaded game definitions read-only outside `internal/model/gamedata` (`TestDefinitionsAreImmutable`): a game's own additions go on the view its state owns.
- Add a dango check that every command list reachable from the game data is read by the one shared walk (`TestCommandWalkerCoverage`), so a definition that gains commands is resolved, indexed, translated and named alike.
- Add dango checks that a test file under `cmd/` and `internal/` is named after an implementation file beside it (the existing others are a baseline that may only shrink), that every CI path filter matches a file, that `cmd/gozen` creates outputs through the publication helper and that commands do not read the wall clock, each outside a short allowlist with reasons. Every test of `internal/dev/hygiene` must now belong to a decision, so the English-comment, `FitLines` and CI retry checks run in `dango lint` too.

### Fixed

- YAML with a tag on a single value (`names: !x 0`, `add: !!str 0`) is refused with the line and column before it is decoded, in game data, books, scripts, fix files and prompt catalogs. The decoder dereferenced nil on such a value under a list; the panic was caught, but on Windows catching it could corrupt memory and end the process later. Gozen's formats use no tags; a tag on a mapping or a list is still read as before.
- The face-box warnings of `gozen check` name the command that exists, `gozen faces`, instead of the retired `gozen art faces`; the top-level help lists every `sim` command (`routes`, `breed`, `script` and `batch` were missing), and each `gozen mosaic` region command (`list`, `show`, `view`, `add`, `drop`, `grow`, `skip`, `mark`, `clear`) has a summary of its own in its help instead of one shared line.
- The site no longer documents options and commands that do not exist: `--dir` of `gozen run` (live reload comes with `--dev`), `gozen routes` (`gozen sim routes`) and `gozen mosaic manual`; the expression functions `range`, `first`, `has`, `str` and `grouped`, the event name `roamers` and `gozen capture --against` are described.
- Touch and pointer parity in play: a finger dragged over a list longer than its rows scrolls it (choices, menus, settings, the sortie's generals, planning tables and timelines, the backlog, the profile grid and list) and its lift chooses nothing, and the ▲ and ▼ of such lists are buttons that scroll a page. The formation screen, the monster book and the character list take clicks and taps (the monster book's keys on the foot of the screen are buttons, now in the game's language), a dungeon opens the menu with the right click, two fingers or a long press, a free-move space walks while a press is held on the view, a birth's result passes with a click, AUTO in a battle stops with a tap on its label, and a tap on a save or fusion that cannot be made says why. A click outside the member cards no longer spends the item being used, the undrawn bar of a bare choice is no longer pressed, sortie slots beyond four stay on the screen and off the buttons, and the profile chart's wheel only zooms. The mute key and the development panel's Command tab no longer take typed letters as hotkeys. Visual change: the formation screen is drawn as a list.
- A free item (price 0) can be bought without money: its count no longer falls to zero. The shop's message says when the rules refused a trade instead of reporting a purchase.
- On the phone, a clip's thumbnail in a chat plays again by a tap, the part of a chat's picture under the header takes no tap, an app's launch error leaves the home screen once another app opens, and a home screen's installed apps and a store's rows rise with the phone instead of popping in.
- An invalid option value is an argument error everywhere: exit 2 with a code and the `--help` hint. Before, `gozen sim dive` exited 1 without a code for an unknown `--rest-event`, `--floor-event`, `--scene-event`, `--back-item` or `--supplies` item (an unknown `--boss` troop already exited 2), `gozen sim battle` did so for an unknown `--party` actor or `--gear` item, `gozen new ''` for the empty directory name, and `gozen mosaic` for `--quality`, `--threshold`, `--shape`, `--passes`, `--labels`, the view and geometry options (with the inference requirements appended).
- A rejected choice lists only real values: `gozen check --only bogus` said `--only must be , structure, or layout`. `--template` of `new`, `--as` and `--compare` of `sim campaign` and `--target` of `export` are checked and worded the same way (GZN2202), and two choices read `A or B`.
- `gozen sim dive --arrival-saves DIR` writes the directory only after the run, so a command rejected for another option no longer leaves an empty directory that makes the corrected command fail with "output already exists". `--shops`, `--boss`, `--guards` and `--supplies` trim the spaces around their elements as the other lists do; an empty element is reported instead of dropped.
- `gozen sim dive` refuses a location nothing can be fought at (no `encounters.troops` and no `--boss` or `--guards`) instead of printing a table of zeros with exit 0.
- A refused `gozen trace --repro ... --out DIR` leaves no bundle directory, and a command whose output build fails removes the parent directories it made for `--out`. A reproduction bundle's `repro.sh` runs from the bundle with the game directory written in full; a relative `game_dir` no longer breaks it.
- `gozen trace --only KIND` and `--from SECOND` print records in the language of the trace; before, hiding the start record printed them in the default language.
- `gozen sim design` counts a troop that guards several floors on the same floor in every run (the shallowest); before, the floor changed from run to run with the same seed. Its report names the `--root` directory given instead of `build/designeval`, and a difference that cannot be formed is no longer marked as within the target.
- `gozen sim script --trace FILE` refuses the `--script` file itself, which the trace would have replaced.
- `gozen faces` names a directory that is not a game with GZN1110, refuses an existing `--preview` before it rewrites `assets/faces.json`, and reports two pictures that would share one preview name.
- `gozen mosaic auto` processes an image whose file name contains a space; such a name in the YAML was skipped without a word, so the image was left unprocessed. A missing image with a space in its name is reported when it is written as a path.
- `gozen mosaic inspect` reports the block size of a mosaic, not a divisor of it: a correct 16 pixel mosaic was measured as 4 and reported as `todo`. The measurement reads each pixel once; on a flat-colored region it did not finish in practice.
- `gozen mosaic inspect`, `view` and the manual subcommands find the output of a WebP image (`<name>.webp.png`): `inspect --redetect` reported a finished WebP image as `todo`, and naming the output file failed.
- Every `gozen mosaic` subcommand reads `IMAGE` the same way. The asset comes before a file of the same name in the working directory (the documented `gozen mosaic skip --manual edits.yaml game pattern.png` failed there), a backslash separates directories (`assets\a.png` was read as `assets/assets/a.png`), and `auto` accepts a leading `assets/` and a file path as `inspect` does.
- `gozen mosaic auto` records the images it finished in `report.json` when a later image fails; they were left in `--out` without a report.
- With several invalid options, `gozen mosaic` names the same one every time (`--threshold`, then `--sure`, then `--margin`).
- A cached model is checked against its SHA-256, not only its size, before it is used as the default model. The check is made once and recorded in `verified.json`, so later commands compare only size and modification time.
- `gozen prompt` rejects a catalog whose layer has defaults fewer than its `min`; `prompt lint` passed it and `gozen prompt` could not build it.
- The JSON result of `gozen prompt` keeps one shape: `diagnostics` is `[]` instead of `null` when there are none, and a polarity tie keeps `words` and `dropped` as lists with the catalog's `dialect` and `negative_limit`.
- Generated dungeon floors: a maze of corridors only (`rooms: 0`) keeps its floor when filling its dead ends would leave fewer than 9 cells, so a dive no longer stops the game on such a seed and every floor has its stairs down. A hand-drawn floor with a part shut behind a solid tile (a locked door) gets its `place` characters again, in the part walked to. The `size` of `generate` and the `count` of `place` read `floor` only, since a loaded save builds the floor again: `gozen check` now refuses `var`, `flag`, `rand`, `chance` and the other state names there (a roamer's `count` still reads them), where before the floor could come back as another map with its opened chests and seen cells forgotten. A negative `var.dive_seed` gives the same floor on every platform.
- Roamers: one with `appear` and `troops` but no `meet` starts its battle when met; `far` and `sight` are at most 65025 and a `far` beyond the floor no longer slows the dive; `var.roamer_fled` or `var.roamer_beaten` set to a number that is no roamer's no longer stops the game.
- A thing and a spot of one stage may not share an id (`gozen check` reports it): their `once` kept one record, so using one spent the other.
- Free movement on stacked levels keeps the `once` of a solid tile bumped from the stairs below for the tile's own level, and a `walk` to a slide tile finds the way onto it.
- A campaign region whose `area` lies wholly inside another region's, or repeats it, is reported as overlapping. Before, only areas whose edges cross were found.
- `gozen release` with an `asset-policy.yaml` that names no `extensions` checks the default pictures (`.png`, `.jpg`, `.jpeg`, `.webp`), and an extension written in upper case matches; before, such a policy made the referenced-picture check find nothing. An extension without its dot is refused.
- A reaction line with a `}` before a field (`} hello {from}`) fills the field, as the book's check accepted it; before, the line was shown with `{from}` unfilled.
- A game package whose ZIP has bytes after its end record, or an earlier end record whose comment holds the real one, is refused before its directory is read.
- Building a release tree with an empty source or output path is refused instead of deleting and rebuilding the working directory.
- `gozen check` and every load refuse numbers that could not be played: a decimal number written as `.nan` or `.inf` anywhere in the definitions (a `resist`, a state's `stats`, `drain`, a dungeon's `darkness` and `loops`, a tile's `size`, a map's `label_size`, `ui.novel_window`, a material's `opacities` and the rest, which a range check let through), in a reaction book (a word's `weight`, `mood`, `mood_min`, `mood_max`, `likes`, a rule's `delta`, a remembered `add` and `time`) and in a puppet's `talk.bounce`; a negative `price`, enemy `exp` and `gold`, skill `mp`, drop `chance`, `music.bars`, `music.beats_per_bar`, song `bpm` and `loop_start`, in every schema version. A reaction with such a mood could no longer be saved.
- Counts that drive a loop are bounded in every schema version, so one large number is a diagnostic instead of a load that does not end: `max_level` at most 9999, a breeding pair's `min_plus` at most 999, `hits` at most 999, an enemy's `actions` and `summon_max` at most 99, and a dungeon's `depth` at most 64.
- A picture, font or sound name that climbs out of `assets/` (`../game.yaml`) is reported as a missing asset instead of passing because the file it reaches exists.
- The remainder `%` with a negative divisor stays within the divisor's size and is never negative (`-7 % -3` is 2; it was -4). An index that is not a number (`xs[sqrt(0 - 1)]`) is an error, and campaign counts, stat formulas and other decimal numbers beyond an integer become the largest count on every platform; before, the result followed the processor, so a desktop and a browser could play differently.
- `gozen run --autoplay --report FILE` writes the report when the autopilot stops because no action leads into a dungeon; before, it stopped with exit status 0 and no report, so the problem was only in the log.
- `gozen sim routes` branches at a phone that keeps a result as it does at a choice: each page, home or contacts button a player can reach (not one hidden by `when`), a call's answer, decline or missed, and a feed liked all or nothing. Before, the phone was put down unanswered, so an ending reached only through a phone's button was reported unreachable. A home app that returns to its phone is opened once a path.
- A phone that keeps a result in a troop's battle event is answered with its first result by automatic battles in `sim`, sessions and the balance runner, as a choice there takes its first option; before, its `set` ran only on the screen.
- The balance runner (`sim dive`) runs `battle.after_win` after a battle won in an event, as play and the other headless runs do.
- A session's answer outside a choice's answers leaves the choice asked; before, the choice was passed over and a save made then could not be restored.
- A party without MP (a game without magic) is never counted as worn by MP, so `sim dive --worn-mp`, the balance runner and the design evaluation bot no longer turn back on every floor and never face a boss.
- `gozen help --format json` reports an empty default for `trial --config`, as for `sim design --config`, instead of `trial.yaml`, which read as a file in the working directory; the default stays `GAME/trial.yaml`.
- An authored screen's entry whose `destination` is the screen that opened it closes back to that screen in sessions and in save replay, as it already did in play: the opener's action goes on and one copy of it shows. Before, a session stacked a second copy and the opener's remaining commands waited until it was closed.
- A play no longer inherits what the one before left: a gallery recollection whose event ends in `clear` or `game_over` returns to the gallery instead of leaving the recollection mode on (the next play won its battles unfought, skipped shops and saves and recorded no unlock), and a recollection skips `open` as it skips `save`. Going back to the title drops the play's phone banners, notices, backlog and auto mode, and a new or loaded game ends a colored fade, a long shake and battle AUTO.
- An event item used in the item screen an event opened (`open: item`) lets that event go on; before, the event waited forever.
- A weak or resisted hit sets `var.known_<enemy>_<element>` in every battle (`sim`, sessions, automatic battles), not only on the battle screen, and a `battle` in a troop's event counts as won on the screen as it does without one instead of being dropped.
- A `carry.json` whose `vars` or `flags` is `null` no longer crashes the next `carry`, and a replayed `run` action with a negative index is refused. Closing the game frees the painted scenes, the frames kept for fades, the dream look's buffers and a stream lobby's puppets, which a replaced lobby also frees.
- A save Store supplied by the host (the browser player, an embedding) is called one call at a time, since the phone store installs package archives into it from a goroutine while the game writes saves. A replaced package archive that fails to close after the new selection was saved is logged instead of shown as a failed installation.
- `gozen trial` without `--overlay` keeps the `asset-policy.yaml` of its game in the trial, so `gozen export` refuses the unapproved trial as it refuses the game; before, the trial had no policy and exported with unapproved assets. A trial built with `--overlay` and `--inspect` is approved and holds no policy.
- `gozen trial` keeps what `gozen export` takes from a game besides the pruned data and the selected assets: `lang/`, `streams/`, the root license notices, `ASSETS.md`, `LICENSES/` and the license and notice files under `assets/`. Before, a trial lost its translations and notices, and the trial of a stream game failed its own check. A trial selects only from the files an export would take, so `keep` no longer matches hidden or authoring files.
- `gozen trial` refuses a game that holds a symlink, as `gozen export` does; before, it copied the target of a linked asset into the trial.
- `gozen trial` writes YAML that reads back as the source means: a merge key (`<<`) with an overridden key no longer repeats the key (the trial failed its check), and texts such as `? Who goes there`, `.inf`, or one with a tab or a carriage return keep their value. Texts are now always written in double quotes.
- `gozen trial --list` writes the list after the tree, and a failed trial leaves no list, no tree and no staging directory; before, the list of a failed run made the next run fail with `GZN1501`.
- A puppet's face name must be one file name part: a name with `/`, `\`, `:`, `<`, `>`, `"`, `|`, `?`, `*` or a control character, and `.` or `..`, is now an error of the puppet YAML. Before, `gozen puppet FILE --out DIR` named the packed pictures after the faces and a name such as `x/../../y` wrote a picture outside `DIR`. The command also refuses a packed picture whose name is not portable.
- `gozen theme add` writes only inside the game directory: a folder or file on the way that is a link out of the game is an error, and `--force` replaces a link by the theme's file instead of overwriting what the link names.
- A music file whose header claims an absurd length is refused with a log line instead of crashing the game while it allocates; one file may claim at most about 25 minutes (256 MiB decoded) and hold 64 MiB encoded. An Ogg file whose last page understates its length no longer crashes the decoder's caller: the failure is logged as an unreadable sound.
- A sound effect or a voice lasts at most 60 seconds and its file holds at most 64 MiB; a longer one is skipped with a log line. Before, a small file could decode to any amount of memory, and sixteen voices are kept.
- A track's `loop_start` that is negative, not a number or past the end of the track loops from the start or the last frame instead of crashing the audio thread after the first loop, and `bars` or `beats` below zero take the defaults instead of crashing it. A long module (`bars` times `beats` above 811) no longer wraps its length in a browser build.
- A sound effect played with a pitch variation no longer reads one frame past the clip when the resampling position rounds up to its end.
- `gozen notes --out` checks a note's screenshot against the picture limits before decoding it, and a thumbnail is at most four times as tall as wide (a narrower screenshot shows its top). Before, a 1 by 100000 pixel PNG asked for a thumbnail of about 180 GiB.
- `gozen faces` and the `gozen mosaic` commands refuse a picture past the picture limits (8192 pixels a side, 33,554,432 pixels) before decoding it; before, a 420 KB PNG of 12000 by 12000 pixels took more than 1 GB.
- A face box in `assets/faces.json` or a `face_at` far larger than the picture no longer costs seconds and a gigabyte when the balloon's face is cut: only the part inside the picture is read, and the rest of the face stays clear as before.
- An automatic battle no longer hangs on a troop event's phone whose button opens an app (a `home` or `contacts` row with `event`): runs without a player leave such buttons and rows hidden by `when` alone and take the first result the screen offers, or put the phone down. A battle event that still does not end is stopped after 10000 requests and reported by sessions and the headless driver.
- A session's save made after a phone that keeps a result, before the next line, restores; before, it recorded the phone after the last line and `Restore` refused the save. A save made after an authored screen's entry left the location with `set` also restores, with the screen closed as in play.
- `breed` with a parent that is not a monster logs the refusal instead of crashing.
- `gozen check` refuses a state's `stats_by` multiplier that reads the stat it scales (`mhp` from `a.mhp` or `a.hp_rate`, `mmp` from `a.mp_rate`), which crashed the battle; states that read each other's stats now settle.
- `gozen sim routes` records a battle it decides as play and the driver do: `last_battle` holds the outcome, `recover: false` keeps a fallen fighter at 0 HP, the entrance arrived at is put on the map and strong foes whose `appear` holds come.
- Campaign: no troops take no region. A general with 0 troops leads no march, a unit of 0 troops in a clash shown as units is routed before the first round, and a faction whose share to send is 0 troops does not march. The troops left of a faction's march that does not take the region go back to the region they left instead of vanishing, and the troops after a region is taken in a clash shown as units add up to those left of it. A `clash` or `draft` formula that overflows or is not a number no longer makes the save fail, `clash.lost` after a lost `fight: battle` reads the general's level and stats, and `clash.units` refuses the generals beyond it instead of leaving them out. `gozen check` rejects `clash.rounds` above 100 and `generals` above 1 on an order with `fight: battle` (the others were left out of the battle without a word).
- A battle heal on a unit whose HP or MP is above a maximum lowered by a state heals 0 instead of taking the difference away.
- Planning: work given to a split activity no longer reaches its cancelled children or those waiting on an `after` that is not done, and the dispatch marks of past days are no longer kept in the save.
- A map point with a `once` `do` is offered while the party stands on it after a `move` with `at` (or at the start) put it there; before, the party had to leave and come back.
- A recruited or bred monster belongs to its own game. Its actor was written into the definitions every game of the run shares, so a second new game numbered its first monster `monster_2`, and a save loaded after another game took the name and class of that game's monster of the same id. Each state now reads the definitions through its own view.
- `set` refuses a variable value that is not a finite number (the square root of a negative, an overflowing `pow`). Before, the value was kept and every later save failed with `json: unsupported value`.
- A loaded save keeps HP within the member's maximum and HP and MP at 0 or more (a maximum lowered by an update, or equipment that no longer exists), and reports the correction.
- Taking an item worn in several slots (`take`, a fusion's materials) empties the slots in the order of `game.yaml`, so the same play takes the same ones; the order came from a map before.
- A copy of the definitions (a session, a state's view) shows the game's title and subtitle in the language it is shown in; before, changing the language translated only the first copy's.
- A save or a note made in the middle of a person's talk or a place's action resumes after the language is changed: the command list is named from the name as written, not as shown. Before, the name followed the language, so the save found no commands in another language. A save made earlier while a translation was shown still resumes in that language.
- Two people or actions of one place that share a name (the same person before and after a flag) have their own command lists by name: the second is `<place>.<name>#2`. Before, a save made in the second talk resumed the first one's commands. A save made before this change in such a second talk still resumes the first, as it did.
- `gozen book` and the `--dev` panel index the flags and variables set and read in dungeon tiles, roamers, `complete` and `walked`, stage spots and things, map points and roads, and campaign orders, which the state index left out.
- The lines of troop events, dungeon tiles, roamers, stage spots and things, and map points and roads are texts of the game for translation: `gozen check` reports them when untranslated and no longer warns that their translations are not a text of the game. The untranslated warnings of screen entries and campaign orders name the same paths as the other checks (`game.yaml.screens.<id>.entries[n].do`, `game.yaml campaign.orders.<id>.do`).
- The warning of a flag read but never set names the same place on every run when rules of both `music.rules` contexts read it.
- Checking `breeding` leaves `parents` in the order written, so `gozen book` and the lineage show them as authored; the same pair written in the other order is still a duplicate.
- A `speech` word rule finds a token that overlaps its own earlier match (`!!` in `a!!!`).

## v0.23.2 - 2026-11-09

### Added

- Add named dependency levels (base, model, rules, drive, screen, app) ordered once in `internal/dev/hygiene/levels.go`; dango rejects a component without a level or one that depends on a higher level (ADR 0064). The packages of `internal/layer1` to `internal/layer5` now live in `internal/base`, `internal/model`, `internal/rules`, `internal/drive` and `internal/screen`. The named packages moved into their levels too (`internal/base/expr`, `internal/model/rpg`, `internal/rules/event`, `internal/drive/headless`, `internal/screen/play` and the others), so a path tells its level.
- Add dango checks that keep removed features from returning through leftover references, reject new vaguely named test files, and require every E2E fixture, script and bench file to be referenced.

### Fixed

- An unknown phone `app` lists every app, including `game` and `store`, and suggests a near name such as `contacts` for `contact`.
- A misspelled command equally close to two commands (such as `sat` for `say` and `set`) gets no suggestion instead of the alphabetically first one, as definition fields already did.
- The phone command reference and schema description no longer claim that phone never changes state or offers only three apps.
- `gozen sim routes` no longer reports a choice option as never offered when its prompt or label fills in a value such as `{var.battery}`, and it skips options whose label comes from `label_expr` instead of reporting them with an empty label.
- A replay whose recorded `press` or `held` list holds a value that is not a string is refused with an error instead of being replayed with those buttons left out.

### Changed

- Screens that wrap or shorten the same text on every frame reuse the previous result, removing most per-frame text measurement.
- A shaking screen keeps its off-screen frame between frames instead of allocating a full-screen image each frame.

## v0.23.1 - 2026-11-09

### Fixed

- Browser phone installs use IndexedDB for archive bytes, allowing valid packages larger than localStorage can hold. Failed writes preserve the selected release and saves; older cached packages remain readable.
- Updating a host game to a newer pinned phone catalog no longer blocks its store when an older signed catalog is saved. Existing app selections are preserved; conflicting releases and network rollback are still rejected.
- Starting play at an event with `--event` but no `--line` keeps an opening phone exchange playable instead of skipping past it to the first dialogue.

## v0.23.0 - 2026-11-08

### Added

- Run standalone Gozen games inside the phone, in portrait or landscape, with a host-owned Back control. Child games keep separate input, fonts, audio, progress and saves; closing one resumes its host. The office sample includes two original games and custom app icons.
- Offer bundled games or explicit downloads through the phone store. Hosts pin an approved catalog and choose app IDs, flags and version ranges. Signed catalog refresh, verified immutable ZIPs and atomic installation preserve existing games when downloads fail or are cancelled. Browser downloads use immutable CORS mirrors and origin-local storage.
- Register game releases with required custom icons, licenses and compatibility information. Registry updates are proposed through review PRs and signed catalogs publish independently of engine releases. Authoring instructions and real phone captures accompany the registration form.
- Add dango checks for child resource ownership, installation failures, signed offline catalogs, save isolation and browser export limits, with desktop and browser E2E scenarios.

### Fixed

- Save/load, settings and confirmation dialogs fit portrait and short landscape game canvases.
- Trace reproduction rejects a last-frame target that would overflow the exclusive replay boundary, including screenshot targets.
- The dead-code gate propagates checker and filter errors and ignores blank or comment-only allowlist lines.

### Changed

- Changelog-only pull requests skip executable documentation builds; uncertain changes keep the checks enabled. Superseded website runs are cancelled only for pull requests.

## v0.22.0 - 2026-11-08

### Added

- Script `mark NAME` records named performance sections in traces, including frame and tick ranges, allocation, heap and timing measurements.

- Phone home grids and contact directories can open authored events and return to their parent. Flag conditions unlock messages, posts, rows and fixed replies; optional scrollable chat history reconstructs from saved flags without free-text input or a dynamic transcript.

- Extend the `--dev` F8 Frames panel with a read-only state and screen-structure overlay, focused/disabled control rectangles, standing picture filenames, phone status, event-read variables and moving Update/Draw averages.

- `gozen trace --metrics` streams play records into factual text-per-decision, longest read-only stretch, repeated-line, signal-spacing and stall observations, with text/JSON output, `--top` and `--stall-seconds`. Traces add accepted menu decisions, scripted input outcomes, autoplay wait transitions, dialogue event names and phone-call screen state.

- `gozen capture --against DIR` reports image and available screen-structure differences by job ID, with changed-first HTML, previous images and pixel highlights. Differences never change the capture exit status.

- Traces record changed screen structure through the existing layout collector: controls and disabled reasons, text, standing pictures, backgrounds and the open phone app. `trace --only screen` shows the structure, and reproduction JSON includes the latest recorded screen.

- Phone lock screens, pages and result banners share `timeout`, `timeout_result` and `var`, preserving call `ring`/`missed`. Result banners wait for keyboard or pointer open/dismiss outcomes. Game-wide `ui.phone_background`, `phone_text`, `phone_muted` and `phone_accent` customize page bodies and owner chat bubbles; default visuals stay unchanged.

- `gozen trace --repro TICK|TIME|PNG` prints a command to retake a recorded screen; `--format json` reports the reproduction bundle and `--out DIR` writes a cut trace, initial saves and a portable reproduction script. Traces preserve initial save bytes, slot times and memo starts, and `run --replay --until` reproduces recorded draw cadence without real-time pacing (older traces assume a draw every tick).

### Fixed

- Repeated captures draw identical text pixels instead of shifting glyphs between atlas allocations.
- Auto waits for explicit phone outcomes, and Cancel dismisses pages without a timeout.
- Muted playback preserves sound-length waits, and live reload refreshes sound-effect durations.

- Screen observations exclude phone controls hidden behind app headers and reflect unavailable novel toolbar actions.

- Chat picture taps now mark the picture viewed, so closing it and pressing OK advances instead of reopening it. Screen observations mark picture controls unavailable while typing dots are shown.
- Captures without `--against` skip screen-structure collection, retaining asset tracking without the extra layout and JSON work.

- Replay input cannot be overwritten by its trace output, including file aliases. Recording keeps a fixed canvas through window resizes, and phone frame rates and screenshot dimensions are bounded before indexing or allocation.
- Save backups preserve unreadable existing files. Repeated screenshots to one path finish in order and replace the file atomically. Restoring phone answers rejects missing or invalid values, and line-zero checkpoints resume without consuming dialogue.
- `sim batch` emits versioned item records and a final success/failure summary, exits 1 when any case fails, and shares typed script execution. Missing game inputs are fatal diagnostics on stderr in every check format. Headless runs report unsupported state-bearing requests and invalid answers, keep errors local to each operation, and avoid preparing phone puppet images.

## v0.21.2 - 2026-11-07

Scripted play that only moves on when a screen acts on the input: a press or click that does nothing is retried and then reported, instead of silently drifting from the route.

### Fixed

- Scripted play (`run --script` and `sim script`) counts an input as consumed only when the receiving screen acts on it; otherwise the input is offered again on the next tick until it is handled or its wait expires, which is reported as an error. This covers inputs during run-only date cards, phone typing, talk, events, author screens and their modals, novel controls (log, rollback, skip, scene skip), choices without a cancel action, battles, maps, dungeons and stages, so a press or click that does nothing no longer advances the script. Picks confirm their target control and respect guide restrictions, holds and drags run their full duration once accepted, and `look` and `snapshot` wait for a tick that reads input. Human input is unchanged.

## v0.21.1 - 2026-11-07

Scripted runs (`run --script`) that follow the same route as `sim script`: inputs wait for date cards, fades, phones and ending lockouts instead of being lost.

### Fixed

- Scripted play keeps inputs and state observations (`look` and `snapshot`) pending while date cards, fades, and ending or game-over input lockouts block the screen, and waits for busy screens before picking a control. Phone inputs and observations wait for the phone to be ready, independently of its busy parent screen; `lines` and `read` also wait for text to finish revealing. Script wait timeouts and invalid picks now fail visibly instead of silently advancing.

## v0.21.0 - 2026-11-07

Layout lines in traces, scene skip that passes unread lines under "Text to skip: all", call views that keep the hair inside, a backdrop behind a picture self view, and notices that stay readable on glass.

### Added

- A trace (`run --trace`) has `layout` lines: once a screen has stayed the same for ten ticks, where its standing pictures and texts were drawn. A figure gives its picture, the rectangle of its canvas, the rectangle of its opaque part, the screen or the frame that clips it, and `source_cut`, the edges the opaque part already touches in the picture file. A text gives its rectangle, size and color, the color behind it read from the finished screen and the WCAG contrast ratio. gozen records them and does not judge them, so a game's own checks can find a head cut by its frame or a text hard to read without gozen deciding what is intended. Nothing of it is computed without `--trace`. `gozen trace` prints a line of each with the pictures and the text of the lowest contrast.
- `view.call.self_backdrop` puts a picture behind a self view that is an actor who is not a guest or a picture, small and on the stage, as an entity's backdrop is behind an entity. Omitted, the view keeps the plain tile as before; `check` refuses it without `self`, for a missing file and when `self` is an entity or a guest (ADR 0059).

### Changed

- With the setting "Text to skip" set to all, scene skip (Page Down) is offered in any event with lines and passes lines not read, as skip mode and Ctrl already did; it still stops at a choice, a phone that keeps a result and a battle. A `skip` line of the trace that starts skipping carries `"unread": true` then, and `trace --check` no longer reports the lines it passes as GZN1404.

### Fixed

- A call's view no longer cuts the hair of a person on camera at its top: when the opaque part above the face found in the picture (mostly hair) would rise above the view, the face moves down by up to a tenth of the view's height and then shrinks until the hair fits. Pictures whose hair already fitted inside the view, and pictures drawn cut at their own top edge, are framed as before (ADR 0059).
- Under `ui.material`, a screen guide's line, an inbox notification and the bubble it opens stand on a card at least 0.94 opaque, whatever the card role's opacity: on glass the text of the screen under them showed through and their own text fell below a contrast of 4.5:1 (ADR 0059).

## v0.20.0 - 2026-11-07

A lock screen call that rings out to a `missed` result, a choice that waits behind an Unmute button so keeping quiet is an answer, and Skip that stops at phones that keep a result.

### Added

- A phone call on the lock screen takes `ring`: the seconds it rings unanswered before it stops and puts the phone down with the result `missed` (the phone's `var` receives `missed`), running the call's `missed` assignments, written as the `set` command. Without `ring` a call rings until it is answered or declined, as before. The missed results come after `answer` and `decline`, so saves made before keep their answers. `gozen check` rejects a negative or infinite `ring`, `ring` on a notice that is not a call and `missed` without `ring`. The office example's wrap-up screen has a client call that rings out.
- A `choice` takes `muted: {seconds, do}`: its answers wait behind an Unmute button, as the floor of a video call. OK or a click on the button, or a click on the call's mic control (red and struck through while muted), brings the answers; left muted for `seconds`, the muted `do` runs instead, so keeping quiet is an answer the story can follow. A save, Back, a session (its request's `Seconds`) and a screen transcript replay it as an answer one past the options; a named choice keeps `muted` in `chose.<id>`. `gozen routes` and headless exploration take keeping quiet as one more branch, and `gozen book` lists the muted commands. The office example's wrap-up screen has a plan call with a muted choice.

### Changed

- Skip mode, scene skip and Ctrl held stop at a phone that keeps a result (a page's button, a call, a feed post with `set`), in a battle's events too, as they stop at a choice, instead of putting it down at once with no result; the skip key does nothing while such a phone is up. A phone that only shows still passes.

## v0.19.0 - 2026-11-06

A phone feed whose likes the story keeps (a post's `set`), and fixes to phones that keep results: saves after a phone put down unread, headless runs and sessions that run past a phone, carousel taps mid-slide and button labels that fill to nothing.

### Added

- A phone feed's post takes `set`, written as the `set` command, which runs when the phone is put down with the post liked, so the story can react to a like given by mistake. The like as the phone goes down counts: a second tap takes it back and keeps nothing, and Skip keeps only the likes given before it. A feed answers its event with one number, a bit for each post with a `set`, so a save made after the feed and Back over it come back with the same sets. `gozen check` rejects a `set` on a feed with `browse: true` (which likes nothing) and more than 31 posts with `set` in one feed, warns of a post's, a button's and a call's `set` as of a `set` command's, and the error for a `var` on a feed points at the posts' `set`. Likes are given with the pointer only. A trace marks a phone's result as one (`phone result N`) instead of a choice. The office example likes a complaint on its timeline.

### Fixed

- A phone with results that a headless run, a simulation or a session runs past without answering is put down unread: the event no longer keeps waiting for it ("the events do not end"), and a later choice's answer no longer goes to the phone.
- A page button whose label fills to an empty text stays a button, so the buttons after it keep their own results and sets.
- On a feed paged sideways, a tap mid-slide likes the post under the pointer, not the nearest page.
- A save made after a page or a lock screen put down without a button or a call (Cancel) is no longer refused as an invalid cursor: a save keeps -1 for a phone that kept nothing. A session, which shows no phone, keeps the same -1, so a session save after a phone with results loads with the choices after it answered as they were.
- A screen's event that shows a phone with results is no longer saved mid-screen, where its load would have lost the results; the save asks to finish the screen first.

## v0.18.0 - 2026-11-06

A phone feed that pages sideways (`scroll: across`) or is only browsed without likes (`browse: true`), and long captions that no longer run past the phone's right edge.

### Added

- A phone feed takes `scroll: across`: a post a screen, swiped sideways as a photo carousel pages (a drag that settles on the nearest post or, flicked, the next; left and right, the wheel and OK step a post; dots show the place). `browse: true` turns a feed's likes off, so a click on a post likes nothing. Both default to today's feed (a column scrolled up and down, with likes) and are checked: `scroll` is `down` or `across`, and neither is set on another app.

### Fixed

- Feed captions longer than three lines, and text posts longer than eight, are drawn at the smaller size they were wrapped at instead of running past the phone's right edge. Lock-screen notices, incoming calls, workspace peeks, carousel details and birth summaries had the same mismatch; a hygiene test now rejects dropping the size `FitLines` returns.

## v0.17.0 - 2026-11-06

A phone over any scene (chat, feed, video, page, lock screen and banner apps, held upright or on its side), YAML schema 11 with shorter authoring forms, about fifty bug fixes from a quality pass, and checks that keep the engine, the YAML and the docs from drifting: `gozen check --strict` and `--baseline`, per-definition unused warnings, error codes with causes and fixes, whole-program dead code and complexity checks, and documentation pictures verified by their inputs.

### Breaking: YAML schema 11

- Authored tactic rows default to `enabled: true` in schema 11. Schemas 0–10
  retain their old default, so a row that omitted `enabled` needs
  `enabled: false` when its game moves to schema 11.
- Events without metadata may be command lists, and `give: key` / `take: key`
  transfer one item. Full mappings remain valid. All examples and new-game
  templates use schema 11; they require the updated engine and runtime bundle.
- Older schema versions still load as before. Before v1.0.0 there is no
  migration command: formats may change between versions.
- `gozen check` suggests a unique close field/reference name for common typos.
  See [the authoring guide](docs/authoring-yaml.md) and
  [the usability review](docs/reviews/2026-11-06-yaml-usability.md).

### Added

- The event command `phone` shows a phone over the scene, held upright or turned on its side: a chat whose messages arrive one by one (text, pictures and videos), a photo feed scrolled up and down, and a video player. A video is a picture with a puppet in front that moves as on the stage and jiggles at the seconds given, or footage: `frames` (pictures or a pattern such as `clips/battle/*.jpg`) played at `fps` over the picture, looping in a feed (ADR 0057). `app: page` is any app or web page (a browser bar or an app bar over rows of text, pictures, a grid, list items and buttons, with locked pictures), `app: lock` a lock screen whose notices arrive one by one and whose calls are answered or declined, `app: banner` a push banner over any scene that opens an event when clicked; `var` and `set` keep the button or the answer for the story, and a feed post may be only text. A page's buttons take the keys and the pad, a `qr` row draws a QR code; chat messages take `time`, `read` and `day`, posts `time`, and a missing icon shows the name's letter; chat pictures keep their shape and open full screen; footage may `fade` and `pan`; on its side the phone fills the screen's width with a 16:9 screen, and the place's header and party hide behind the phone. A save made after a phone's button or a banner's click loads with the same state.

### Fixed

- YAML loading terminates with a diagnostic for cyclic merge aliases.
- Migration no longer panics after comments in YAML with mixed line endings.
- Migration preserves tab-separated event indentation instead of producing invalid YAML.
- Migration refuses ambiguous merge-key tokens before preparing edits.
- Dialogue interpolation accepts closing braces inside quoted expression strings.
- Expression caches no longer retain unlimited expressions or entire dialogue source buffers.
- Batch simulation rejects trailing JSON and unsafe inline standard-stream arguments.
- Simulation input workers stop when their game closes.
- YAML loading rejects extra documents and non-finite initial, presentation, campaign and stream values.
- Expression truthiness handles integer zero, and remainder arithmetic handles values beyond int64.
- Game IDs rejected by portable save directories now fail during loading.
- Cached legacy saves own their payload instead of retaining caller-owned bytes.
- Battle effects apply states deterministically and saturate oversized numeric results.
- Dungeon roamers outside a reloaded map no longer index outside its grid.
- Integer calendar offsets and very wide calendar ranges preserve their intended dates.
- Split planning work preserves tiny unfinished efforts, observed progress and finite totals.
- Campaign defaults safely quote references, preserve large troop counts and avoid overflow when sharing survivors.
- Campaign reports count unowned regions using their actual faction key.
- Route inspection includes endings and choices nested in authored screens and choice branches.
- Face inspection previews remain bounded and nonempty for extreme image proportions.
- Web asset conversion preserves directories that collide with converted file names.
- Very low chat rates no longer overflow; Unicode masking handles complete normalization segments.
- Workspace focus and pending sortie swaps recover when their available entries change.
- Releasing a workspace tap outside its original target cancels the action.
- Opening the backlog includes an oversized final entry.
- Landmark tinting preserves premultiplied transparency; text caches distinguish font variants.
- Phone views and queued banners are released on load and close, and phones pass through cursor replay and skip.
- Saving during a phone refuses to discard the waiting event continuation.
- Phone validation rejects non-finite `seconds`, `zoom`, `bounce`, `fps` and `fade`, footage too long to count in ticks, and broken puppet assets, with translated diagnostics.
- Long phone messages can be read from their beginning; feed drags follow the pointer through the tick it lets go.
- Phone Auto and Skip shortcuts work, subframe clips play once, and zero-second bounces run.
- Phone drawing reuses visible layouts and releases offscreen media and puppet drawing resources.
- Large phone clock values wrap within a day before integer conversion.
- Upright phones fit narrow viewports as landscape phones already did.

## v0.16.0 - 2026-11-05

Management games on the workspace screens: day flows, workspace cards, drag and drop, tickets, carousels, messages, full-screen video calls with screen sharing, first-visit guides and glass calendars, shown by the new office sample. The sample and theme pictures no longer claim copyright (CC0 1.0).

### Development schema 10 migration

- Automatically completed flow steps now persist even when `done` later becomes
  false. A changed `restart` value still starts a fresh flow. Existing completed
  steps cannot be reconstructed from old saves that never recorded them.
- Literal `bust.picture` paths must exist under `assets/`. Correct missing paths
  before running `gozen check`.
- Buttons, tickets and carousels reject decorations their layouts do not draw.
  Move dots, signs and meters to an ordinary bounded entry or a `style: plate`.
  Buttons also reject pictures, busts and icons; tickets accept an icon but use
  their own progress fields. Visual change: carousel picture/bust `contain`
  now preserves the whole image.
- Development-only workspace drag wiring is replaced by a source
  `drag: bowl` and a target `drop: item`, with commands reading `arg.item`.
  Put the acceptance rule in `accepts`, for example `arg.item != "cup"`.
- Replace inferred call-control labels such as `Leave` with
  `{label: Leave, icon: leave}` when exit decoration is intended. Remove the
  obsolete development-only `view.door`; use an explicit entry with `do` or
  `destination` for navigation. These removed development fields were not
  published schema 9 contracts.
- Closed-day reservations with `hide_closed` no longer reappear as fallback
  event counts. Dispatch behavior is unchanged.
- Picture warm-up reserves at most 256 MiB of decoded pixels per batch (eight
  bytes per pixel for 16-bit inputs), rather than retaining every decoded image
  until all workers finish. GPU caches and decoder scratch memory are separate.
- Guide veil images belong to the game and are released on asset reload and
  close. Public single-field entity reads avoid building complete maps.

- Planning reservations accept `after`, `exclusive`, and pure `when` conditions. The checker rejects unknown prerequisites, cycles, and impossible fixed ordering. See the planning author guide for dispatch semantics and the limits of static checking.
- Actors may opt into language-keyed `speech` declarations for first-person terms, forms of address, and endings. `gozen check` reports explicit alternatives and regular-expression matches as GZN0123 warnings; actors without declarations are unchanged.
- Checkpoint commands require schema 10. Save reconciliation records the previous planning definition and rejects corrupt progress before migrating changed definitions; carry data is restricted to the current allowlist and scalar types.
- Screen actions share availability checks across play, session, and replay. Bare call-control labels have no inferred icon; use an explicit `icon` mapping. Calls support smaller screens. Material caches are released on reload and close, and ticket colors follow the selected theme.
- Numeric-presence validation avoids traversing scalar-only definitions. Capture preparation processes bounded groups of simulation ticks without dropping ticks or changing sampling cadence. Idle planning surfaces avoid input work when no interaction or animation is pending.

- The time of day can be seen (schema 10): `planning.calendar.looks.<phase>` (and `closed` for a closed day) gives a phase a `label`, a clock `time` shown after the date in workspace headers, a light `color` drawn as a small mark before the date and washed over workspace surfaces by `wash` (0 to 0.8), and a turn card: when play moves into a phase with a look, the screen shows the date, the phase name, the clock and an interpolated `note` on the phase's dimmed light for about a second and a half, holding the game like a fade (a press skips it; `card: false` leaves it out; no card after a start or a load, none in headless runs, a `turn` trace line either way). Without looks nothing changes.
- A carousel member's `bust` fills its square box with the head-to-chest crop of a standing picture, placed by the face box, in place of `picture` (schema 10).
- Full-screen surfaces take a first-visit guide (schema 10, ADR 0055): `screens.<name>.guide` shows lines spoken by an actor in the notification corner, one by one; a line's `focus` lights the entries with those `mark`s (or the flow's `next` action), veils the rest and refuses every other place until a lit place acts or `until` holds. A finished guide is recorded with the gallery's unlocks and never shows again, in any later play. Scripted plays skip guides unless the script says `guides on`; the trace has `guide`, `guide_blocked` and `guide_done`. `view.header_face` and `view.header_tint` put a small square face crop with a colored ring after the date in a header, so a state reads from a face instead of a word.
- The novel window's buttons (back, log, auto, skip, save, load, hide, settings) can take the message window's edges (schema 10). `ui.quick_menu: below` puts them in a band under the window with its left and right edges, the window raised by the band; `inside` puts them in the window's lower edge, the window taller by the band; a band too narrow for its buttons takes them in more rows. `ui.novel_window: {x, width, bottom}` places the window in fractions of the screen, and the band follows it. The captions of a call follow `ui.quick_menu` too. `ui.choice_position: center` puts the choices in the middle of the screen above the window. `ui.material.opacities` deepens one role of panel (`message` for the message window and its band, `choice` for the choices) over the same finish. A call takes `still: true` (the people on camera keep still, blinks and mouths move) and `captions: window` (its lines in the message window under the call, the call fitted above it with its controls under the messages).
- Visual change, `ui.material` only: the boxed message window no longer runs under the row of buttons at the lower right; it stands 12 pixels higher. Games without `ui.material` (the strip across the screen, as in the novel example) look as before, so the documentation pictures are unchanged.

- The character book (ADR 0031) takes a shape and faces that open on their own (schema 10). `ui.profile_book.title` names the book in the title, the menus and its band; `ui.profile_book.layout: grid` lays it out as a grid of face cards grouped by `affiliation` (a shadow and ??? for one not unlocked), with the standing picture, the buttons of its faces and a read-only board of the profile on the right, on the `ui.material` glass. A profile with `met: true` opens the first time a line of its actor is shown, so a game needs no flag per character. A face may be written `{face, label, when, seen}`: the label names its button; a face with a `when` is not offered until it holds, one with `seen: true` until a line shows the actor with it; once offered it stays offered in the gallery's record like the profile. A number keeps the unit after it when a line wraps (a count and its counter word, with or without a space between). The menu over a planning screen (Esc) offers the book when `ui.profiles` is on. An actor without faces or a puppet (a voice in the lines) may have a page, drawn with an outline in place of a picture. `gozen run --dev --book-as-played` keeps the book as a player sees it, for screenshots.
- Workspace entries separate reading from pressing (schema 10): `style: plate` is a read-only frosted board without an edge or focus, `style: button` a pressable pill, and the checker refuses a plate that acts or a button that does not. `ticket` draws an entry as a work ticket card with its due date, holder, a bar of planned and reported progress, a late or waiting color and lines to the cards it waits for. Bounded actions with the same `carousel` name form a rotating selector of square picture boxes turned by left and right. `unavailable` and `reason` keep an action visible but refuse it with an explanation; `cost` labels what it spends. See docs/authoring-workboard.md.
- `call_view: {share: {who, picture}}` puts a shared screen on a video call's stage in place of the speaker's view (the picture whole above the message window, the sharer's name with the share mark), until an empty picture or a line outside a call; no state changes.
- `call_view: {camera: {who, on}}` turns a call participant's camera view on or off without changing state; narrated lines and the caller's own lines keep the last speaker on the call's stage, and the caller's view glows while they speak.
- The `message` command queues a chat message asking for a decision: a top-right notification on full-screen surfaces that opens into a bubble and runs its event's choice under it (inbox key I); a bounded entry's `sign` draws a small status picture beside its dot (schema 10).
- `ui.face_shape` and a screen's `view.face_shape` cut planning faces as rounded squares (`square`) instead of round badges (the default stays round; video calls stay round).
- A bounded entry's `bust` draws a head-to-chest crop of a standing picture placed by its face box, and `meter` the ticket card's progress bar (schema 10).
- A bounded entry's `dot` draws a small colored status mark in its top-right corner (an interpolated `#rrggbb`, schema 10), for a word such as a condition on a face card.
- Full-screen surfaces take drag and drop (schema 10): a bounded entry with `drag` is carried with the pointer, a tap or OK, and one with `drop` runs its `do` with the carried value as `arg.<drop>` when it is dropped on; `accepts` refuses a drop and `hint` labels the place while something is carried. Touch drags the same way. The old workspace drag, where pressing a face card ran it and releasing over another card ran that one too, is gone. `peek` opens a small panel of text beside an entry without leaving the screen. A script's `drag X Y TO_X TO_Y` presses, moves and lets go; `look` adds `held` and `peek`. See docs/authoring-workboard.md.
- `flows` in game.yaml go through full-screen surfaces in order (schema 10): a step band in the header, a next action at the bottom right, a step not reached opening the current step, `restart` starting again from the first step, `skip` opening any step and a step's `enter` event run once per restart value. The progress is saved.
- A flow step can be held (`hold: true` with `done`): it has no next action, only time finishes it, it and the steps before it do not open again under the same restart value, and a step screen that would no longer open as itself gives way to the one that opens after an action. A step's `when` leaves it out of the flow and the step band while it does not hold.
- Visual change, `view.light` only: a grouped timeline is drawn light on a frosted board with filled bars, an orange shortfall and a label on the today line, instead of dark cells that read as black on a light surface.
- `gozen sim batch --cases FILE` plays many `gozen sim script` cases in one process: each line `{"id": NAME, "args": [...]}` gives the arguments of `sim script`, each result line gives its exit status and output, and its trace is the same as `sim script` writes. A game is read and checked once, and again only when one of its files changes, so a test suite of short scripts no longer pays the start of the game for every case.
- `gozen export --target web --reuse DIR` takes from an earlier web export every served file whose source has not changed (its SHA-256 and how it was made, now the `source` of each `files.json` entry), so changing one picture of a large game converts that picture only. A web export converts at most four files at once, and the pictures being converted share a budget of half the free memory (at most 2 GiB) by their pixels: it converted as many as there were CPUs, and a 397 MB game of 4K pictures grew to 35 GB on 32 CPUs and was killed; oversized pictures remain in their original format when one conversion would exceed the budget; it now peaks at 2.8 GB, and an export given the previous one (one picture changed) takes 8 s and 0.4 GB.
- A game with many definitions in one file loads several times faster: the source positions of each definition were found by scanning every path of the file for every definition. A 3.7 MB file took 25 seconds to read and now takes 4.
- `ui.title.hide_disabled: true` leaves out the title's entries that cannot be chosen now (Continue with no save, Gallery with nothing to show) instead of graying them (schema 10). Omitted, the title is as before.
- A call can fill the screen with its lines in the message window over it (schema 10): `view.call.layout: full` maximizes the browser over the whole screen, the stage running to the lower edge under the window and the people on camera framed above it; `captions: overlay` (which goes with `layout: full`) lays the novel message window, with its top and width as elsewhere, over the call down to the screen's lower edge; `window_opacity` deepens that window. `others: side` lists the participants not on the stage as round faces and names in the side column in place of the chat transcript (a join or a leave shows as a face coming or going, an authored reaction under the name), with an optional `others_title`; the stage takes the strip's room, and a call of two folds the column for every line, the stage widening to its edge but for a slim column of the controls (the participant stands in the small view while the caller takes the stage). A choice with no line of its own right after a line of a call keeps the call behind it (it showed the screen under the call). `call: {event, ensemble}` shows the lines of the called event, and of the events it calls, over that call when they name none of their own, so one event of lines can be shared by several calls; a choice made in a call that went on to such an event showed its lines over the screen under the call.
- `view.call.self_stage: true` puts the self view on the call's stage, large, while the caller speaks, the participants all in the strip (omitted, the stage keeps the last speaker as before).
- A flow step's `done`, a pure condition, finishes the step by itself while it holds, as its next action would: a choice made on a screen the step opens (a person picked on a step, the request made on the person's screen) moves the flow on (schema 10).
- A bounded entry's `bust` takes `height` (the crop across the top of a tall card, the full width and that share of its height, the label and text under it) and `bare` (the standing picture straight on the screen with its transparent background, no card or backing under it; with `width: 1` the picture is the whole entry) (schema 10).
- Full-screen surfaces with many glass panels draw faster: a panel reduced the whole layer again before it sampled it, twenty times a frame on a board of twenty cards; it now reduces only the part under itself, and nothing when no panel was drawn there since the last reduction (the picture is the same). A screen's expressions read the planning values once a frame and once a refresh instead of making the entity and activity maps again for every read, and the pictures a screen shows are decoded side by side when it opens.
- Visual change, `ui.material` only: a face badge's backing is a cool neutral that matches the glass instead of the warm paper of the classic look.
- Visual change, `ui.material` only: a full-screen calendar or timeline (`view.fullscreen`, for example over a `view.background` picture) stands on one glass card, and a closed day of the calendar is a light veil instead of an opaque block.
- The office sample (`examples/office`, a module of its own) is a small app team's sprint on the workspace screens: a standup of busts, meters, dots, signs and a burnup, the team with peeks, handing out work by dragging, tickets and a carousel, a message, a full video call with a shared screen, a calendar, a timeline and the character grid. Its pictures claim no copyright (CC0 1.0). The workspace pictures of the README and the website are captured from it.
- The documentation pictures: every GIF keeps 256 colors (the format's limit), and the website plays an MP4 of each moving picture in full color (`mp4: {fps, width, height, crf}` in docs/images/manifest.yaml; an image of a `.mp4` file on the site is a silent looping video). The README keeps the GIFs, since GitHub does not play a repository's MP4 in a README.
- The pictures of every sample (Go Zen, After the Pass, Five Banners, the puppet example, the office sample) and of the dungeon themes no longer claim copyright: they are dedicated to the public domain under CC0 1.0 and can be reused without credit. The samples' music and sound effects stay CC BY 4.0. Releases before this one keep the terms they were published with.
- Go Zen's Succubus moves only her soft region: the body's breath, sway and tilt are turned off by name in her puppet (an omitted motion block keeps its default), and the soft region sways on its own with `idle`.

## v0.15.0 - 2026-10-28

- A stream line with `{fields}` plays the recording of its filled text, then the recording of its translated template, then the channel's `voice_fallback` for a line holding the player's own words (ADR 0052). It looked only for the template's recording, which games could not make, so every such line was read by speech synthesis. A game can now record each template once, said without the name.
- `streams.missing_voice: captions` shows a line without a recording as a caption instead of reading it with the browser's speech synthesis; left out, lines are read as before.
- `gozen book GAME --section voices --format json` lists the lines a game can record and the file each one goes to.
- The first line of a stream waits up to six seconds for its recording (later lines 1.5 seconds), and the lobby starts loading the opening lines of the streams on air. On a slow connection the first line was read by speech synthesis. A recording that misses its wait is logged once.
- A failed autosave or gallery unlock is retried every five seconds and shows "Progress could not be saved. Retrying." until a save succeeds. A failed gallery unlock was lost on restart, and a failed autosave logged the same error six times a second.
- The browser player resets held movement when it loses focus, as the desktop does, and keeps running while unfocused, since an embedded page can start without focus.

## v0.14.2 - 2026-10-28

- Open a game that offers two or more languages in the device's language the first time (ADR 0027): until a language is kept in the settings, a browser export takes the first of `navigator.languages` the game offers and the desktop the locale (`LC_ALL`, `LC_MESSAGES`, `LANG`, then macOS's or Windows's), `en-US` counting as `en`, else `language`.
- Title a browser export's page with the game's title, and describe it for shared links with `game.yaml` `web` (ADR 0051, schema version 9): `url`, `description` and `image` (a PNG or a JPEG under assets/, copied as it is beside the page as `og-image`) add the description and the Open Graph and X card tags; `gozen check` reports an address not https:// or not ending in /, a missing picture or one not PNG or JPEG, and warns of one under 1200x630 (GZN0121).
- Press the stream bar's language buttons while the box that asks the viewer's name is open (ADR 0048): the box is shown in the language at once and the name being typed stays; the bar over the box keeps only its languages.

## v0.14.1 - 2026-10-28

- Read aloud the stream line after a tip's message in a browser: Chrome can still say it is speaking after a line has ended, and the line spoken just after the queue was cleared was dropped unsaid; a line now waits a tenth of a second after a cancel before it is spoken.

## v0.14.0 - 2026-10-28

- Stream a slot of episodes (ADR 0052): a live channel plays its episodes one after another from the next unseen one until `slot.minutes` (60 by default) have passed, says one of the channel's `bridges` between two episodes, marks each episode seen as it is watched and ends with a thanks, and with `slot.rest` starts the next stream after that many minutes; while the lines are read aloud a browser holds a screen wake lock.
- Keep the stream comments no reaction book found anything in (ADR 0052) in `stream_unanswered.json` beside the saves (the save folder on the desktop, localStorage in a browser), the last 200 with their time, channel and language, for the author to grow the books from; nothing is sent anywhere.
- Let the hosts of a stream duo answer a question in turn (ADR 0048): a line of an answer's `r` is the asker's, or a host's written `{id: line}` (a face too); its voice is in the speaker's folder.
- Unlock a stream duo by watching (ADR 0048): a duo streams only once each host's own streams have been watched its `unlock` minutes (30 by default; the time is kept in the save as `watched`), and with `slot.rest` a duo takes its two hosts' places when the stream of one of them ends, so a streamer is never in two streams at once; a channel with `guest: true` has no stream of its own and streams only in a duo with its host; a duo's card in the lobby is marked Collab.
- Write a stream tip's message in the tips (ADR 0048): a field over the amounts with the comment field's text, typed in at once, the amount chosen with the keys and sent with Enter or tapped, closed with Escape keeping the text; a question beginning no longer moves the amount chosen.
- Say in the box that asks a stream viewer's name that the name cannot be changed later and, when the streams earn gold while the game is closed, that it piles up (ADR 0048).
- Keep the thin lines of a painted picture sharp in a web export (ADR 0051): its WebP is made at quality 95 with sharp RGB to YUV, not 85, a fifth of the PNG rather than a seventh.
- Warn of a recorded stream voice that is not Ogg Vorbis, such as Ogg Opus (GZN0120): gozen cannot play it; at run time the first one says why in the trace and the log.
- Fetch the recorded stream voices of a web export only as the watch view comes to them (ADR 0051, ADR 0052): the page opens without them and leaves them out of its progress, and the watch view fetches the voices of the next five lines; the desktop reads them as before.
- Make stream tips stand out (ADR 0048): a band of the tip's color over the stage with who sent it, the amount and the comment for 5 seconds, a sound of its own (`tip`, replaced by `assets/sfx/tip.ogg`), the tips of the top two tiers kept over the chat for 60 or 120 seconds, and the host reading a tip out with a `happy` or `laugh` face.
- Say the reaction book's lines in the language shown (ADR 0052): a reply is translated before its fields are filled and its recorded voice is keyed so, and `gozen check` counts the book's lines as texts of the game to translate (GZN0110, GZN0111).
- Make the stream chat's replies livelier (ADR 0052): a comment gives the reaction book `value.hour`, `value.visits` (now counted in the save), `value.days`, `value.step` and `value.family` (1 on an episode written with `family: true`, one a family is in, for the book to keep to lines fit for it), a list of lines does not say again what it said the last half of its length times (saved as `used`), and a comment the book found nothing in is read back two beats later, if at all.
- Play recorded stream lines (ADR 0052): the streams file's `voices` names a folder under assets/ with a folder for each channel and each line's voice as `KEY.ogg` (the first 16 hex digits of the SHA-1 of the line as shown, before its fields are filled); the watch view plays it and waits for it to end, on the desktop too, falls back to speech synthesis in a browser, shows the read-aloud button when either works, and `gozen check` warns of a missing folder or a voice of no line (GZN0119).
- Make browser exports smaller and quicker to start (ADR 0051): the player is served gzipped, the pictures as WebP and the other files gzipped (52 MB to 11.8 MB for the stream sample), the player fetches the pictures and sounds last and starts on the rest, a reaction book's conditions no longer make go-yaml reformat the whole file each, a puppet copies its base only when a whole picture needs it, and WebP is decoded with the colors browsers give.
- Read stream lines aloud on phones: a browser export speaks once, silently, inside the first touch, click or key (iOS reads aloud only after that), and each line waits up to a second for the voices to load, takes a voice of its language, clears a stuck queue and resumes paused speech before it is said, and stays referenced until it ends.
- Add live streams (ADR 0048, schema version 9): `game.yaml` `streams` names a file of channels, episodes, duos, timing, tips, affection, a bot crowd and the gold earned while away; a location with `stream: lobby` or the command `open: streams` shows the lobby of the live channels and the watch view of a show, with captions, a chat, comments and tips the streamer answers from its reaction book, questions the viewers answer, and reading aloud in a browser build.
- Check the stream file and its episodes in `gozen check`: unknown channels, actors, faces and speakers, answers out of range, options outside 2 to 4, affection steps and answer chances, and warn of an episode shorter than 10 minutes (GZN0118) and of a caption longer than two lines.
- Save the streams' progress (the viewer's name, the next episode, affection, days in a row and the time the game was last open) with the game; older saves load with none.
- Let a reaction book's lexicon match a word only as a whole word (`whole: true`) or as written (`exact: true`), hide a word's occurrences inside except words (`{words, except}`), say a list of lines in order from one `say` entry, and insert the comment with `{text}`.
- Share one loaded puppet rig between the bodies drawn from it, and the memo's text field with the stream screens.
- Add `game.yaml` `menus: none` (ADR 0049, schema version 9) for a game without the title screen and the game menu: it opens on the newest save, the autosave included, or a new game at `start`, no input opens a menu, and `gozen check` reports `open: save`, `open: load` and `open: title` with it.
- Show on a browser export's loading page how much of the player and then of the game's files has come, as a thin bar with the percent and the megabytes, on a white page until the game draws; the files' bytes are counted against the sizes in `files.json`.
- Turn a stream's captions off and on with a CC button beside the full screen's on the stage, or C, kept in the settings (ADR 0048).
- Add a full screen to a stream's watch view (a round button at the bottom right of the stage, as on a video site, or V): the room and the puppets fill the screen, the chat runs over the right of the stage on a darkened band with the answers, the comment field and the tip at its bottom right, and the choice is kept in the settings for every save.
- Give the stream lobby's whole width to the cards: the list of channels on the left is gone, the channels offline are a small row after the cards, and a place's entries are small buttons in the bar.
- Fit the stream screens to the window (ADR 0050): a phone held upright gets a portrait lobby of one card under another and a watch view with the stage over the chat, a phone on its side a landscape layout at readable sizes; every lobby card shows its show's line, the cards and the chat scroll with a finger and glide on, the comment field opens a phone's keyboard at the first tap, and the lobby draws its circles from cached pictures (60 instead of 17 frames a second on a slowed phone-sized browser).
- Put a button for each language a stream game offers in the bar of the stream screens, the one shown filled, switching the game's language at once and keeping it in the settings; draw the lobby's entries as buttons with a ›, the settings' with a gear, and open the settings from the lobby as a page under the stream bar with its way back.
- Fix the stream lobby as a place not running the commands of its entries (a `do` action such as `open: config` did nothing).
- Ask the viewer's name over the stream lobby on its first opening instead of in the first show, and add `logo` to the stream file: a picture under assets/ drawn before the title in the bar (checked by `gozen check`).
- Show a stream's caption whole the moment its beat begins, as the lobby's card and the chat do, instead of typing it out.

## v0.13.0 - 2026-10-27

Choose a campaign's orders from icons on the map, fit full-screen games with safe areas and camera limits, and fix the findings of a full engine review.

- Make three settings on by default: `ui.battle_foe_names` is `name` (write `none` for no plates), `ui.battle_message` is `fit` (write `fixed` for the three-line window) and `campaign.pin_end_turn` is true (write `false` to list the end of the turn where it falls); games that do not write them now show foes' names, a battle message window as tall as its lines and the end of the turn last.
- Make the campaign state a campaign map draws from once a frame instead of for every region, plate and window, and the region window's lines once for both its size and its text.
- Speed up the mosaic's search for the grid offset: the covered pixels are kept as a summed-area table instead of a list of coordinates, so each offset costs its cells, not every covered pixel (about 21x faster and 23x less memory on a region over most of a 1024x1024 picture); the offsets chosen are the same.
- Group a plain field's list under the entries' `group` headings and pin the campaign's end of the turn there too, as on maps and painted scenes; the field built its own list and ignored both.
- Scroll the sortie screen's list of generals, following the cursor, instead of drawing every general: from the seventh the rows ran into the bottom line and off the screen.
- Keep what the screen shows from drawing the play's random numbers: `rand()` or `chance()` in `campaign.heading`, the sortie title, the end-turn button or a meter now draws from a copy of the generator, so how often frames are drawn no longer changes what follows.
- Write a browser save and its time as one localStorage value, so a write that fails (a full quota) keeps the old save whole; the time was a second write that could fail after the save was replaced. Saves of earlier versions still read.
- Load a save whose monster's species was removed or whose sex the species no longer allows: the monster leaves, or takes an allowed sex, and the load report says so, as for other actors; the whole save failed to load.
- Refuse a save whose cursor has a negative answer, and never put one on a choice when reading a cursor on; a negative index could reach the choice's list.
- Count a won battle in the monster book and offer recruits for the foes it beat (its `last_kill` counts), not every member the troop began with: a foe that fled no longer counts, and one summoned or transformed into does.
- Hold an `order` command that names its general, `with` and target to the rules of the choices: a general twice, more generals than the order takes, a general who cannot lead it or a target it cannot be given now refuses the order with the reason; `general: x, with: [x]` counted the troops twice.
- Report two campaign fields saved under one generated name (a region `north_gate`'s value `income` and a region `north`'s value `gate_income`), which overwrote each other, and reserve `fought` as a region value name; the save format is unchanged.
- Treat the campaign sortie screen as a boundary of an event: the lines after it no longer roll back into it or save a cursor that stopped on the sortie when loaded, and a save there is refused with the reason.
- Refuse a save, with the reason, in the lines of an event after a battle, a shop, a screen or a move in it; the save kept the state without the rest of the event, which was lost on loading.
- Stop `campaign.actions` from recursing without end when it reads `campaign.turn` (or any campaign field): the fields are worked out when read, and an expression that reads `campaign.actions` itself is reported by the check.
- Add opt-in map `region_numbers: near` to show the garrison only on the plates of the region chosen and its neighbours on a campaign's map.
- Add opt-in `campaign.order_view: icons` to offer a region's orders as a row of icon buttons over the bottom of the map (order `icon`; an order without one shows its label in a square; a wider gap between groups), and `campaign.end_turn_button` to stand a button that ends the turn on the map, pressed with a click, E or the pad's left face button, glowing when no actions are left.
- Keep a map camera's picture over the whole screen, under the `safe_area` bands too, whenever its zoom lets it cover the screen; moving the camera to an edge showed black beyond the picture.
- Add the puppet reaction `jiggle`, which bounces only the `soft_sway` regions and lets them settle, and `motion.talk.bounce` to play it as each line begins, for regions that should move now and then instead of with a constant idle swing.
- Show in a campaign map's region window only the values the region declares or the play has set; a value written on one region showed as a zero on all the others.
- Keep a campaign map's region window off the generals' window and the camera buttons too; placed under the meters, its last lines could fall behind the generals.
- Add opt-in `campaign.sortie` with `background` and `title` to put a picture behind the sortie screen and show its title in a window like the other windows.
- Add map `camera.buttons: faint` (see-through until the pointer is over them) and `hidden` (keys, wheel and pad only) for the camera's on-screen buttons.
- Say "You have nothing." in the menu's empty item list and "No skills to use." in an empty skill list, instead of an empty window.
- Say why when the player chooses the menu's disabled Save at a place that is not safe; it only sounded the buzzer.
- Add opt-in `ui.hide_bar_on_choice` to hide the buttons under the novel window while a choice is shown; their keys still work.
- Keep the title's key hint clear of a long title menu and inside the screen; with seven entries the menu covered the hint, whose left end was cut off.
- Add opt-in `ui.battle_foe_names` (`name` or `hp`) to put a plate with each foe's name, and a bar of its HP, under the foes that are not bosses, and `ui.battle_message: fit` to size the battle's message window to its lines.
- Add meter `mark_labels` to name the marks on a bar with a short word under each line.
- Add opt-in map `talk: dim` or `talk: hide` to darken the map, or also hide its markers, flags and name plates, while a conversation that is not the map's own question runs.
- Add opt-in map `safe_area` to fit the picture inside the screen less the edges kept for the windows over it, the camera bringing any part of it there; narrow the generals' window of a campaign's map so it no longer covers the camera buttons when many generals have joined.
- Add `campaign.heading`, a text with expressions that replaces the turn's words in the band over a campaign's map (such as `"Year {var.year}, month {var.month}"`); the default band is unchanged.
- Add meter `style: number` to show a value such as `gold` as a plain number, not capped by `max`, and `ui.hide_gold` to hide the money windows of the field and the menu at the listed kinds of place (`field`, `dungeon`, `map`, `stage`).
- Add opt-in `group` to campaign orders and location actions, listing entries of one group together under a heading in the place's list, and `campaign.pin_end_turn` to keep the end of the turn in the last row below the rows that scroll.
- Keep a campaign map's region window off the region it describes and mark the chosen region with a ring in the cursor colour; on opening, the window could cover the chosen region while the capital's ring looked like the cursor.
- Hide the tactic explanation appended to battle action messages when `ui.battle_ai_history` is false; the history it pointed to was already hidden, so the bracketed rule text only cluttered the message.

## v0.12.0 - 2026-10-26

Move portraits on the novel stage, run scripts without a window, and reset actors to their starting state.

- Report a definition key written as a number, boolean or null (such as `0:`) as an unknown field; the definition holding it was silently loaded as empty and could crash loading.
- Refuse development `set` of `pos.x` and `pos.y` outside a dungeon; the position was kept in memory but dropped when the save was loaded.
- Stop reporting a condition such as `pow(a * 0, -1) > 0` as never holding in the trial build's range check, which treated a zero as -0 only, while `pow` gives +Inf for 0 and -Inf for -0.
- Refresh the bundled agent skill for v0.11.0: split novel, map, campaign, battle, puppet, monster, stacked-space and release guidance into references and keep the entry page short.
- Add the `reset_actor` event command, with optional `level`, to put an actor back to the starting state of the actors file (level, experience, learnt skills, skill tree and SP, HP, MP and states) while keeping equipment, name, row and party membership.
- Add opt-in `ui.stage_puppets` (schema version 8) to draw actors' moving portraits on the novel stage in the frame of their face pictures: every standing figure breathes, blinks and sways, only the speaker's mouth moves, and line and `stand` faces fade. Stage puppets compose near their drawn size, so 4096x6144 portraits stay cheap; existing games and the `box` window look as before.
- Add `gozen sim script` to play a `run --dev --script` script without a window, as fast as it goes, writing the same trace; `--script -` reads the script line by line from the standard input with a `ready` line before each read, and the new script command `snapshot` writes the whole state (ADR 0047).

## v0.11.0 - 2026-10-26

Use high-resolution portraits, hide closed map points, and name campaign region values.

- Check all actor face PNGs for picture limits and accept high-resolution portrait canvases up to 33,554,432 pixels, retaining the 8192-per-side and 64 MiB encoded limits (#107).
- Add opt-in map point `hide: closed` to omit closed points and their roads from display and selection, including headless choices (#108).
- Translate the monster book entries in the title and field menus and its heading, including Japanese defaults and author overrides through `text:` (#109).
- Add campaign `labels` to show authored display names for region values in the region window.

## v0.10.0 - 2026-10-26

Preview atlas destinations with guide advice, explore large maps with camera controls,
and branch events on recorded battle casualties.

- Add fixed atlas selection panels with translated, state-dependent advice and explicit confirmation, plus opt-in instant action menus that preserve the party's position.
- Add bounded atlas pan/zoom, overview and current-position controls, with fixed-size labels and offscreen keyboard navigation.
- Add opt-in preservation of defeated party HP and saved last-battle outcomes for casualty-aware event branches.
- Include map advice in translation exports and development state-reference lists.
- Parallelize isolated camera and casualty rendering tests to remove sequential waits in CI.

- Add opt-in head anchoring for static novel portraits, preserving authored positions and framing across padded canvases, expression changes and save/load.
- Keep atlas label rectangles and collision placement stable while selection changes, including unknown destinations and map edges.
- Preserve and isolate saved random state when load-slot inspection reuses the checked-save cache.
- Allow authors to hide battle AI history and its input controls without changing battle decisions or traces.
- Add opt-in party-only recruitment admission, authored capture commands and saved capture results for event branches.
- Render save-slot location names using each saved state, including load menus opened from the title.
- Match atlas pointer targets to visible marker pictures and name plates, preserving small targets and deterministic overlap selection.

## v0.9.0 - 2026-10-25

Build multi-level towns with continuous movement, building surfaces and roof geometry, and add interactive event actions to authored screens.

- Run ordinary event commands from authored screen entries, refreshing their content and preserving dialogue save cursors.
- Add building facade materials, closed gable/shed roofs and canopies with shared collision and sprite occlusion.
- Add opt-in continuous stacked-space walking with footprint collision, held-input speed stages, distance-based encounters and saved off-center poses.
- Render NPC and furniture billboards in stacked spaces with tile interactions, alpha transparency and terrain occlusion.
- Add optional local idle oscillators to puppet parts, independent of body breathing, health and hit motion.
- Reuse unchanged stacked-space occupancy data, with state-aware invalidation and reproducible CPU/rendering benchmarks.
- Add an optional instant-transition setting for ordinary dungeons, avoiding old-frame ghosting while retaining movement input cadence and stacked-space camera interpolation.
- Allow authors to configure map travel speed, painted-scene player walking speed, and independent stacked-space step and turn durations per location.
- Preserve completed screen-entry changes across live reload, and parallelize isolated native space tests.
- Update GitHub Actions tooling and group coordinated CodeQL updates.

## v0.8.0 - 2026-10-25

Write narrative games without combat scaffolding, run reusable YAML commands and information screens, and retain conversation memory across saves.

Breaking change: replace declaration-only `verbs: [name]` and `screens: [name]` with executable mappings. For example, use `verbs: {greet: greeting}` and invoke `greet: true`; define screens with a title and entries. Existing RPG combat definitions continue to work.

- Novel templates use classless speakers and empty-party saves without combat rules.
- YAML verb aliases call events; author screens show conditional text and pictures.
- Reaction books respond through dialogue and retain memory across saves.
- Trial builds report unresolved conditions and reject explicitly forbidden output.
- Playtesting examples in the README use a single column without fixed-width tables.
- Markdown reports use nao1215/markdown for headings, tables, lists, images and code blocks. Table cells preserve authored pipes and line breaks; empty book sections are omitted before rendering.

## v0.7.0 - 2026-10-25

Create, run, capture and export games with YAML, assets and the CLI. This release removes the public Go API and changes several command paths and arguments. Existing game YAML and save formats remain compatible. Desktop and web exports use the matching prebuilt runtime archive from this release.

### Added

- Capture PNG images and bounded animated GIFs with `gozen capture GAME --config FILE --out DIR`. Jobs share one graphics loop, use isolated state and saves, and report partial failures in text, JSON or JSONL.
- Export static browser games with `gozen export --target web`, a common WASM player and its matching JavaScript runtime.

- Package games with `gozen export` and matching prebuilt player runtimes. Players need no Go toolchain or authoring CLI.

- Create playable RPG, novel and campaign templates with `gozen new`, using only YAML and assets. Beginner documentation now starts with the no-code authoring workflow.
- Run a game directory with `gozen run <game-dir>` without writing a Go wrapper. The CLI and exported players share standard options, development tools, rendering and save behavior.
- Read versioned JSON or JSONL results from `gozen new`, `gozen export` and `gozen theme list`, with structured diagnostics on stderr and the existing GZN codes and exit statuses.

### Changed

- Retire the public Go application API. Session, schema, chat, reaction and rendering implementations remain in their owning internal layers; remove public wrappers, the session-screen bridge and public identifier inventories. YAML and save formats are unchanged.
- Flatten production tools to `prompt`, `mosaic ACTION`, `models list/fetch`, `faces` and `puppet`; use `mosaic mark --checked` to record review state. Prompt selectors use repeatable `--select LAYER=ITEM` instead of catalog-defined flags.
- Make `book` formats describe the same game report, with `--section lineage` for family trees. `check`, book, production tools and help support versioned machine-readable output. `help --format json` describes registered commands and options without loading game files or models.

- Replace `play shots` and its external game binary with direct `capture`. Image output now uses PNG or GIF without automatic JPEG copies; the destination is required and `--only ID` is repeatable.
- Call `trace`, `notes`, `release` and `trial` directly. `notes`, `release` and non-dry `trial` require `--out DIR`. Explicit `trial --config FILE` paths are relative to the working directory; the omitted default remains `GAME/trial.yaml`. Use `--version` or `version` instead of the removed top-level `-v`.
- Select battle troops with `sim battle GAME --troop ID`, dungeon locations with `sim dive/floors GAME --location ID`, and bundled themes with `theme add GAME --name NAME`. Selectors are no longer positional operands.
- Replace `gozen pack desktop GAME OUT` and `gozen pack web GAME OUT` with `gozen export GAME --out OUT`; use `--target web` for browser games.
- Replace `gozen play run GAME` with `gozen run GAME`. The old command path is removed; game YAML and save formats are unchanged.

### Fixed

- Wait for pending screenshot writes during shutdown and report encoding or filesystem failures before completing a capture job.
- Omit portraits for actors without a picture directory instead of requesting `/normal.png` during play.

## v0.6.0 - 2026-10-24

Continuous stairs through bounded stacked spaces, safer limits for oversized game data and pictures, and faster documentation CI. Existing single-floor dungeons keep their renderer and transitions; stacked spaces opt in with schema version 8.

### Fixed

- Prevent map route distance overflow and avoid building paths for destinations that are not offered as choices. Map refresh and battle mouse targeting also reuse existing layout information.
- Bound picture reads and decoded dimensions before allocation, sharing checks between ordinary pictures and puppets. Reject roads above 10,000 steps and troops above 32 enemies; pictures are limited to 8,192 pixels per side, 16,777,216 pixels and 64 MiB of encoded data.
- Correct documentation command lists and verification steps, and clarify the limits of trial pruning and automated balance advice.

### Changed

- Wait for balance measurements to finish in capture scripts and graphics E2E checks instead of sleeping for 5,200 frames; invalid panels and measurement errors fail the capture.
- Split documentation image verification across four capture-aware CI shards, build only the selected samples, and log phase durations while preserving complete image comparison coverage.

- Cancel superseded pull-request benchmarks and refresh job-specific CI caches per revision while restoring compatible dependency caches.

### Added

- Opt-in bounded stacked spaces (schema version 8): continuous bidirectional stairs, open-air levels, solid floor slabs, textured materials and a sky panorama. Existing dungeons retain their renderer and transitions. Includes the Terrace Quarter demo, save/restore and movement regression tests, and graphics E2E checks.

- CLI E2E scenarios for excessive road steps, enemy counts and image dimensions, including successful checks after repairing each input, plus regression tests and large-map benchmarks.

## v0.5.0 - 2026-10-22

A relationship chart in the character book, a calmer breeding lead-in and softer battle motion, one size for screen captures, and safer handling of sizes taken from YAML.

### Added

- The character book has a Tab relationship chart with face icons, lines coloured by kind (family, friend, like, love, rival or enemy, other), one-way arrows, a legend, the player as a node, affiliation grouping, lines routed around unrelated faces, camera follow and wheel zoom. Choosing a character focuses the chart on it and the people related to it, arranged in a circle around it. Profiles accept `affiliation` and relations accept `kind`; `gozen check` validates kinds and targets (ADR 0038). Go Zen has eight profiles.
- Puppets accept `motion.hit: soft_only`: a hit leaves the head and body still and only the `soft_sway` regions answer to damage. Go Zen's Succubus uses it.

### Changed

- The birth's lead-in, before the parents' lights meet, is about 1.5 times longer.
- Every screen capture in the README and on the site is 720x405, so captures shown side by side line up.
- Go Zen's Succubus sways more gently.

### Fixed

- Sizes read from YAML or computed from it (dungeon generation, paths, pages, campaigns, plans and events) are bounded before allocation, multiplications are guarded against overflow, and values written into messages are quoted with `strconv.Quote` (CodeQL alerts).

## v0.4.0 - 2026-10-22

Monster collection and livelier battles: schema version 6 adds a monster book, capture after battle, a ranch and breeding in the manner of Dragon Quest Monsters (sexes, family trees, a staged birth at Yorn's altar), and battles gain transforming and merging foes, pictures by HP and moving monsters. `gozen sim routes`, `gozen sim breed` and `gozen sim campaign --compare` measure the new parts, and the browser samples load their files on demand.

### Added

- Battle puppets now support a shared `soft_sway` YAML list with rectangle or ellipse regions for actors and enemies. Go Zen's Succubus blinks, moves its mouth while acting, and sways softly; Drip Slimes merge into the author-generated King Slime. Four battle feature captures are registered for the README, site, and cookbook.
- Monster instances now have saved male/female sexes, species sex restrictions and optional male ratios. Breeding requires opposite-sex parents; ranch and party screens show signs, while `gozen check` and `gozen sim breed` account for sex-impossible rules and reachability.
- The monster book now offers a navigable, foldable family tree, and `gozen book` exports the same buildable routes as text or JSON. Go Zen adds Yorn's Breeding Altar and a two-generation route to Succubus through Whisper Imp and Vampire.

- Monster collecting (ADR 0036, schema version 6): post-victory recruitment with staged Yes/No, saved monster instances and a reserve, a ranch screen for swaps, release and breeding, inherited skills and plus growth, `bestiary.<id>.caught`, `gozen sim breed` (text and JSON), GZN0116 and GZN1112, and recruitment and recipes in `gozen book`. Go Zen now has 40 non-boss monster species assigned to nine families, 20 capturable species, seven specific recipes and nine family rules, with deeper species gated to later generated floors.
- Monster book: `enemies.<id>.lore`, `ui.bestiary`, staged discovery in saved state (`bestiary.<id>.seen` and `.defeated`), F4 in `--dev`, GZN0115 for troop enemies without lore, and pages in `gozen book` (ADR 0035).
- Go Zen adds 35 author-owned enemy pictures and definitions to B3 encounters, including rare mimic encounters; the sample enables the monster book.
- `gozen sim routes` explores event choices without a screen and reports reached clear/game-over outcomes, never-offered choice options, flags reported by GZN0112, and bounded exploration status; `--fail-unreachable` opts into a failing exit status.
- Four more dungeon themes in the `gozen` binary: `temple` (white stone with teal tiles), `sewer` (wet stone, grates and pipes), `forest` (walls of roots) and `tomb` (sandstone with carved signs). `gozen theme list` shows nine.
- Four dungeon themes from the author's own game: `keep` (gray stone with pillars), `dream` (purple walls of eyes), `mine` (timbered shafts) and `vine` (bricks hung with ivy). `gozen theme list` shows thirteen.
- `gozen sim campaign --compare strategies|tactics` plays every strategy or declared tactic on the same seed range and reports win rate, mean ending turns, mean player regions held, and per-region ownership changes, mean turn of the first ownership change, end holders and player win rate by held turn. `--format json` writes the same comparison report as JSON.

### Changed

- Browser samples no longer include the games' embedded files in their WebAssembly builds. They read a small manifest and fetch assets only when opened, while desktop builds keep embedding the game directory. The pages load precompressed `.wasm.gz` files and decompress them before instantiation; browser saves remain in `localStorage`.

## v0.3.0 - 2026-10-21

Campaigns join RPGs and novels: schema version 5 adds a war of regions over turns (ADR 0030), with a sortie screen and clashes of armies, beside the dungeons and towns of the same game. Dungeons gain themes: `theme: cave` and a few more fill a dungeon's pictures, and `gozen theme add` copies them into a game.

### Added

- A clash can show each unit as an army of the leader's kind: `clash.armies.<kind>` lists poses of one soldier (facing right; the foe side is turned), which the engine lines up in staggered rows, smaller and higher toward the back, the poses scattered, with the soldiers lost falling from the back rows, a gauge of the troops and their number under it. The kind follows the leader (`generals.<id>.army`, `enemies.<id>.army`: men, women, monsters), and `clash.layout` places the leaders: `below` (the default) puts the armies above and a large bust card of each leader along the bottom, with no rope and no HP bar; `front` stands a small card in front of each army. `gozen check` reports missing pictures and unknown kinds. Without armies the soldiers in ranks (`clash.soldiers`) remain.
- A clash shows a strike as a short burst of dust and sparks where the armies meet (no white line), and a soldier picture is drawn facing right, the engine turning the foe side to face left.
- Campaigns (ADR 0030, schema version 5): `regions` and `factions` in `data/` and `campaign` in `game.yaml` define a land of regions held by sides over turns, with the player's orders and generals. The state is in variables with generated names; the expression names `region`, `faction`, `campaign`, `generals`, `general`, `target` and `next_to` read it, and `set` writes a region's owner, troops and values and a general's troops. `gozen check` reports borders written on one side, unknown owners and capitals, a capital not held at the start, the orders' and the rules' words, and warns of regions in two parts and of a win or a defeat that holds at the start.
- The rules of a campaign (ADR 0030): the orders are listed in the campaign's place with "End turn"; the command `order` asks for the general and the target region (or takes them written), marches by the numbers of `clash`, and runs the order's `do` with `general` and `target` bound; `end_turn` lets the other factions draft and march by their `ai` rules and starts the next turn. A campaign ends once: `lose` or the end of the last turn runs `lost` and a game over, `win` runs `won` and clears the game. The new command `game_over` ends a game lost without a battle.
- A campaign's map (ADR 0030): the points named like regions stand flags in their owners' colours with the garrisons, a band tells the turn and the actions, the meters and a window of the region chosen show, the generals stand with their troops, and OK on a region lists its orders. Scripts take `order` and `end_turn`, and the trace writes `region`, `order` and `end_turn`. The clash reads the general's stats (`a.atk` and the rest): the generals are the game's actors, shared with its dungeons and battles.
- `gozen sim campaign` plays a campaign many times headless with a strategy for the player (`--as greedy|random|ai`, `-n`, `--seed`, `--format json`) and prints the win rate, the turns, the regions each faction held turn by turn, the factions that fell and when, and the orders given.
- An order with `fight: battle` decides its march by the game's battle: the general against the region's `defend` troop, the troops written back after it (a win keeps the share of the HP left), no game over on a loss. In battle, `self.troops` is a general's troops or the garrison of the region marched on.
- Campaigns in the manner of Kichikuou Rance: `calendar: week`, `count: orders` with `per_turn` on each order, marches open `until_taken`, `generals: N` marching together (the order asks who else goes), and `defeat: {out: N}` for a general beaten to no troops. `orders.<id>.open`, `campaign.week`, `campaign.year`, `campaign.taken` and `generals.<id>.out` read them.
- A clash shown as units (`fight: clash_view`): the generals against the region's `defend` troop, up to four units a side in front and behind, played by the rules round by round and shown as two armies on the terrain's picture (`terrain`, `clash.backgrounds`, `clash.soldiers`) with strikes, routs and a table of the losses. `on_win`, `on_lose` and `on_draw` run a general's word after a march. The soldiers in the ranks tell the troops (`clash.per_soldier`, `clash.rope`). With armies a unit shows few soldiers (`clash.max_soldiers`, 4 by default; one stands for the troops marched with divided by it unless `per_soldier` is set), and under `layout: below` a small face on each gauge and the cards under their armies tell whose is whose.
- A sortie screen for a march: who goes in the front and the back slots, each with a tactic. `clash.units` (1 to 4, 1 a duel), `clash.tactics` (how a unit picks the foe it strikes; the engine's front, weakest, strongest, leader and guard by default) and `clash.skills` (charged each round, used instead of a strike: power, all, heal). A skill with `cutin: true` shows its user across the screen first. A faction's `generals` march as a clash too, the strongest up to `clash.units`. `gozen sim campaign --tactic` compares the tactics. A script's `order` takes several generals with their tactics.
- `regions.<id>.landmark` (and `landmark_scale`): a cut-out picture of the region's city or fort stood on the campaign map's terrain at its point, with the owner's flag, smoking while `region.<id>.fought` is this turn or the last. `landmark_ground` (0 to 1, default 1) settles it onto the terrain with a foot shadow, a faded bottom edge and colours drawn toward the ground.
- `regions.<id>.area`: a region's shape on the campaign map, filled in its owner's colour with its border; `gozen check` reports areas that overlap or leave the picture.
- A campaign's map no longer draws every road and border by default: an area is only a faint wash of its owner's colour (none for a free region), and only the region chosen gets an outline and a thin arrow to each neighbour held by another side it can march on. `region_roads` and `region_borders` on the map (`selected`, the default, or `always`) bring back the lines of all the roads and the outline of every region; `draw_roads` is not read on a campaign's map.
- Five Banners (`examples/campaign`), the campaign sample: three factions, five regions and ten weeks, in English and Japanese, playable in the browser (`/play/campaign/`); `make campaign` and `make campaign-graphics` check it. The cookbook's "Make a campaign", the guide's "Campaigns" and the skill's campaign section describe the words.
- `gozen check` reports a faction or region written in an expression that is none (an owner compared with a misspelt faction, `next_to`), and events that call themselves on every run.
- A save made between commands keeps the random numbers (the envelope's `rand`), so `gozen.Restore` and the screen go on drawing the numbers the saved game would have.
- Dungeon themes (ADR 0032). `theme: cave` in a dungeon or in one of its `looks` fills the walls, door, floor and ceiling pictures and the floor and ceiling colors from `assets/dungeon/themes/cave/`; anything the YAML writes itself wins. `gozen theme list` names the five themes (`cave`, `ice`, `ruins`, `castle`, `crystal`) and `gozen theme add <name> <game-dir>` copies one into a game (it keeps files the game already has; `--force` replaces them). The pictures are embedded in the `gozen` command only, so game binaries do not carry them, and no network is used. `gozen check` fails with the new GZN1111 when a named theme is not in the game and says to run `gozen theme add`. The pictures are CC BY 4.0. The schema gains `Dungeon.theme` and `DungeonLook.theme`; the schema version does not change.
- The README and the site point GitHub Actions users to setup-gozen, which installs the release binary of the version in `go.mod`, with a CI section in `docs/development/ci.md`.

### Fixed
-- `gozen.Explore` no longer advances the random numbers of the session it is given when it picks its own seed, so a session saved before and after an exploration is the same.
 `chat.Mask` catches a word written in half-width kana or with a voiced mark as its own character (a half-width katakana followed by a half-width voiced mark, or a kana followed by U+3099). It now normalizes the text with NFKC before matching and hides the original characters of the match.
- The lines, choices and notices of a troop's events in a battle reach the trace (`say` and `notice` lines marked `in_battle`), so `gozen play trace` shows them, a replay compares them and `gozen play trace --check` checks them (GZN1404). Skip mode now stops before a battle line not read, as it does outside a battle. A replay of a trace written before this change, which has no battle lines, still matches.
- `gozen check` warns of an expression that uses a function's name as a value, such as `floor + 1` in a tile's commands where `floor` is the function and the floor's number is `var.floor` (GZN0114). Such an expression failed only when it was evaluated. `floor` stays the floor's number in `generate.size`, `generate.place`'s `count` and a roamer's `count`, `appear`, `wait` and `every`.
- A script's `walk` (and `face`) on a map or in a painted scene moves the party without a key, so the trace had no input for it and a replay of the trace stayed where it was and diverged. The trace now writes it as an `act` line (`walk`), and the replay walks the same way. A walk in a dungeon presses keys and was already in the trace.
- `DirStore` and `MemStore` refuse a save name that starts with a dot (`ErrInvalid`). `DirStore` wrote such a save but its `List` left it out as a hidden file, and it could take the name of a write's temporary file.
- `gozen check` checks `set: {actor.<id>.tactics: {...}}` written as a mapping: an unknown `mode`, a `preset` that `battle.tactic_presets` does not have (the member had no rows in battle) and `mode: preset` without `preset` are errors.
- A point of a map or a spot of a painted scene written without `at` (`fork: {}`) is the error "needs at", as one written empty (`fork:`) was; it loaded and stood at the corner of the picture.
- A key written beside a YAML merge (`<<: *base`) in `data/` or `game.yaml` overrides the merged one, as YAML means, wherever it is written. It was the error "duplicate key" when written after the merge and lost to the merge when written before it. A merge of a sequence of mappings is still not read.
- A line run from the F8 panel's Command tab (or a script's `do`) at the title, where no game runs, says so and is traced as a `dev_do` line with that error; it left an empty message and no trace line. A line whose YAML cannot be read is traced with its error too.
- The Edit and play loop page said F5 waits in a menu until the field is back; the field menu, the settings, the gallery and the character book are rebuilt at once and stay open, and only a battle or another screen makes the reload wait.

## v0.2.0 - 2026-10-21

Visual novels join RPGs: schema version 4 adds the novel window's roll back, skip, staging, voices and a second language, and `--dev` gains the F8 development panel. A game of schema version 3 or earlier needs no change.

### Added

- Schema version 4 for novel games (ADR 0025 to 0029). Its first word is `ui.rollback` in game.yaml (0 to 64 earlier events to roll back into, 8 by default; 0 turns rolling back off). The words of version 4 in a game of version 3 or earlier are the error `<word> needs schema_version: 4`; YAML of version 3 is read as is.
- Rolling back in novel games (ADR 0025): the "Back" button of the novel band, Q or the wheel up shows the line before with the state before it (flags, variables, items, answers), into up to `ui.rollback` earlier events; a battle, shop, save, screen or move stops it. The band also has "Save" and "Load". A script presses `back`, `save` and `load`; the trace writes `rollback` and `resume` lines, and `gozen play trace --check` fails with GZN1405 when a rollback did not go back.
- Skip mode and scene skip for novel games (ADR 0026). N or the new "Skip" button of the novel band passes the lines read until a line not read, a choice, a battle or the end of the events; Page Down or "Skip scene", shown when every line of the running event was read, goes at once to the next choice or line not read. An option taken before is drawn in the accent color. A script presses them with `press skip` and `press scene_skip`, a trace's `say` lines carry `read` and its `skip` lines what skipping did, `gozen play trace` marks the lines not read, and `gozen play trace --check` fails with GZN1404 when skipping passed one.
- Staging words for novel games (ADR 0028, schema version 4): `stand` places portraits on the novel window's stage as written (`who`, `face`, `at`, `enter: fade|slide`, `leave`, `none`); `effect` takes a map (`name`, `who`, `seconds`, `color`, `hold`) to shake one portrait or fade through a color, and plays the reactions of moving portraits (`nod`, `hop` and the rest); `music` takes `fade` and `stop`; `wait: {seconds, skip: false}` holds in skip mode; `sfx: {name, wait: true}` holds until the sound ends. The session's effects and the paths of `Explore` carry `stand`.
- Voices (ADR 0028, schema version 4): `say.voice` names a line's recording, in the speaker's `voices` folder or as a path under `assets/`; it plays when the line opens and stops at the next (`ui.voice.cut`), auto waits for it (`ui.voice.auto_wait`), and lines passed by skipping or a replay stay silent. The settings have a voice volume and one for each voiced actor. `gozen check` reports missing voices and warns of the lines of a voiced actor without one (GZN0109); a session and `Explore` see `Effect` kind `voice`; a trace has `voice` lines, and `gozen play trace --check` reports a voice played while skipping or one that could not be read (GZN1406).
- The game's text in two languages (ADR 0027, schema version 4): `written_in` is the language of `data/`, `languages` the languages the player may choose, and `lang/<code>.yaml` maps each text to its translation. Lines, speakers, choices, prompts and notices are translated as they are shown, the names of the definitions when the language is chosen; read lines stay read in every language. The settings have a language row; changing it shows the open line, its speaker, the question, its options and the backlog in the new language at once, with the values their `{expressions}` had. `gozen check` reports a translation that changes an `{expression}`, warns of stray keys (GZN0110) and of each text not translated (GZN0111), and lays out the lines in each language. A game loaded with an overlay that sets `language` gives its requests in that language.
- A choice can have an `id` (schema version 4): the state remembers the option taken, read as `chose.<id>`.
- A save made in the middle of an event goes on at its line: it holds the state when the event began, a cursor (the event, the line, the answers) and the random bytes, and the screen and `gozen.Restore` begin the event again and read on to the line.
- The development panel (ADR 0029): F8 under `--dev` opens tabs of the state (flip a flag, step a number), a table of the flags the events set and read, the events to jump to with their read rates, a line of YAML to run, and the frame meter; its tables are measured in the font, so the values line up whatever the length of a name. Edits go through `set` (trace `dev_set`), jumps start the event at a line (trace `jump`); a script does the same with `jump EVENT [LINE]` and `do YAML`, presses F8 as `press panel`, and runs a line typed into the Command tab (`type`) with `press ok`.
- `gozen check` warns of a flag set but never read (GZN0112) and read but never set (GZN0113); a flag declared in `state.names` is exempt. `gozen book` has a Flow section with a mermaid graph of the events.
- `DB.StateUses` in the schema package indexes where each flag, var, item and other name of the state is written and read (events, troops' events in battle, places), shared by the checks of flags, `gozen book`'s flow and the `--dev` panel.
- The novel sample, After the Pass (`examples/novel`, a module of its own like Go Zen): a short story at a tavern in the novel window, with two choices read as `chose`, a flag, `stand` and the other staging words, three endings with their own pictures, and a Japanese translation in `lang/ja.yaml`. Its pictures are CC BY 4.0. Its tests read every way through it and the Japanese text with `gozen.Explore`; `make novel` and `make novel-graphics` run them in CI. The README and the site's top page show novel games with pictures taken from it (rolling back, skipping to the line not read, the language, staging, an event picture), the site plays it in the browser at `/play/novel/` (checked by `make website-play-check`, which now also leaves out the frame meter's first numbers after the first frame when a stand-still posts them late), and `skills/gozen` has a section on novel games.
- The README and the site have a Playtesting section: a picture or GIF of each key of `--dev` with one line (F5 reload, F9 notes, F7 win rates, and the F8 panel's State, Flags, Scenes, Command and Frames tabs), taken by `make docs-images` like the others. A run of the picture ledger can play a copy of a sample's game and change one of its files after a shot (`edit`), which films the hot reload.
- The character book (ADR 0031, schema version 4): `profiles.<id>` in data/ gives a character a page with a name, a title, the standing picture and the faces to switch between (a puppet moves), fields of the game's own labels, an introduction with `{expressions}` and how the character sees the others. The Characters screen lists them (a shadow and ??? until `when` holds; once open, kept in `gallery.json`) and opens with `open: profiles`, from the title and the menu and the novel bar when `ui.profiles: true`, and under `--dev` from the title, the menu and F6, with every page open. A profile's icon, like the other face icons, is cut around the face `gozen art faces` found (assets/faces.json), which now also looks at the actors' and the profiles' standing pictures of a game with a character book; `gozen check` warns of one without a box. `gozen check` reports the actors, pictures and faces a profile points at and does not find, its expressions and its relations; a session reads `profile.<id>.unlocked`. `make docs-images ONLY=a.jpg` remakes one picture of the ledger.

### Changed

- The minimum Go version is raised from 1.26.9 to 1.26.10: govulncheck at 1.26.9 reaches GO-2026-6809 in crypto/x509, fixed in 1.26.10.
- schema_version 4 is opt-in. The words of version 4 in a game of version 3 or earlier are the error `<word> needs schema_version: 4`; a game that stays at version 3 needs no change to its YAML.
- Saves are written at format version 2 (the cursor of an event, the random bytes and the state's `chose`). A save of version 1 is still read and is written back at version 2 on the next save. An engine before this one refuses a save of version 2, so a game that updates should update its players' engine at the same time.
- A read line is known by its source, the speaker and the text as written before `{expressions}` and any translation, so a line with a variable is read once whatever the value (ADR 0026). `read.json` is now an envelope with a format version and the game id, like `gallery.json`; the bare list of earlier versions is read, its keys still count for one version, and it is kept as a backup on the next write. A record of another game or of a newer engine is left as it is.
- F8 under `--dev` opens the development panel instead of toggling the frame meter; the meter is the panel's Frames tab, which leaves the game running. `?fps` in a browser shows the meter as before.
- The settings show only the rows a game uses: a game without troops has no battle rows, one without voices no voice rows, one with a single language no language row.
- The README's and site's screens: the F7 and F8 pictures moved to Playtesting, and Go Zen's event picture gave way to the novel sample's ending picture with its line.
- Screenshots (a script's `shot`, `--shots`, `--until`, `gozen play shots`) are written off the game loop by background workers, as PNG at the fastest compression: a filmed run no longer waits about a second for each 1920x1080 frame (the Go Zen battle capture of 183 frames took 249 s and now takes 17 s). The pixels are the same; the files are about 15% larger. All of them are written before the game exits.
- `gozen check` loads the puppets of a game side by side.
- The dungeon view reuses its vertex buffers instead of allocating them for every wall and floor each frame: a 10-second walk in Go Zen's dungeon allocated 1.45 GB and ran 80 garbage collections, now 0.18 GB and 24.
- Loading a game decodes colors from their nodes and keeps the fields of each definition type, about a fifth faster with a fifth less memory (Go Zen 149 ms and 71 MB, now 118 ms and 55 MB).
- A save read again (each trial of the F7 measurement and of `gozen sim battle --state`, a rollback) skips the checks it already passed and only decodes the state; `gozen sim battle --state` takes about half the time.

## v0.1.0 - 2026-10-21

The first public release.

### Added

- `ui.talk_portrait` in game.yaml (schema version 3) places the speaker's picture beside the `box` message window (`x`, `bottom`, `height` as fractions of the screen), so a game can bring the speaker close; Go Zen shows the upper body. `title_text` (sizes, letter spacing, colors) and `fonts.subtitle` letter the title screen; Go Zen's title is set in Uncial Antiqua and Cinzel (SIL OFL 1.1) over the town map, and its inn opens the skill tree. A script's `play NAME EVERY` films a battle every EVERY ticks. The README's pictures of the plaza, the town map, the dungeon, a battle, a cut-in and a moving portrait are GIFs made by `make docs-images`, and its first GIF runs through the map, a dungeon, a battle and a talk; a GIF of the image ledger can join frames of several runs (`run:` in `frames`). The commands to verify a release moved from the README to the site's Install page.
- `skills/gozen`: an Agent Skill for Claude Code and Codex. It holds the minimal game, the required parts, the YAML traps, the error codes and `gozen sim`, and the rule to run `gozen check` until it passes. Its commands are run by the docs tests.
- Go Zen in the browser: `make website` builds the sample for `GOOS=js` into the site at `/play/go-zen/`; the program fetches the game's files before it starts, with the pictures as WebP of the same size (57 MB of files become 18 MB) and the page showing how much is left. The engine reads WebP pictures (backgrounds, portraits, puppets) besides PNG and JPEG. `make website-play-check` opens the built page in headless Chrome and fails when nothing is drawn; the Website workflow runs it.
- A web build is lighter and fits phones: the browser decodes the WebP and JPEG pictures after the first frame (createImageBitmap), so the game goes on while they come in; the title has no item to quit; the Go Zen page cannot be zoomed, scrolled or long-pressed, says how much it downloads and that the sound starts at the first touch or key, and `make website-go-zen` converts only the pictures that changed. A frame meter (TPS, FPS and the longest and average Update and Draw of each second) shows with `?fps` in a browser, where `window.gozenStats` holds its numbers, and with F8 under `--dev`; `make website-play-check` reads it and fails when a frame takes longer than `WEB_MAX_FRAME` (250 ms), and counts a stand-still that began before the first frame. A Release Smoke workflow builds the release artifacts on every pull request and runs them on Linux, macOS and Windows.
- YAML game loading and validation, expressions, events, battle rules, world navigation and versioned saves.
- Headless execution, Ebitengine presentation, audio and an embedded-game runner.
- The gozen command with six tools: check, sim (battle, dive, floors, design), play (trace, notes, shots), book, pack (release, trial) and art (prompt, mosaic, fetch, faces, puppet), plus version and help; ONNX inference in art mosaic and art faces needs a cgo build and uses user-supplied models and runtime libraries.
- Diagnostic codes (ADR 0024): a diagnostic can end with a code such as `[GZN1101]` whose first digit is the exit status, `gozen check --format json` and `gozen.Diagnostic` carry it as `code`, `gozen help GZN1101` explains it, and the site lists them on the Error codes page. An old command name exits 2 and names the new one (`gozen curve` is `gozen sim dive`); `check --no-layout` is `check --only structure` and `layout` is `check --only layout`. A troop or location named on the command line that the game does not have exits 2.
- Original minimal, headless and graphical examples with asset source and license records. The Go Zen sample (`examples/go-zen`, a module of its own) has CC BY 4.0 pictures and music; the code is MIT.
- Architecture dependency checks, public API inventory checks and CLI contract tests using atago.
- CI for lint (golangci-lint with gofumpt, go mod tidy, actionlint and zizmor for the workflows), unit tests across three operating systems and minimum/stable Go versions, graphics, CLI contracts, native and cross-builds, examples, race detection, govulncheck and CodeQL.
- A development balance panel (F7 with `--dev`): win rate, HP left after a win and win rate by level for the battles at the current location, measured inside the game loop with the same functions and seeds as `gozen sim battle`, and measured again after a hot reload. `gozen sim battle` gains `--state` (start from a saved state such as an F9 note's `.save`), `--as-is` (keep its HP, MP and states), `--hp` and `--streak`. When the party is hurt the panel puts the current-HP win rate under the healed one and shows how many wins in a row the current HP lasts.
- GNU-style options for the gozen command, its prompt and mosaic subcommands and the game runner: `--name value` and `--name=value`, one-letter forms for common options (`-n`, `-o`, `-v`, `-h`), options before or after arguments, and `--` to end them. Single-dash long options such as `-seed` are rejected. Every `--help` has the same shape: a title line with the version, [Usage], [Examples], grouped [Options], notes with the requirements, and the project links.
- The engine's own words (menus, battle messages, settings, saves, gallery, development panels) come in English and Japanese. `language: en` (the default) or `language: ja` in game.yaml picks them, and `text` lays the game's own wording on top. A test keeps the English list in step with every key the code shows. `text.Use` now takes the language (`text.English`, `text.Japanese`). `gozen book`, `design`, `memos`, `shots` and `trace` write their documents in the game's language; gozen's own diagnostics are English. `gozen check` warns when `language` is unset but the game is written in Japanese, and when the regular font lacks letters of the chosen words.
- Moving portraits (`puppet`): one picture plus small difference pictures (closed eyes, mouth shapes, other faces) in YAML blink, move the mouth while speaking (`Speak`/`Stop`), breathe, sway and tilt the head, let the hair trail behind on a spring, play one-shot reactions (`React`: hop, shrink, shake, nod, tilt) and fade between faces (`SetFace`). The head and hair move by deforming a mesh, so no layered artwork or rig is needed. Full-size difference pictures are cut down to the part that differs when loading. `gozen art puppet` checks a puppet, prints where each overlay lies, and with `--out` writes the small pictures. `examples/puppet` shows a streamer whose motions are tried with keys; its pictures are CC BY 4.0.
- puppet: swaying parts (`springs:` in the YAML) for ribbons, hems, sleeves, cords and the like. Each part is a rectangle or polygon with a root (an edge or a point), what it follows (`head`, or `body` for breathing and hop, shrink and shake), an axis, a spring and a cap; the far end trails the most and later parts lie over earlier ones. The hair is the first such part and moves exactly as before. No new Go API; `motion.hair` stiffness and damping are now capped at 10000 and 1000, and a stiff spring or a low TPS is stepped in smaller parts so it stays stable. `examples/puppet` sways the hoodie's drawstrings.
- The README and website pictures come from a manifest (docs/images/manifest.yaml) that says which sample, script and shot makes each one; `make docs-images` remakes them under Xvfb and CI fails on a stale picture. The shell steps and YAML examples of the README and the site are run and loaded in CI (`make docs-steps`), and the built site is checked for broken links (`make website-check`). The getting-started steps now run `go mod tidy` before copying Go's font, and the mosaic example marks the image for hand-drawn regions before adding one.
- The documentation is English only. The Schema page of the site describes every type and field (generated from data/schema/types.schema.json, with a description for each in website/data/schema_fields; a field without one fails the build and the tests), and docs/schema.md is gone. A cookbook page gives 30 short recipes for common tasks, each loaded by the tests; its commands are collected in one section. Tests now fail on Japanese in a Markdown document, on adult vocabulary outside the mosaic tool, and on a broken link or heading between the repository's documents.
- Contribution and security reporting guidance, plus Dependabot updates for Go modules and GitHub Actions.
- A release pipeline for the gozen command: archives for Linux, macOS and Windows on amd64 and arm64, `.deb`, `.rpm` and `.apk` packages, and a Homebrew cask. Release archives and Linux packages include the license texts of the linked dependencies under THIRD_PARTY_LICENSES/, an SBOM per archive, a cosign-signed checksums.txt and SLSA provenance. The prebuilt binaries have no ONNX inference. `gozen version` prints the release version.
- Nightly fuzzing, per-platform dependency license checks, gitleaks, OpenSSF Scorecard and himorime benchmarks in CI; a code of conduct, issue and pull request templates and a contributors section.

- Schema version 3 (ADR 0022): maps and painted scenes as two more ways to show a location, beside the menu and the dungeon. `map:` is one picture with `points` (each may lead `to` a location, say a `locked` line while its `when` fails, run `do` once) joined by `roads` (`via` bends, `steps`, `encounters` met on the way, `do`); `stage:` is the location's background painted from a fixed camera with its `depth`, `scale`, `walk` and `blocks` polygons, `fronts` that hide those behind them, named `spots`, areas for its `exits`, places for its `people` (standing `at` or walking a `path`, drawn as a box `doll`) and `things` to look at. The rules know one position, `spot` (a point or a spot, saved, readable as an expression and settable with `set` in the development mode); the free walk between points is the screen's and is not saved. The points of a map and the people, things and spots of a stage are ordinary menu entries, so `pick`, `Explore` and `gozen sim design` walk them unchanged; `exits[].at` and `move.at` name the spot or point to arrive at. `Person.bubbles` are lines said now and then in a balloon, `Actor.doll` dresses the leader's doll. `gozen check` reports their mistakes with file and line and warns of points and exits no one can reach; `gozen book` lists them. No public Go API is added. The game window shows a stage as the painting with the leader walking it as a box doll (arrow keys; a click walks to the floor; walking into an exit's area leaves; the menu key lists the entries and walks to the one chosen), hidden behind the fronts and where the depth is nearer than the feet; scripts walk to a spot with `walk SPOT`. The people stand or walk their paths as dolls colored from their pictures, say their `bubbles` now and then (in balloons just over the head, all of one size set by `ui.balloon` in game.yaml, kept on the screen and apart, with a round face from the doll's own `icon` picture, or cut around the face that the new `gozen art faces` finds with the face detector of `gozen art mosaic` and writes to `assets/faces.json`; the game reads that file and runs no model), turn to the leader to talk (OK within reach of what the leader faces), and things and spots with do run when looked at or stepped on. A map shows its picture (with the roads painted in it; `draw_roads` draws their lines too) with a small marker on each point (a pin, or the map's or the point's `marker` picture) and a name plate kept clear of the others (its text sized by `label_size`; the unvisited as `unknown` says: hidden until the roads reach them, dim, a "?" plate, or named; the closed gray), and the token (the map's picture, else the leader's round face as in the balloons, sliding with a ring at its feet; `token: doll` walks the leader's doll instead) goes along the roads to the point chosen with the arrow keys, a click or the menu's list; a road's battles and do come when the token reaches its end. A click or a tap in a painted scene walks the way around what blocks (A*), and on someone or something walks there and talks or looks; a touch is a click where it lifts, a long press on a map or a scene opens the list (elsewhere it is nothing, and lifting still clicks), two fingers are the right click; scenes and maps run in a browser (GOOS=js).

### Changed

- The sample game is Go Zen (`examples/go-zen`): a town on a painted map, a plaza to walk, a three-floor dungeon, moving portraits and a soundtrack, at 1920x1080. Wayfinder (`examples/play`) was removed; the README and site pictures are taken from Go Zen.
- The minimum Go version is raised from 1.26.4 to 1.26.9: govulncheck at 1.26.4 reaches standard-library advisories in net/http, os, encoding/xml and encoding/asn1 that 1.26.9 fixes.
- Schema version 2 (ADR 0021): the commands `pick` (a menu entry of the current place), `turn`, `step` and `walk` (dungeons), `use` (an item from the menu, with `target`) and `equip`; `set` on `gold`, `item.ID`, `party`, `location` and `actor.ID.tactics` (the last three take names as written: `location: camp`, `party: [hero, sela]`), and on `actor.ID.hp`, `mp`, `exp`, `level` and `sp` only in the development mode and tests (`gozen check` warns where game data does it); the expression names `menu`, `map`, `cell(x, y)`, `result`, `over`, `cleared`, `repairs` and `actor.ID.tactics`; and `verbs` and `screens` in game.yaml to declare a game's own commands and screens. Versions 0 and 1 read as before; the new words need `schema_version: 2`. The examples use version 2.
- An unknown command name is still an error unless game.yaml declares it in `verbs`, now with the nearest command (`did you mean "say"?`). `gozen check --format json` prints every error and warning as a JSON array of `{file, line, col, path, message, severity}`. `data.Load` returns definition errors as `data.Diagnostics` with the same fields.
- The root package `gozen`: `Load` and `Validate` a game, `New` or `Restore` a `Session`, `Do` YAML commands on it (one at a time, each followed by what it sets off), drive it from a screen with `Start`, `Next` and `Answer`, read it with `Query` (an expression into a Go value), `Save` and `Clone` it, try every branch with `Explore`; `Request` and `Effect` are single structs, a `Policy` answers choices and battles, and `DirStore` and `MemStore` keep saves. The older packages stay until the users have moved.
- `play.Main` runs a game in a window with the standard options (what `runner.Run` did; `runner.Run` now calls it and goes away later). `play.New` takes a `gozen.Session` and returns a `Screen` (an `ebiten.Game`) for a program's own loop or a browser; `play.Config` is `Store`, `Mute` and `Output`. Saves go through a `gozen.Store`: the user's config directory by default, localStorage in a browser (GOOS=js), memory for scripted runs. Wayfinder runs in a browser.
- Breaking: `play.New(fsys, Config)`, `play.Game` and `play.Development` are gone; use `play.Main` with the options, or `play.New` with a session.
- Breaking (ADR 0021, stage 6): the rule packages are no longer public. `rpg`, `event`, `battle`, `headless`, `expr`, `savefile`, `text`, `world` and `dungeon` moved under `internal/`, and `runner` is gone; use the root package `gozen` (`Load`, `Session.Do`, `Session.Query`, `Explore`) and `play.Main`. `data` is now `schema`, the YAML definitions as Go types, counted in `api/schema.txt`. `react.Book` and `chat.Script` are opaque (read their parts with `YAML`); `react.Mind.NewSession` is `Reset`. The public API went from 1,450 identifiers to 197, plus 619 in the schema.
- More words for tests and tools (ADR 0021): the commands `buy` and `sell` (a shop's trade, as its screen does it) and `act` (a move for the next battle fought on AUTO), and `equip` with only `actor` for the best equipment; `set` on `pos.x`, `pos.y`, `pos.facing`, `steps` and `roamers: none` in the development mode, and `actor.ID.tactics` with its rows; the expression names `ran.EVENT` (`count`, `order`), `cell(x, y).raw` and `.shown`, `completed` and `moved`, and `actor.ID.tactics.rows`. `Load` takes extra file systems laid over the game, `DefaultPolicy.Prefer` picks options by label, `ExploreOptions.NoArrive` skips arrivals, `Effect.Faces` and `Effect.At` keep an image's portraits and its place among a path's requests, and a say request's `ID` is the speaker's actor.
- Breaking: the public API is being cut down to a small shape (ADR 0021, read with an expression and change with a command). First step: `assetfs` and `sound` are no longer public; `data` no longer aliases the definition types that no caller names (43 types), and `data.Validate`, `data.CurrentSchemaVersion` and `play.Run` are gone; helpers used only inside their own package (in `battle`, `chat`, `event`, `expr`, `headless`, `react` and `rpg`) are unexported; the inventory no longer lists members of unexported types; the empty `x/` placeholders are removed.
- Breaking: a game without `language` now shows the engine's words in English. Japanese games add `language: ja` to game.yaml. Wayfinder sets `language: en` and keeps only its own wording in `text`.

### Fixed

- The way a `walk` takes in a dungeon (in events, sessions and the headless player) now goes over a tile with `once` that has gone off, and, when there is no other way, over a tile that keeps the party where it is (a steam vent that hurts, a roamer to fight); it still never steps on one that may take the party elsewhere. A generated floor whose only corridor held such a tile left the goal unreachable.
- check: a line said by an actor with a moving portrait (`puppet`) is checked against the portrait's faces, not against pictures in the `faces` directory, so the faces only the portrait has are no longer reported as missing.
- A `walk` command longer than 64 steps no longer stops with "events nested too deep": each step goes on as the walk's continuation instead of a frame nested in the last one.
- Moving from a generated floor with roamers to another dungeon with `move` leaves the roamers behind; walking there used the last floor's roamers and could panic.
- react: `Config.MaxRunes` also cuts the text that a game's own `Analyzer` receives. A `React` call whose condition fails to evaluate no longer records the text as recent, so a retry is not counted as a repeat; the turn still advances and expired memories are dropped, as the documentation now says.
- chat: `Log` copies `Message.Values` when a message is posted and when `Post`, `Recent` and `Since` return it, so changing a returned map no longer rewrites the log. A crowd script with a NaN `rate` is rejected.
- A YAML value with a tag where a list is expected (for example `names: !x 0`) made the YAML library panic. Crowd scripts, reaction books, puppet specs, game data and the command's configuration files now report it as an error. A fuzz test for `chat.Parse` and `react.Parse` keeps such inputs.
- battle: state multipliers on a stat and state resistances are multiplied in a fixed order, so the same seed rounds the same way on every run. A party member's weapon element is taken in the game's slot order. `rpg.Actor.StateResist` follows the same order.
- `rand(n)` and `rand(a, b)` in expressions return an error for NaN and cap counts above 2^53 instead of panicking. Event gold, damage and experience amounts that are NaN or out of range saturate instead of wrapping.
- The expression parser rejects nesting deeper than about a hundred levels with an error instead of risking a stack overflow.
- assetfs: `OverlayFS.Stale` returns the error when an original picture cannot be read (permission, I/O) instead of silently leaving it out; only a missing original is skipped. The development hot reload likewise treats only missing files as absent.

### Verification limits

- Published installation, Windows/macOS runtime checks and remote CI results remain unverified locally. Cross-builds do not establish runtime support.
- Real audio and ONNX inference need separate runtime verification; model-dependent test skips are not inference results.
