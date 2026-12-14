# Collections from several creators

A collection groups selected lessons into one pack. Each contributor can keep their own sources, titles, credits and backing music. A learner can choose one lesson, a course, or everything that fits. They send the selection in one transfer. The firmware must support collections before it can receive one.

## For lesson authors

Follow the fitted firmware’s lesson guide. Start numbering your own lessons at 1. For a lesson that needs its own music, supply that score using the fit’s packer or put the music in its supported setup instructions. If the packer accepts one score per pack, make separate packs for different scores. Keep the editable lesson, credits and any assets together. Share only names, links and music you have permission to publish.

For [lessons from recordings](LESSONS.md#make-a-lesson-from-a-video), assemble the verified packs. Keep raw exports, videos and transcripts out of the catalog. Check that each lesson still loads its intended backing at its new position, including after a lesson with different music.

Include the matching `.credits.json` with a submitted pack. A lesson-specific credit takes priority over a course credit, then the catalog byline. The installer can show full names. Give people distinct short names in the FM-1 font. Embedded credit and video cards travel with the lessons containing them. Selecting only part of a course can omit its final credits page.

Try each lesson by itself, then after a different creator’s lesson. The builder preserves the instructions, including any references to earlier lessons, previous song state and numbers written into prompts. Explain prerequisites. Warn learners before a setup can replace music and offer a way to leave first. Follow the fit’s backup instructions.

## Add collections to an existing C4 fit

Keep the existing lesson compiler, player, setup operations and sender. Bring over [the directory reader](../player/collection.h), [the Python catalog tools](../tools/tater_collection.py) and [the assembler and picker](../tools/collection/). These are optional for a fit that only needs a test lesson. A firmware already using C4 still needs explicit support for the new resource layout.

1. **Define the transfer.** Reserve a new envelope version or equivalent capability for collections. Keep reading old packs. Validate the fit, checksums, lengths, slot limits, progress area, fonts, steps and commands as before. Advertise collection support only when the new reader and setup path work. Both senders must check the capability before starting a write or erasing progress. An older device should offer an update and leave its current pack intact.
2. **Read the directory.** Include `collection.h` after the course reader that provides `tc_u16`. For the collection version, pass the bytes after the C4 fonts (excluding progress), their length, the lesson count and the fit’s resource validator to `tc_bank_ok`. For a fit whose music lives entirely in setup instructions, pass a null validator and store no assets. Validate the directory before mounting or using any lookup. Use the existing resource path for old packs.
3. **Use the selected lesson.** For assets, call `tc_bank_item(bank, count, lesson, &size)` when a setup requests music. Use the same lookup for later clip loads and supported computer-led playback. Resolve the current one-based lesson each time. Do not load music just because a pack is received, browsed or mounted. Preserve the fit’s existing protection for user songs, presets and samples.
4. **Show names.** Use `tc_bank_label(bank, lesson, 0)` for the byline and group `1` for the course on the lesson list and opening. Follow [Browse on the FM-1](#browse-on-the-fm-1) to add the shared menu. Use a generic entry screen for collections regardless of count.
5. **Build the catalog.** Validate every input using the fit’s own reader. Pass the C4 body (without transfer header or progress), metadata, parsed credits and `check=validator` to `catalog_course`. Use `check=None` for setup-only music, and `bank=True` for an existing collection. Each entry needs `id`, `title` and `fit`. Optional `author`, `deviceAuthor` and `deviceTitle` supply fallback labels. The credit field `device_name` supplies an individual’s short name. Display labels are printable ASCII, shortened to at most 24 characters and 208 pixels in the default small font.
6. **Wrap the output.** Supply a local JavaScript module exporting the target `fit` string and `wrap(content)`. Return `{bytes, size, limit}` with the finished transfer bytes, actual slot usage including reserved space, and the matching limit. Build the target header and checksum here. The shared assembler preserves source order and local branches, changes lesson ordinals, stores one matching font block and deduplicates byte-identical scores. It rejects mismatched fits or fonts, mixed resource models and oversized selections. Limits include 63 lessons, 65,535 bytes up to the font block and 65,535 bytes for the bank. The target slot may fill sooner.

## Browse on the FM-1

For a collection, offer **All lessons**, **Browse by course** and **Browse by creator** as soon as the learner chooses **Start lesson**. Preserve the normal entry point for earlier packs. Use [SELECT] to move, [OCT+] to open the highlighted item and [OCT−] to return to the previous list. The lesson card uses **Begin**. With one course by a creator, open that creator’s lessons directly. With several, list only that creator’s courses and then only their lessons in the selected course. **Other lessons** groups entries with no byline. A number next to a course or creator counts its lessons.

These 240 × 240 screens show the menu in an emulator with a 32-lesson test collection. The first 30 lessons have no byline. Selecting Artist One opens lesson 31 directly because that creator has a single course.

| Lessons | Courses | Creators | Lesson card |
| --- | --- | --- | --- |
| ![Lessons with Browse by creator selected](images/collection-menu/root.png) | ![Three courses and their lesson counts](images/collection-menu/courses.png) | ![Two creators and Other lessons](images/collection-menu/creators.png) | ![Lesson 31 by Artist One with Back and Begin](images/collection-menu/resume.png) |

### Use the shared menu in a fit

The [menu reader](../player/collection_menu.h) is independent of the display and storage drivers. It uses the same validated collection directory and keeps the original lesson numbers. An existing T4B1 collection works without repacking. Firmware compiled before the menu was added can still support collections with its earlier navigation.

- Include `collection_menu.h` after `collection.h`. Keep one `tc_menu` per player, initialize it with `tc_menu_init(&menu)` each time the browser opens and discard its state when the pack changes. The structure uses 132 bytes for up to 63 lessons and holds no pointers into flash.
- Route signed [SELECT] changes to `tc_menu_turn(&menu, change)`. While browsing, keep these movements and the two answer buttons out of the instrument. Accept a new answer only after release and redraw. Reset the input queue or advance its revision when changing pages.
- On [OCT−] or [OCT+] call `tc_menu_press(&menu, bank, count, current, back)`. Supply the validated bank pointer, lesson count, current one-based lesson and a nonzero `back` only for [OCT−]. A zero return means redraw. A nonzero return means go home on Back or start the selected lesson on Begin. Never change the song on a turn, group selection or Back.
- After each turn or page change, get the actual lesson with `tc_menu_lesson(&menu, current)`. Use the returned number to find its title, author and score. On group pages this returns the fallback `current`. Initialize it to the last started lesson, or 1. Persist progress only when a lesson starts.
- On `TC_MENU_LESSONS` use the existing lesson card and byline. On other pages use `tc_menu_title`, `tc_menu_label` and the zero-based `menu.index` within `menu.count` rows. Show `menu.row[i].count` only on the creators and courses pages. Root rows have no counts. Grouping uses the assembler’s shared label offsets, so use distinct device names for distinct creators and courses.
- If the fit keeps extra jump controls, enable them only in unfiltered **All lessons** (`menu.page == TC_MENU_LESSONS && menu.tab == 0`). The filters take precedence.

For a 240 × 240 display, center the heading at y=13 and the outlined [SELECT] turn hint at y=54. Draw up to three rows at y=86, 121 and 156. Show a small triangle to the left of the current row and right-align counts. Scroll the window to keep the active row in view. Reuse the existing outlined octave controls at y=188 with captions at y=216. Use **Home** at the root, **Back** deeper in the browser and **Open** until a lesson can begin. Only physical controls have borders.

Test nonadjacent entries by one creator, two creators sharing a course, missing bylines, a single lesson, more than three groups, all 63 lessons and a return from every page. The [native navigation test](../tests/menu_navigation.c) covers grouping, filtering, bounds and cursor restoration. Verify the actual encoder direction, visibility, persistence, independent scores and unmodified music while browsing on the target.

## Offer web and command-line selection

Serve the validated catalog as data with a checked digest. Import `picker` from [picker.mjs](../tools/collection/picker.mjs) and include [picker.css](../tools/collection/picker.css). Call `picker(root, fit, courses, wrap, change)`. The callback receives the assembled result with its lesson count or `null` for an invalid selection. Disable sending until the choice fits and lock it during transfer. Keep confirmation, progress resets, target detection and write safety in the fit’s normal sender. Let people send original packs separately.

For offline builds, call `build_collection(manifest, output, fit, load, verify, wrapper)` with paths for the JSON manifest, new output and trusted fit module. This uses Node.js 18 or newer to run the same assembler as the browser. The manifest lists source packs in order. Resolve each `pack` relative to the manifest and use a unique `id` for each entry.

```json
[
  {"id":"rhythm", "title":"First rhythm", "author":"Alex", "pack":"rhythm.tater"},
  {"id":"bass", "title":"Bass jam", "author":"Sam", "pack":"bass.tater"}
]
```

The fit’s `load(image)` validates a source and returns `(content, validator_or_None, is_collection)`. Its `verify(image)` must reject any invalid finished transfer before the output is written. The builder reads matching credits beside each source pack. Keep wrapper code under the fit maintainer’s control.

## Verify the fit

Run `python3 -B -m unittest discover -s tests` in the kit with Node.js and a C compiler available. The shared tests compare JavaScript output with Python and C readers. The optional directory starts with `T4B1`, a resource count byte, one five-byte row per lesson, then one more offset than resources, terminated labels and the resources. Each row holds two little-endian 16-bit offsets for creator and course, then a zero-based asset index (255 for no assets). Resource offsets are little-endian 16-bit values. All offsets are relative to the bank start. The final offset equals the bank length.

For the fitted player, test selecting all, a subset and a single lesson. Include two creators who both start at lesson 1, two different scores, one repeated score and an oversized selection. Verify each score after switching back and forth. Check bylines, credits, exits, selection after restart, legacy packs and refusal by older firmware before any write. Measure firmware space and test the actual packaged build in the emulator. Browser tests with simulated MIDI and emulator tests are separate from physical verification. Follow the fit’s hardware and backup procedure before testing on an FM-1.
