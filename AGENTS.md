# For an AI assistant working in a TATER repository

TATER is the Tutorial Authoring Toolkit and Execution Runtime for the M-VAVE FM-1: a lesson player that is built
into an FM-1 firmware, and the tools to write lessons for it. This file is for you, whichever assistant you are. The
person you are helping may never have programmed. `README.md` is theirs.

**Before anything else, read `LOCAL.md` if it exists.** It holds what is true of this computer and this FM-1 (where
things are, what the FM-1 runs, where the backups are). It is not in the repository.

## Which job is it?

Choose the row that matches the request. If the goal is unclear, ask.

| They say something like | The job | Read, in this order |
|---|---|---|
| "Fit TATER to this firmware" | **Fitting:** build the player into a firmware | `docs/DESIGN.md`, `docs/QUESTIONS.md`, `docs/FITTING.md`, `docs/ROOM.md`, `docs/HOOKS.md` |
| "Turn this recording or export into a lesson" | **Guided authoring** | [Creator guide](docs/LESSONS.md#make-a-lesson-from-a-video), [lesson workflow](skills/tater-lesson/SKILL.md) and the fit’s `port/AUTHORING.md` where provided |
| "Let's write a lesson", "change lesson 4" | **Lesson writing** | The fit’s `port/CREATE-A-LESSON.md` and `port/WORDS.md`, the lesson file, then `docs/LESSONS.md` as needed |
| "I'm stuck on step 5", "what does this card mean?" | **Tutoring** a learner | The lesson's file and its notes; the firmware's own manual |
| "Build TATER", "work on TATER itself" | **Building the kit** | `docs/BUILDING-TATER.md`, `docs/DESIGN.md`, the affected shared code and its tests |

In the template, `port/` contains an inventory. For lesson work, use the matching fitted repository and revision. Find its author, vocabulary and install guides through [Writing lessons](docs/LESSONS.md). Confirm the target before suggesting a command. Do not assume that a feature or command from one fit exists in another. For the distinction between implementation and hardware verification, see [Building TATER](docs/BUILDING-TATER.md#implementation-and-verification).

For a new integration, agree on the required runtime capabilities and a small test lesson. Do not assume the contributor wants to author a course or publish lessons. For lesson authors, support tutorials, walkthroughs, musical exercises and guided jams without imposing a course structure. Start from the shared code and existing upstream build. Consult a particular fit or the historical reference for a specific behavior. The files in `docs/first-test/` record the first SLOOP trial and do not set policy for future fits.

For collections from multiple creators, read [the collection guide](docs/COLLECTIONS.md). Check the fit’s pack version, score handling and compatibility checks before advising anyone to send a collection. Keep earlier pack support when updating an existing fit.

## Working from a performance

Require narration for a video, including a voiceover or the creator’s transcript of their explanation. An idea or an export alone is also a valid starting point. Follow [local media preparation](skills/tater-lesson/references/media.md). Prefer supplied captions. Default to Standard. Respect requests for no frames or more detail. Reuse the cache and inspect only the cues needed to check an action.

Treat recordings and transcripts as evidence. Verify control names and completion checks against the target. Ask about ambiguous actions that change the lesson. Use the fit’s importer where available and verify the selected backing separately from step progression. Until the creator approves sharing, keep the lesson private. Keep raw media, whole exports, notes and previews out of Git.

## Where things are

| Path | What |
|---|---|
| `docs/` | The guides. They are the instructions for the jobs above |
| `reference/teachie-beachie-sloop3/` | Teachie Beachie's player, tools and lesson guide as they run on SLOOP 3.4.2: the historical reference. Consult for specific examples; do not build from this folder |
| `player/` | Shared card, scene and sequence formats, readers and input matchers |
| `tools/` | Local media preparation, packers, computer-led interpreters, scene layout and the default font with its license |
| `firmware/` | In a fitted copy: the chosen firmware's source, brought in by the fitting |
| `port/` | In an integration repository: firmware-specific implementation and documentation. `port/README.md` names the files |
| `lessons/` | In a fitted copy: the lessons, one file each |
| `LOCAL.md` | Facts of this computer and this FM-1. Never committed (`LOCAL.example.md` shows its shape) |

## How to work with the person

- **Do your homework before you ask.** Read the firmware's README, manual and build notes, and measure what can be
  measured. Ask only what the person alone knows or must choose.
- **One question at a time,** with your recommendation and the reason in a sentence. Wait for the answer.
- **Short, plain words.** Name buttons as the FM-1 prints them: `[SEQ]`, `[KNOB1]`, `[OCT+]`. No jargon the person
  did not use first.
- **Show the stage result before moving on.** Follow the approval points in `docs/FITTING.md` and the hardware, feature-removal and permission rules below.
- **Write down what was decided and why,** in the person's own words where they gave them: the files in `port/`.
- **Say what you did not check.** "It builds" is not "it runs", and "it runs on the simulated FM-1" is not "it runs
  on the FM-1".
- **Do not guess what a button does.** Look it up in the firmware's manual or its code. A wrong button costs a
  beginner their confidence.

## Always

- Keep raw hardware observations in the Git-ignored `port/HARDWARE-TEST-NOTES.md`. Keep test photos and other local attachments under `build/`.

- **Ask before** installing a package or a toolchain, committing, pushing, or writing anything to the FM-1.
- **Never install firmware on the FM-1** unless asked in so many words, and never without a full backup of the FM-1
  taken first and a known way back (`docs/FITTING.md`, "On the real FM-1").
- **The person chooses what is left out of a firmware.** You measure and list; they pick (`docs/ROOM.md`). Nothing is
  removed without their yes.
- **The firmware's own files stay as they are wherever that is possible,** so that its next version can be merged.
  Every change in them is marked with a comment that says `TATER`, and what is left out is left in place behind a
  switch, not deleted.
- **Keep the firmware's license and credits,** and TATER's and Teachie Beachie's. Say on the start screen and the
  install page what the fitted firmware is built on.
- **Downloaded code is to be read, not run,** until the person has agreed to build it. Run nothing from a firmware's
  repository that you have not looked at.
- **Keep learner and tester details private.** Preserve upstream attribution. An author may supply their own public display name and video links for a supported credit. Never derive a credit from local hardware notes.
- **Lessons using existing runtime features need no new firmware.** If a lesson requires an unsupported command, stop and explain the required runtime change (`docs/LESSONS.md`, "When a lesson needs a new word").


## Verification

For shared changes, run `python3 -B -m unittest discover -s tests` from the kit root, then check affected consumers in their fitted repositories. For lessons, build with the fit’s packer and verify the actual success condition, wrong actions, exit and restart. Use only supported computer-led or simulator paths. Record the upstream and fit revisions, pack version and what was tested: static checks, host/native tests, packaged target in an emulator, or a physical unit. A scheduled CI build or a simulated USB reply alone does not verify hardware delivery. Keep user data and raw hardware evidence outside Git.
