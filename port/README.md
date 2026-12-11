# port/: the record of one fitting

Each firmware keeps its own teaching vocabulary and device integration in `port/`. Use the [verification guidance](../docs/BUILDING-TATER.md#implementation-and-verification) when describing what works.

For a new firmware, follow the [fitting guide](../docs/FITTING.md) and create the following files in your copy as you work.

| File | What it holds | Written in |
|---|---|---|
| `ANSWERS.md` | The person's answers to `docs/QUESTIONS.md`, in their words, with dates | Stage 0 onward |
| `ROOM.md` | The three rooms as measured, what could be left out, what the person chose, the rooms after | Stage 2 |
| `SEAMS.md` | Where the firmware came from and how its next version is merged; each hook, the file and line where it sits, and what the firmware does there | Stages 1 and 3 |
| `WORDS.md` | What this firmware's lessons can say: its supported steps, controls, dial readings, checks and setups, with a small example and known limits | From the first lesson |
| `CREATE-A-LESSON.md`, `INSTALL-PAGE.md` | Runnable author example, packer, prerequisites, sender, firmware compatibility, safe installation and what replacement resets. A CLI-only fit can supply a loading guide here. | From the first shareable lesson |
| `NOTES.md` | Engineering changes and reproducible emulator results | Always |

Keep the fit-specific runtime, transfer utilities and build or patch scripts identifiable beside these records. A fit can use several files. Put raw physical observations in ignored `port/HARDWARE-TEST-NOTES.md` and captures under ignored `build/`. Publish reproducible checks and their limits separately.

`WORDS.md` is the file a lesson maker's assistant reads first. Keep it true: a word in it that the firmware does not
have costs a lesson maker an afternoon.
