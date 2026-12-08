# TATER for the FM-1

**TATER** is the Tutorial Authoring Toolkit and Execution Runtime: lessons that run on the M-VAVE FM-1 itself, over
whatever firmware you choose.

TATER is **not a firmware**. It is a kit that you copy, and then you and an AI assistant (Codex, Claude Code or
another) use it to:

1. **Fit the lesson player to an FM-1 firmware** you choose, so that firmware can show lesson cards over its own
   screens, light the buttons to press, and notice what the learner does.
2. **Write lessons for it,** in plain text files, and send them to the FM-1 over USB.

It comes out of [Teachie Beachie](https://github.com/davydegravy/teachie-beachie-fm1), thirty lessons on SLOOP 3.
Everything a Teachie Beachie lesson can do is what TATER is to offer on any firmware: cards, strips, framed button
names that fill while held, knob frames that fill as the knob is turned, lights, hints, "show me", quizzes, play and
echo, lessons loaded with no reflash.

## Where it stands

The first fit plays “Hello,” the opening Teachie Beachie lesson, on the SLOOP 2.8.5 emulator. It loads a
four-track song, waits for four bars of actual playback, plays melodies and listens for the learner to echo
them. The same lesson runs disconnected or with the computer leading. The first fit also includes the original
five-step control test and the box-4 piano-roll exercise from lesson 8. Its knob frame follows the number
SLOOP shows under NOTE. The remaining course lessons and the first physical trial are pending.
[Piano-roll test](https://github.com/davydegravy/tater-sloop2/blob/dial/note-check/port/NOTE-DIAL-RESULTS.md) ·
[Screens, song and tests](https://github.com/davydegravy/tater-sloop2/blob/hello/lesson-one/port/HELLO-RESULTS.md) ·
[Kit work list](docs/BUILDING-TATER.md)

## How to use it

1. Copy this repository (on GitHub: "Use this template", or fork it). One copy per firmware.
2. Open your copy with an AI coding assistant and say: **"Fit TATER to this firmware: <its repository>."**
3. The assistant reads [AGENTS.md](AGENTS.md), asks you a short series of questions, one at a time, and then does the
   work in stages, showing you each stage before the next.
4. When the firmware is fitted, say: **"Let's write a lesson."**

You do not need to program. You do need an FM-1, a USB data cable, and an assistant that can run commands.

## What a firmware needs

- **Its source code,** under a license that allows changing it (the FM-1 firmwares built on Felucca are GPL-3.0).
  TATER cannot be put under a firmware that comes only as a package.
- **Room.** The player needs about 9 KB of the firmware's code space and under 1 KB of memory. Most firmwares are
  nearly full, so something may have to be left out. You choose what: [docs/ROOM.md](docs/ROOM.md).
- **A place to keep lessons** on the FM-1, such as a sample slot, so that lessons can be sent without installing the
  firmware again.

## The guides

| File | For |
|---|---|
| [AGENTS.md](AGENTS.md) | The assistant's start: what to read, the order of work, the rules |
| [docs/DESIGN.md](docs/DESIGN.md) | What TATER is made of, and the decisions behind it |
| [docs/QUESTIONS.md](docs/QUESTIONS.md) | The questions the assistant asks you |
| [docs/FITTING.md](docs/FITTING.md) | Fitting TATER to a firmware, stage by stage |
| [docs/ROOM.md](docs/ROOM.md) | Making room: how you are asked what to leave out |
| [docs/HOOKS.md](docs/HOOKS.md) | What the player needs from a firmware, and the rule for knobs |
| [docs/LESSONS.md](docs/LESSONS.md) | Writing lessons |
| [docs/BUILDING-TATER.md](docs/BUILDING-TATER.md) | What is still to be built in TATER itself |

## License and credit

GPL-3.0 (see `LICENSE`), the license of the firmwares it is built into. The player and tools in `reference/` are
Teachie Beachie's, which is built on **SLOOP 3** by the SLOOP project
([isod89/sloop3-fm1](https://github.com/isod89/sloop3-fm1)), itself in the family of
[Felucca](https://github.com/hugelton/Felucca). A firmware fitted with TATER keeps its own license and its own
credits, and adds this one. TATER is unofficial: it is not made, endorsed or supported by M-VAVE or by the makers of
the firmwares it is fitted to.
