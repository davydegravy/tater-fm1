# Writing lessons

You can make a TATER lesson without writing firmware code. Start with the repository for the firmware you want to teach. If you use Claude Code, Codex or another coding assistant, open that repository and ask it to help you make a lesson. Its authoring instructions and `port/WORDS.md` describe what the firmware supports.

A lesson can be a tutorial, a quick walkthrough, a musical exercise or a vibe session that lets someone follow along while you make music. You can use your own music, patterns, sounds or an existing video as the starting point. You don't need to make a course or explain every feature of the instrument.

For example, you could ask your coding assistant:

> Help me turn this jam into a TATER lesson so someone can recreate it on their FM-1. Use this firmware's lesson format and check the steps against the actual controls.

You can also write lessons directly in Markdown. Use the target integration's authoring and installation guides to package and send them. You can publish a single lesson, or group several into a course where supported. Lessons that use existing runtime features do not need a firmware update.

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
3. Install matching fitted firmware if needed, using its own installation and backup instructions. With that firmware running normally, send the pack using its sender. Firmware installation and pack transfer are separate operations. Check whether sending a single lesson replaces the entire active pack and resets saved progress. Keep the previous pack if you want to restore its lessons. An interrupted replacement may require resending the whole pack.
4. With the owner’s approval, try on hardware and report what was actually tested. Keep raw observations in ignored `port/HARDWARE-TEST-NOTES.md` and attachments under `build/`.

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
