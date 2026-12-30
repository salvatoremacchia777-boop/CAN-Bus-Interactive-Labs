# CAN Bus Interactive Labs

**[Open the course](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/)**

Five interactive modules on CAN bus. Each one starts with a job to sign off, then gives you the theory, a simulated bench and faults to find. Free, and it runs in the browser.

## Lesson plans

| Module | The question | Labs | Plan |
|---|---|---|---|
| **[01 The bus as a circuit](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/01-bus-as-a-circuit/)** | Is the wiring healthy? | What the ohmmeter can and can’t tell you; Watching a 0 let go; Can the farthest module answer in time?; Choosing with a datasheet | [Plan](lesson-plans/01-bus-as-a-circuit.md) |
| **[02 What a message says](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/02-messages/)** | Which lines in the supplier’s file are wrong? | Build a message, bit by bit; Damage it and see who notices; Check the supplier’s file against the gauges; Read a DBC file by hand | [Plan](lesson-plans/02-messages.md) |
| **[03 Who goes first](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/03-timing/)** | Will the new messages make the brakes late? | Three modules start at the same moment; Fill the bus and watch the line form; Calculate the worst case, then try to beat it; Read the paper that found the mistake | [Plan](lesson-plans/03-timing.md) |
| **[04 When it goes wrong](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/04-errors/)** | How should a silent module restart? | One bad bit, three witnesses; How bad is bad enough?; Choose how it comes back; Read the chip | [Plan](lesson-plans/04-errors.md) |
| **[05 From sensor to hand-off](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/05-test-cell/)** | Could someone else program it from your sheet? | Get 5 volts into a 3 volt chip; Set the limit so the peak stays below it; Design the message; Write the sheet someone else builds from | [Plan](lesson-plans/05-test-cell.md) |

Every module opens with an illustrated lesson: ten short stops, each in plain language and in technical terms, with a technician’s, a designer’s and an engineer’s view. Along the way you answer from memory, sketch what you saw, and leave yourself notes. Whatever you miss comes back later. Every module also has a pre-check, a pencil problem you label and solve one step at a time, work orders, a wrap-up check, optional MATLAB and Simulink builds, and a lab report you can save.

## Ten-day plan

| Day | Do | About |
|---|---|---|
| 1 | 01: reading, pre-check, lesson, words, Your turn, Labs 1 and 2 | 2.5 h |
| 2 | 01: Labs 3 and 4, work orders, wrap-up, report | 2.5 h |
| 3 | 02: reading, lesson, Your turn, Labs 1 and 2 | 2.5 h |
| 4 | 02: Labs 3 and 4, work orders, wrap-up, report. Retake the 01 wrap-up from memory | 2.5 h |
| 5 | 03: reading, lesson, Your turn, Labs 1 and 2 | 2.5 h |
| 6 | 03: Labs 3 and 4, work orders, wrap-up, report | 2.5 h |
| 7 | 04: reading, lesson, Your turn, Labs 1 and 2. Retake the 02 wrap-up from memory | 2.5 h |
| 8 | 04: Labs 3 and 4, work orders, wrap-up, report | 2.5 h |
| 9 | 05: reading, lesson, Your turn, Labs 1 to 3 | 3 h |
| 10 | 05: hand-off sheet, work orders, wrap-up, report | 3 h |

About 26 hours. Times are estimates and leave out the MATLAB and Simulink builds.

## Sources

[All sources, with PDFs where the publisher allows it](sources/README.md). Every rule and limit in the modules cites its source and page.

## What has been checked

- Key numbers were computed twice, by separate programs.
- No other engineer has reviewed the modules, and nothing has been compared with a real CAN bus.
- The trucks, messages and work requests are made up. On a real vehicle, follow its service manual.

## Feedback wanted

**[Fill in the three-minute form](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/feedback.html)**

Your answers are private. We use them to improve this course and to build better ones after it. If you work with CAN for a living, corrections are especially useful.

Rather say it in public? [Open an issue](https://github.com/salvatoremacchia777-boop/CAN-Bus-Interactive-Labs/issues/new) for anything broken or a complaint you want on the record.

## Saving your work

Answers are stored only in your browser. Use **Save record** in "My report" to keep a copy.

Lessons and simulations were built with Claude (AI).
