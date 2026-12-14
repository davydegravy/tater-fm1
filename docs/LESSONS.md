# Writing lessons

Open the TATER repository for the firmware you want to teach in Codex, Claude Code or another coding assistant. Tell it what you want someone to be able to play. A tutorial, a walkthrough, a musical exercise or a vibe session can be a single lesson. You can also [write the steps yourself](#a-lesson-file).

## Make a lesson from a video

Record yourself making music on your FM-1 and talk through what you’re doing. Give your assistant the local video and, if the firmware supports it, an export of your music. You can start with a request like this.

> I made this groove on my FM-1. Here’s the video and my song export. Let the learner hear the finished groove, then guide them through making the beat. Keep my sounds and give them a chance to play along with the bass. Show me the lesson screens and tell me what you tested before we put it on my FM-1.

The assistant uses your narration to work out **how you played** and the export to check **what you made**. It writes editable steps, checks them against your firmware’s controls and builds a lesson pack. The FM-1 runs the lesson without needing the video.

### What to record

- **Talk through the actions.** A video needs narration. No script is necessary. Name the page, the button or knob and any value that matters. You can add a voiceover to an existing jam.
- **Let us hear the change.** Explain a musical decision in your own words, then let the groove play for a few bars. Keep your voice clear above the music.
- **Keep the screen and controls in view** if you’d like the assistant to check them. A steady shot helps it read small numbers.
- **Export the version you want to teach.** Follow your firmware’s export instructions. Say whether you want the current edit or something you saved earlier. One export is usually enough. Another can help if you changed a sound or pattern halfway through and want to teach both versions.

No recording? Describe the idea or start with an export alone. If you only have a music video without narration, you can still make a lesson from the music and your description of the technique.

### How much video to review

If you have captions of your narration, give the assistant the file along with the video. Downloaded SRT, VTT or SBV captions and copied transcripts with timestamps work. Otherwise the assistant can transcribe locally with FFmpeg and whisper.cpp. You don’t need to upload anything to YouTube or pay for a transcription service. Your coding assistant may send the excerpts it reviews to its model provider. Choose what you’re comfortable sharing.

| Say this | What the assistant checks |
| --- | --- |
| “Skip the frames.” | **Off** uses your words, any exported music and the firmware’s instructions. |
| “Make a lesson from this video.” | **Standard** starts with one image at each important moment it selects from the transcript. |
| “Look closely at how I change the sound.” | **Detailed** checks up to three images per selected moment and can crop to the display or controls. |

An untimed transcript works for text alone. Frame review needs timestamps. The assistant should ask about a gesture it can’t verify. A finished pattern can tell you where the notes landed, but it can’t tell you which buttons the musician pressed along the way.

### Review your lesson

Ask to see the screens and hear a preview if your firmware’s tools support one. Tell the assistant what to change in your own words. For example, “Keep the drums playing. Let me try the bass part twice before you show me the answer.” It can reuse the transcript and pictures when revising.

Your firmware’s authoring guide describes which sounds and patterns can travel with a lesson. Ask what the learner will hear, what they’ll play themselves and whether loading the music replaces any of their work. If there’s no music importer, the assistant can still guide the learner through the supported actions.

If the assistant needs directions, point it to the [lesson workflow](../skills/tater-lesson/SKILL.md) and its [media instructions](../skills/tater-lesson/references/media.md). In the fitted repository, look for `port/CREATE-A-LESSON.md`, `port/WORDS.md` and, where supplied, `port/AUTHORING.md`. This shared kit alone can’t build a playable pack for a particular firmware.

## A lesson file

Save this as `01-one-key.md`. This three-step example uses ordinary card and key-tap instructions.

```markdown
# Lesson 1: Play one key

## Steps

1. **Card:** Play one key.
   - **OCT+:** Start
2. **Card:** Tap [5], the fifth white key.
   - **Do:** tap C4
3. **Card:** You played the fifth key.
   - **OCT+:** Done
```

Start with `# Lesson 1: Title`, a `## Steps` heading and consecutively numbered steps. A full card can introduce an idea or provide instructions. A strip leaves the instrument visible while the learner acts. In display text, put a printed control in brackets, such as `[5]`, `[BLACK 2]` or `[KNOB2]`. Separate lines with ` / ` and paragraphs with ` // `. Keep steps short and let the fit’s packer check the actual font width, wrapping and space for choices.

A **Do** names an action. **Until** can require a result the instrument can observe. A lesson about turning a knob might check the displayed value. A lesson about playing a chord might wait for the right notes and for the learner to release the key. The firmware integration defines which conditions are accepted and whether they supplement or replace the gesture. Metadata and author notes outside Steps are separate from screen text.

If supported, use `Strip`, `Strip top` or `Strip corner` to leave part of the instrument’s screen visible. Other optional features include `Setup`, `Wait`, `Big`, `Reply`, `Play` and `Echo`, branching answers, quizzes, hints and demonstrations. Follow the target's supported lesson commands for phrases, music resources, gestures and checks. A setup can load accompaniment and leave a part open for the learner. Explain any setup that can overwrite the current song or saved sections. Use the target’s documented credit mechanism if an author name or video should appear on the FM-1. A link in an author note alone does not create a device card.

## Pack, test and install

To check the example offline with the kit’s basic card packer, run these commands from the kit root. `demo` identifies a local fixture. Do not send that file to an instrument.

```sh
mkdir -p build
python3 -B tools/tater_pack.py --fit demo build/one-key.tater 01-one-key.md
```

For a playable pack, use the matching firmware’s `port/CREATE-A-LESSON.md`: pass the numbered Markdown source to its packer, using the output extension and any assets it specifies. For multiple lessons, first confirm the fit supports a course and use the required sequence of lesson numbers. A shared packing check cannot validate a target’s musical vocabulary or its wire format.

If the firmware supports [collections](COLLECTIONS.md#for-lesson-authors), you can submit a lesson with its own music and credits. Check that it still works when selected alone or after another creator’s lesson.

1. Pack locally. Review the rendered prompts on the target display or emulator, including held controls and space for answers. Check that the visible part of the native screen shows what the learner needs.
2. Play the lesson from the pack. Try a wrong input, then the correct one. Check that it advances, releases sounding notes, finishes, and exits to normal play. Where the fit also supports a computer-led player, exercise that path as well.
3. With the owner’s permission, install matching fitted firmware if needed, following its backup and recovery instructions. With that firmware running normally, send the pack using its sender. Firmware installation and pack transfer are separate operations. Check whether sending a single lesson replaces the entire active pack and resets saved progress. Keep the previous pack if you want to restore its lessons. An interrupted replacement may require resending the whole pack.
4. Test the lesson on the instrument with the owner’s approval and report what was actually tested. Keep raw observations in ignored `port/HARDWARE-TEST-NOTES.md` and attachments under `build/`.

## Share a lesson

Keep an editable copy outside the temporary build folder. Share the numbered source, the music the lesson needs, the compatible pack, a title and a short description. Add the author’s chosen credit, any public video or channel links the fit supports, and attribution for music and sounds. Record the firmware version, which checks passed and what still needs a real FM-1. A single lesson can stand on its own or join a [collection](COLLECTIONS.md#for-lesson-authors).

Review what the pack actually includes. A saved project can contain muted tracks or sounds the listener never hears. Leave out unrelated music, backups, raw recordings, transcripts and private review files. Get the creator’s approval before sharing anything.

## What makes a lesson good

These are practical suggestions for making lessons easy to follow, not rules about what a lesson must teach. A guided jam can be as useful as a structured tutorial.

- **Keep instructions short and clear.** Use natural sentences and the control labels shown on the firmware. Keep each prompt focused on what the learner needs to do next.
- **Name a button as the FM-1 prints it.** Count keys from the left: `[5]` is the fifth white key, `[BLACK 2]` the
  second black key.
- **Make actions and hints specific.** Name the controls and targets clearly so the learner does not need to remember an earlier prompt.
- **Guide knob adjustments.** Give the direction when a particular movement matters; for value-based steps, make the target value clear.
- **A strip never covers what it points at.** When a strip names something on the screen, look at the picture: put
  the strip at the top if the thing is at the bottom.
- **Use a result check when the result is the lesson.** If the learner is practicing a particular gesture, say so and use a check that requires it.
- **Make the change one that can be heard.** One click of a knob often changes nothing anyone can hear.
- **Use music as part of the lesson.** A lesson may guide someone through recreating a jam, provide accompaniment, or leave parts open for experimentation. When an exercise is about making a particular part, give the learner the opportunity to make it.
- **Follow the firmware's own way** of doing a thing first; where it has several, the easiest one for the learner.
- Keep learner and tester details out of lesson sources. Use only the author’s chosen public details in optional credits.

## When a lesson needs a new word

Each firmware integration has a set of supported lesson commands, including its available state checks and setup operations.

If a step needs a check or a setup that is not in `port/WORDS.md`, do not invent it in the lesson. First look for an existing supported dial, page, movement or musical check in that fit’s vocabulary. If there is none, stop and tell
the person: adding an unsupported command can require a runtime change ([firmware hooks](HOOKS.md), level 3), additional memory, and a compatible firmware update. The packed lesson and the firmware must match.

## As a tutor

For coding assistants helping a learner: do not assume you can see their screen. Ask which lesson and step they are on, find
it in the lesson's file, and read its notes first. Say what the lesson says, then explain it another way if that did
not land. Do not do the step for them unless they ask: some fits offer a hint or demonstration on the instrument. When an
explanation works, offer to put it in the lesson as a hint, so the next learner has it with no assistant.
