# port/: firmware integration records

Each firmware integration keeps its supported lesson commands and device-specific implementation records in `port/`. Use the [verification guidance](../docs/BUILDING-TATER.md#implementation-and-verification) when describing what works.

For a new firmware, follow the [fitting guide](../docs/FITTING.md) and create the following files in your copy as you work.

| File | What it holds | Written in |
|---|---|---|
| `ANSWERS.md` | The person's answers to `docs/QUESTIONS.md`, in their words, with dates | Stage 0 onward |
| `ROOM.md` | Application flash, RAM and lesson storage measurements, proposed feature removals, approved changes and final resource usage | Stage 2 |
| `SEAMS.md` | Where the firmware came from and how its next version is merged; each hook, the file and line where it sits, and what the firmware does there | Stages 1 and 3 |
| `WORDS.md` | Supported lesson commands: steps, controls, parameter readings, checks and setup operations, with a small example and known limits | From the first lesson |
| `CREATE-A-LESSON.md`, `INSTALL-PAGE.md` | Runnable author example, packer, prerequisites, sender, firmware compatibility, safe installation and what replacement resets. A CLI-only fit can supply a loading guide here. | From the first shareable lesson |
| `AUTHORING.md` | How to [turn a performance into a lesson](../docs/FITTING.md#enable-assisted-lesson-authoring), including what the fit can import, examples and checks for the musical result | When offering assisted authoring |
| `NOTES.md` | Engineering changes and reproducible emulator results | Always |

Keep the fit-specific runtime, transfer utilities and build or patch scripts identifiable beside these records. A fit can use several files. Put raw physical observations in ignored `port/HARDWARE-TEST-NOTES.md` and captures under ignored `build/`. Publish reproducible checks and their limits separately.

Keep `WORDS.md` accurate and aligned with the actual runtime. Lesson authors and their coding assistants rely on it to identify supported features.
