# Building TATER itself

Use this repository when changing code shared by firmware integrations. To bring TATER to another firmware, start with [Fitting TATER](FITTING.md). To make a lesson for an existing integration, start with [Writing lessons](LESSONS.md).

## Implementation and verification

The framework contains runnable tools and shared player components. Each firmware integration implements its own hardware-facing behavior and documents its supported features, release status and hardware test results. When documenting a fit, distinguish a feature present in code, a tested native build, a packaged target run in an emulator and an observed result on a physical FM-1. Record the revision and test scope. A host test of a USB message handler does not establish physical USB or flash behavior.

## What belongs in each repository

This repository contains reusable C player code in [player/](../player/), Python authoring and playback tools in [tools/](../tools/), and the [Teachie Beachie reference](../reference/README.md). Each firmware integration owns its hardware bindings, supported lesson commands, wire protocol, storage, build and device tests. Build a lesson pack in the repository for the firmware that will receive it.

| Shared framework | Supplied by each firmware integration |
| --- | --- |
| [Lesson workflow](../skills/tater-lesson/SKILL.md), caption import, local transcription, selected frames and review notes | Read-only music export, selection of the intended parts, validation of the packed music and playback checks |
| Reading numbered steps, hints and replies from Markdown | Names and meanings of the instrument's tracks, pages, dials, effects and musical actions |
| Layout of cards, strips and outlined controls using the bundled [lesson font](../tools/assets/fonts/) | Drawing the result on its display, reading controls and setting panel lights |
| Course records, scene bounds, gesture matching and sequencing | Playing notes, observing the musical clock, checking a lesson's conditions and setting up its song |
| Encoding and reading the lesson directory and its tagged fields | Finding storage, remembering progress, fitting the player into flash and RAM, and transferring lessons safely |

Keep a Git remote for the shared framework in each integration repository so improvements can travel between them. Checks that depend on a particular instrument’s musical state belong in its integration.

## How a full course is stored

The shared tools support several lesson-pack formats. The following describes the C4 course format and the smaller card format; integrations choose the format their runtime supports.

The [Markdown reader](../tools/tater_author.py) preserves the order of a step's fields, including repeated hints. The [scene compiler](../tools/tater_course_scenes.py) lays out the main screen, each hint and each answer reply separately. A corner strip records its [bounds](../player/scene.h) so the instrument can keep drawing around it.

The full-course format, C4, retains the lesson directory, two font offsets and firmware-specific resource used by the earlier C2 and C3 formats. Each step stores its length, kind and flags, followed by tagged fields with lengths. The fit supplies the instructions for actions such as placing a kick. It checks each instruction against the pages, controls, tracks and storage it supports before executing a setup. The transfer also identifies the intended fit. See the [course writer](../tools/tater_course_stream.py) and [C directory reader](../player/course4_stream.h).


For a C4 fit that combines independently authored packs, see [Collections from several creators](COLLECTIONS.md). The optional resource directory maps each lesson to its own music, byline and course. Run the collection tests with Node.js 18 or newer and a C compiler.

For a smaller fit, reuse the [basic card reader](../player/course.h), [gesture matcher](../player/gesture.h) and [scene validation](../player/scene.h) and support only the fields needed by the test lesson. A fit can wrap these in its own versioned pack. The sender and reader must agree on the envelope, fit identity, validation and progress layout. Sharing Markdown or a scene format does not make finished packs interchangeable.

## Check a shared change

From this kit’s root, run:

```sh
python3 -B -m unittest discover -s tests
```

The [media tests](../tests/test_tater_media.py) cover caption formats and errors. With FFmpeg and FFprobe available they also use a short generated clip to check frame selection, the cache and review reporting. A skipped video test leaves that path unverified. These tests use supplied captions. Test actual speech recognition separately with a local model and known narration. Follow [the fitting guide](FITTING.md#enable-assisted-lesson-authoring) for a complete trial.

The suite checks Markdown fields, scene and course encoding, fonts and credits. With a C compiler on the path it also checks that the device reader accepts the Python writer’s output and rejects truncated data. Follow shared changes with the affected fit’s packer and runtime tests. Use the affected fit’s workflow for its dependencies, packer, target build and device tests.
