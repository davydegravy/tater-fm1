# TATER

**/ˈtuːtər/** — pronounced “tutor”

**T**utorial **A**uthoring **T**oolkit and **E**xecution **R**untime

*Spelled like a potato. Pronounced like a teacher.*

## What is TATER?

The M-VAVE FM-1 is a ridiculously fun little instrument. And thanks to a prolific community of firmware developers, it's also a ridiculously large number of different instruments.

The problem is figuring out how to play all of them.

TATER is an open-source framework that lets the FM-1 teach you how to use itself.

Instead of reading a manual or repeatedly pausing a YouTube video to figure out which button someone just pressed, you can take interactive lessons directly on your FM-1.

The screen explains what to do. Buttons light up. Knobs show you how far to turn them. The instrument waits for you to figure things out, gives you hints if you get stuck, and knows when you've got it right.

It can even play something and ask you to play it back.

You're making music the whole time. And when the lesson is over, you're already inside the instrument you've been learning. Keep playing.

## The taters

A tater is an existing FM-1 firmware with the TATER lesson player built in.

Install the firmware once, then add new lessons over USB whenever you like. Unplug your FM-1 and take your lessons wherever you go.

- [TATER for SLOOP 2.8.5](https://github.com/davydegravy/tater-sloop2)
- TATER for CoralFlower *(currently in development)*

The SLOOP repository is currently private and requires access.

Not seeing your favorite firmware? Grow your own tater.

## Make a lesson. Please.

I'd love to see people contribute tutorials, walkthroughs, and lessons on specific firmware features.

But I'm equally interested in vibe sessions. I really like watching people on YouTube make music on their FM-1s. It would be even better if I could have that same experience while twiddling knobs and pressing keys on my own FM-1. I think it would be pretty easy to convert YouTube videos into TATER lessons.

New users can learn a lot about a firmware and about making music simply by following along with a more experienced musician doing their thing.

You don't need to be a teacher or a programmer. TATER is designed to work with AI coding assistants like Claude Code and Codex to make creating and sharing lessons as easy as possible.

[Make a lesson](docs/LESSONS.md)

## Do you make YouTube videos?

You can make an interactive companion lesson for your videos and put an installation link right in the description.

Your viewers can watch you make something, then pick up their FM-1 and learn how to make it themselves.

Your lesson can include your name, credits and a link back to your original video.

## Bring TATER to another firmware

SLOOP and CoralFlower are just the beginning.

I'd love to see taters for JIANT, X0X, Clipper and all the other firmwares people are making for this little machine.

You don't have to wait for me to make one.

This repository is a reusable toolkit for adding interactive lessons to an FM-1 firmware. It includes the lesson player, authoring tools, testing tools, documentation and instructions for working with AI coding assistants.

Start with this repository as a template, point your coding assistant at the source code of the firmware you want to support, and work through the fitting process together.

The goal is to reuse as much of TATER as possible rather than reinventing the tutorial system for every firmware.

You'll need firmware source under a license that permits changes, room for the player, and storage space for lessons on the FM-1.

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
