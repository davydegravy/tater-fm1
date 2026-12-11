# What TATER is

TATER is a kit for putting lessons on an M-VAVE FM-1, over a firmware someone else wrote. It is not a firmware, and
there is no "TATER firmware" to install. A person copies this repository, and with an AI assistant fits the kit to
the firmware they chose. What they install on their FM-1 is that firmware, with the lesson player built in.

The kit supplies reusable components. Each fitted firmware chooses the components and lesson features it supports. See [Building TATER](BUILDING-TATER.md#implementation-and-verification) for the boundary between shared code and a tested fit and the [historical reference](../reference/README.md) for the original implementation.

## The parts

| Part | In the shared kit | In the fitted repository |
| --- | --- | --- |
| Player | [C readers and input helpers](../player/) validate records and scenes, match gestures and interpret sequence data. | The runtime owns the lesson lifecycle, rendering, panel routing, observations of musical state, audio and persistent storage. |
| Lesson source | [Python tools](../tools/) read numbered Markdown steps, lay out text and controls, and encode course data. | The packer defines accepted words, checks and resources and writes the wire format the device accepts. |
| Teaching and verification | The kit includes host-side gesture and sequence interpreters and [tests](../tests/) for the shared formats. | Computer-led lessons, simulated panel actions, display captures, and the means of sending lessons depend on the fit. |

## A fitted copy

One repository per fitted firmware. It holds the pinned source under `firmware/`, integration and build records under `port/`, and at least one test lesson under `lessons/`. A contributor can stop with a working small lesson and document enough for others to create more. The [port inventory](../port/README.md) explains what to record.

The firmware and the lesson pack are separate. The sender verifies the intended fit before writing. The runtime checks the pack before making it available. New words that need new runtime behavior require a matched firmware update. Changing supported lesson text and steps needs only a new pack.

## Three levels

These are groups of integration work for planning. A fit can implement just the capabilities its lesson needs.

1. **Show and notice.** Display a prompt, guide a physical control, handle the press and release, and advance. Choose what reaches the instrument so playable keys sound and lesson choices stay separate.
2. **Read the dials.** Bind the page and controls actually used. A value-based step can check the displayed result. A counted turn checks direction and progress. The [hook guide](HOOKS.md#the-rule-for-knobs) explains which approaches the current fits use.
3. **Read the music.** Add only the checks and setups the lesson needs. Examples include recognizing a chord as it sounds, opening a page, loading a score or clearing a track. Each fit documents the side effects on the learner’s music.

## What is the same on every FM-1 firmware, and what is not

The physical controls are shared: fourteen panel buttons, sixteen white and eleven black keys, four numbered knobs, SELECT, ALGORITHM and PRESETS. MASTER is a separate volume control. Printed labels can be shared in lessons, but input IDs, active pages, the effects of a knob turn, lighting policy and safe flash regions must be established on the chosen firmware. A learner can use a coding assistant or edit the Markdown directly.

## The font

The [bundled font](../tools/assets/fonts/) contains two sizes of Google Sans. The reusable packers use its metrics to lay out lesson screens and include font data with the lesson. The fit draws those screens. Font metrics and control outlines must agree between the packer and the renderer, including for a held button or a partially filled knob. Native instrument pages and the startup screen have their own rendering and may use different lettering. A web installer may have its own font assets. Keep the font license and trademark notice with redistributed assets.

## The limits

A fit needs firmware source that can be built and modified, space for the application, enough RAM in the right pools, and persistent storage that can be written without damaging user data. Updaters and factory reset code can touch areas outside the application. [Measure each region](ROOM.md) on the target and validate it against the stock flash layout. The person chooses any feature cuts.

The repository for each fit records its upstream revision, toolchain and tests. Recheck the affected lesson behavior and compatibility when updating upstream. A successful emulator run cannot establish physical sound, panel timing or flash reliability.
