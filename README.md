# TATER for the FM-1

**TATER** stands for **Tutorial Authoring Toolkit and Execution Runtime**. It lets people write interactive music lessons that run on the M-VAVE FM-1 itself. A lesson can show a card over the instrument, light the next button, play a phrase, and wait for the learner to play it back.

## Where it stands

**TATER for SLOOP 2.8.5 is built and running on the FM-1.** The first course, **Learn How to Make a Song · 30 lessons (Teachie Beachie)**, goes from programming a drum beat to arranging and saving a song. Once the lessons are on the instrument, you can unplug USB and keep playing.

All 30 lessons reached their completion screens in the emulator, both with USB connected and unplugged. Physical FM-1 testing is underway. The [playthrough results](https://github.com/davydegravy/tater-sloop2/blob/main/port/COURSE-RESULTS.md) describe exactly what was checked. The kit and the SLOOP build are currently private, so their GitHub links require access.

| What you want to do | Where to start |
| --- | --- |
| Try the lessons on SLOOP 2.8.5 | Follow the [installer guide](https://github.com/davydegravy/tater-sloop2/blob/main/port/INSTALL-PAGE.md). On a fresh FM-1, install the fitted firmware, then send a lesson pack. |
| Create a SLOOP lesson | Follow [Write your first lesson](https://github.com/davydegravy/tater-sloop2/blob/main/port/CREATE-A-LESSON.md). Write one exercise or a whole course in Markdown, add optional author credits and YouTube links, and send it without reinstalling the firmware. |
| Bring TATER to a different firmware | Start with this kit and the [fitting guide](docs/FITTING.md). SLOOP 2.8.5 is the first working fit. Other firmware needs its own integration. |

## Inside the kit

The [player](player/) contains shared C code for reading course data, matching gestures and playing sequences. The [tools](tools/) read lesson files, lay out text and outlined controls with the bundled font, and encode course data. The [SLOOP 2.8.5 repository](https://github.com/davydegravy/tater-sloop2) adds SLOOP’s musical actions, screen and button handling, storage, build workflow, installer, and the 30 lesson sources.

To check the shared components on a computer, run this command from the repository root.

```sh
python3 -B -m unittest discover -s tests
```

## Fit TATER to another firmware

1. Use this repository as a GitHub template to make a copy for the new firmware.
2. Open the copy with a coding assistant and ask it to fit TATER to the firmware’s source repository. [AGENTS.md](AGENTS.md) and the [fitting guide](docs/FITTING.md) walk through the process, starting with an unchanged build.
3. Connect the player to that firmware’s screen, controls, sound and storage. Measure [flash space and memory](docs/ROOM.md) on the target and test a small lesson before writing a course.

You need firmware source under a license that permits changes, room for the player, and a place on the FM-1 to store lessons. The [kit status and remaining work](docs/BUILDING-TATER.md) explain which pieces you can reuse and which depend on your firmware.

## The guides

| Guide | What it covers |
| --- | --- |
| [Design](docs/DESIGN.md) | How the player, authoring tools and fitted firmware work together |
| [Fitting questions](docs/QUESTIONS.md) | What to establish about a new firmware before starting |
| [Firmware hooks](docs/HOOKS.md) | Display, controls, sound, storage and instrument state |
| [Writing lessons](docs/LESSONS.md) | The common lesson format and how each firmware defines its teaching vocabulary |

## License and credit

TATER grew out of [Teachie Beachie](https://github.com/davydegravy/teachie-beachie-fm1) on [SLOOP 3](https://github.com/isod89/sloop3-fm1). The [reference files](reference/README.md) preserve that original example. The first TATER build uses [SLOOP 2.8.5](https://github.com/isod89/sloop-fm1/tree/v2.8.5), built on [Felucca](https://github.com/hugelton/Felucca).

The project code is licensed under [GPL-3.0](LICENSE). The [bundled Google Sans lesson font](tools/assets/fonts/OFL.txt) has its own license. TATER is an independent project, unaffiliated with M-VAVE and the upstream firmware projects.
