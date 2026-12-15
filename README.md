# TATER

**T**utorial **A**uthoring **T**oolkit and **E**xecution **R**untime

## What is TATER?

TATER is an open-source framework for creating, sharing, and taking interactive music lessons directly on the M-VAVE FM-1. It provides a lesson player that can be integrated into different firmwares and a set of tools that make it easy for anyone to create and distribute lessons.

The FM-1 is a ridiculously fun little instrument. And thanks to a prolific community of firmware developers, it's also a ridiculously large number of different instruments.

The problem is figuring out how to play all of them.

TATER lessons run within the firmware itself, on the FM-1. Lessons can display instructions alongside the firmware's interface, light up buttons and keys, guide knob adjustments, and provide feedback based on what you're doing. TATER knows when you've pressed a button, adjusted a knob, or successfully completed a step.

On supported firmwares, lesson creators can include music they've made as part of a lesson. You could start with someone else's beat or a partially finished song, learn how it was put together, jam along with it, or add your own parts.

When the lesson is over, you can keep playing, experiment with what you've learned, and make something of your own.

## The taters

A tater is an existing FM-1 firmware with the TATER lesson player built in.

Install the firmware once, then add compatible lessons over USB without reflashing. A lesson that requires new runtime features may need a firmware update. Unplug your FM-1 and take your lessons wherever you go.

- [TATER for SLOOP 2.8.5](https://github.com/davydegravy/tater-sloop2)
- TATER for CoralFlower *(currently in development)*

The SLOOP repository is currently private and requires access.

Not seeing your favorite firmware? Grow your own tater.

## Make a lesson. Please.

I'd love to see people contribute tutorials, walkthroughs, and lessons on specific firmware features.

But I'm equally interested in vibe sessions. I really like watching people on YouTube make music on their FM-1s. It would be even better if I could have that same experience while twiddling knobs and pressing keys on my own FM-1.

New users can learn a lot about a firmware and about making music simply by following along with a more experienced musician doing their thing.

You don't need to be a teacher or a programmer. TATER is designed to work with AI coding assistants like Claude Code and Codex to make creating and sharing lessons as easy as possible.

[Make a lesson](docs/LESSONS.md)

## Turn a video into an interactive lesson

Making a TATER lesson can be as simple as recording a quick video and exporting your music.

1. Make some music on your FM-1 and record a video, talking through what you're doing.
2. Export your music from your FM-1.
3. Give both files to Claude Code or Codex and ask it to create a TATER lesson.

Using TATER's authoring tools, your coding assistant can transcribe your narration, analyze the video, incorporate your music, write the lesson, add hints and test it in an emulator.

You can then try the lesson on your FM-1, ask your assistant to make any changes, and share it with others.

You don't need to prepare a script, make a formal tutorial or know how to program. Just make music and talk through what you're doing.

You don't even need to upload your video to YouTube. TATER includes tools for transcribing and processing videos locally.

This workflow has been tested with TATER for SLOOP 2.8.5. Support depends on the firmware integration. The video-authoring tools are available on the `feature/lesson-authoring` branch. [Make a lesson from a video](https://github.com/davydegravy/tater-fm1/blob/feature/lesson-authoring/docs/LESSONS.md#make-a-lesson-from-a-video).

## Do you make YouTube videos?

You can make an interactive companion lesson for your videos and put an installation link right in the description.

Your viewers can watch you make something, then pick up their FM-1 and learn how to make it themselves.

On supported firmwares, your lesson can include your name, credits and a link back to your original video.

## Bring TATER to another firmware

SLOOP and CoralFlower are just the beginning.

I'd love to see taters for JIANT, X0X, Clipper and all the other firmwares people are making for this little machine.

You don't have to wait for me to make one.

This repository is a reusable toolkit for adding interactive lessons to an FM-1 firmware. It includes the lesson player, authoring tools, testing tools, documentation and instructions for working with AI coding assistants.

Start with this repository as a template, point your coding assistant at the source code of the firmware you want to support, and work through the fitting process together.

The goal is to reuse as much of TATER as possible rather than reinventing the tutorial system for every firmware.

You'll need firmware source under a license that permits changes, room for the player, and storage space for lessons on the FM-1.

### How much effort does it take to port TATER?

With the help of an AI coding assistant, porting TATER to a new firmware can be surprisingly approachable.

For example, our CoralFlower port went from an untouched copy of the firmware to its first working interactive lesson in the emulator in about two hours. Over the next few days, we expanded support to include the synthesizer, effects, sequencer, recording, backing music and lesson collections, and tested the result on a physical FM-1.

Much of the work involves teaching TATER how the new firmware works, what its controls do and how to recognize when a learner has accomplished something. The shared toolkit already provides much of the underlying infrastructure.

Every firmware is different, but a good way to start is with one simple musical lesson and build from there.

[Get started](docs/FITTING.md)

## Under the potato

For those interested in how it all works:

- [Design and architecture](docs/DESIGN.md)
- [Building TATER](docs/BUILDING-TATER.md)
- [Writing lessons](docs/LESSONS.md)
- [Fitting TATER to a firmware](docs/FITTING.md)
- [Firmware hooks](docs/HOOKS.md)
- [Hardware and memory constraints](docs/ROOM.md)
- [Fitting questions](docs/QUESTIONS.md)
- [Instructions for AI coding assistants](AGENTS.md)
- [Reference implementation](reference/README.md)

The [player](player/) reads lesson data, recognizes the learner's actions, and plays musical sequences. The [tools](tools/) turn Markdown lessons into packs and lay out text and outlined controls for the FM-1 display.

To check the shared components on a computer, run this command from the repository root:

```sh
python3 -B -m unittest discover -s tests
```

## License and credit

TATER is free and open-source software, licensed under [GPL-3.0](LICENSE). The bundled [Google Sans lesson font](tools/assets/fonts/OFL.txt) has its own license.

TATER grew out of [Teachie Beachie](https://github.com/davydegravy/teachie-beachie-fm1) on [SLOOP 3](https://github.com/isod89/sloop3-fm1) and would not exist without the fantastic work of the FM-1 firmware development community. TATER for SLOOP 2.8.5 builds on [SLOOP 2.8.5](https://github.com/isod89/sloop-fm1/tree/v2.8.5) and [Felucca](https://github.com/hugelton/Felucca).

TATER is an independent project, unaffiliated with M-VAVE or the upstream firmware projects.

Long live the potato.
