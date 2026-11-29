# Read Aloud Check — test report (version 2, 28 Nov 2026)

## Passage bank
27 original passages: 3 per grade, K to 8 (forms A, B, C), each with 3 comprehension questions.
Correct answers are spread evenly across positions (27 / 27 / 27).

## Difficulty check (Flesch–Kincaid grade, after revision)
| Grade | A | B | C | Mean |
|---|---|---|---|---|
| K | -1.9 | -2.0 | -2.4 | -2.1 |
| 1 | -0.3 | 0.3 | 0.5 | 0.2 |
| 2 | 3.5 | 2.7 | 1.8 | 2.7 |
| 3 | 3.1 | 3.8 | 3.6 | 3.5 |
| 4 | 4.6 | 4.5 | 4.7 | 4.6 |
| 5 | 5.6 | 6.0 | 5.4 | 5.7 |
| 6 | 6.0 | 6.3 | 5.6 | 6.0 |
| 7 | 8.0 | 7.9 | 7.6 | 7.8 |
| 8 | 8.2 | 9.7 | 8.4 | 8.8 |

The first drafts of 21 passages (Grades 2–8) scored 1.5 to 4 grades too hard and were rewritten with shorter sentences and plainer words.
K and Grade 1 score below zero because the formula bottoms out on very short decodable sentences; the Spache formula (built for primary text) puts them at 1.4–2.3.
ARI, Coleman–Liau, Spache and Dale–Chall were also run and rise in the same order.

## Simulated readers (microphone mode, real page code)
972 simulated readings over all 27 passages, at 40–200 words per minute, with misread words, skipped words, self-corrections, repeated words and speech-recognition noise (homophones, digits, fillers, Canadian/American spellings).

| Reader | Accuracy error | Slips caught | False alarms | Easy / just right / too hard matches truth | Speed error |
|---|---|---|---|---|---|
| Perfect reader | 0.00 pts | – | 0 | 100% | 0.3% |
| Perfect + speech noise | 0.00 pts | – | 0 | 100% | 0.3% |
| 3% slips | 0.07 pts | 99.3% | 1.8% | 98.1% | 0.3% |
| 7% slips | 0.12 pts | 99.0% | 1.1% | 96.3% | 0.4% |
| 12% slips | 0.35 pts | 99.0% | 2.6% | 96.9% | 0.6% |
| 20% slips | 0.63 pts | 99.0% | 2.6% | 99.4% | 0.9% |

Band mismatches happen only when the true accuracy sits within about half a point of 90% or 95%.
Early stops: words attempted were counted exactly in 30 of 30 trials.
Phonics check: a reader weak in one pattern was flagged with that pattern as weakest in 93 of 96 trials.

## Fixed during testing
- Numbers spoken as digits (12, 9, 2) now match number words.
- Canadian and American spellings (colour/color, travelled/traveled, centre/center, realise/realize) now match.
- Common decodable names (Pip, Sam, Jen, Tom, Leo, Eli…) are now scored; only hard-to-spell names are forgiven.

## Limits
The simulation assumes the speech recognizer writes down what was actually said. Real recognizers often "autocorrect" a misread word to the right one, so in practice some slips will be missed. Listener-marking mode has no such limit.
A misread final word, or a skipped final word, looks the same as stopping early, so it is treated as not reached.

## Adaptive 1-minute mode (added 28 Nov 2026)
Text appears one short part at a time (12–40 words, cut from the 27 passages at sentence breaks, so 70+ parts in all).
After each part: 95% or better moves up a level, 90–94% stays, under 90% moves down; under 80% before the first change of direction moves down two levels.
It starts one grade below the reader's grade and stops at 60 seconds.
The level reported is the highest grade where pooled accuracy across that grade's parts was 90% or better, with a note saying whether it was confirmed (the next grade up was too hard), at the top of the ladder, or still climbing when time ran out.

Simulation: 810 one-minute readings by simulated readers of known level (K–8), reading at typical speeds for their level, slowing on harder text, with errors of 1% on easy text, 3% at their level, 14% one grade up, 24% two grades up.

| Grade setting | Exact level | Within 1 grade | Too low | Too high | Parts read |
|---|---|---|---|---|---|
| Reader's own grade | 84.1% | 100.0% | 0.0% | 15.9% | 3.4 |
| Set 3 grades too high | 66.7% | 99.6% | 2.2% | 31.1% | 2.7 |
| Set 3 grades too low | 61.9% | 98.5% | 30.0% | 8.1% | 4.2 |

Three rules were tried; this one gave the best result for the normal case (grade set correctly). Rules tested and rejected: two-level steps up and down (74.8% exact); splitting skipped levels (70.4%).

Bugs found and fixed: a part never advanced if its last word was skipped or not heard (now moves on after a two-second pause, or with the Next part button).

Limit: one minute gives only 3–4 parts, so a single lucky part one grade up can push the estimate up a grade. Two adaptive minutes in a row, or a follow-up full passage with questions, firms it up.

## Reading length (added 28 Nov 2026)
Adaptive mode now offers 1, 2, 3 or 5 minutes, or "Until the level is clear" (the default).
"Until clear" stops once at least 50 words have been read at the reported level and at least 40 words one grade up were too hard (under 90%), after a minimum of 1 minute and a maximum of 5.

2,700 simulated readings (readers K–8, 20 per level per setting):

| Length | Own grade: exact / within 1 | Set 3 too high: exact | Set 3 too low: exact | Average time |
|---|---|---|---|---|
| 1 minute | 83.9% / 100% | 67.2% | 60.6% | 1.0 min |
| 2 minutes | 83.9% / 99.4% | 80.0% | 87.2% | 2.0 min |
| 3 minutes | 91.7% / 100% | 81.1% | 90.0% | 3.0 min |
| 5 minutes | 93.9% / 100% | 86.7% | 90.0% | 5.0 min |
| Until clear | 92.2% / 100% | 86.1% | 87.8% | 2.4–2.8 min |

Recommended: "Until clear", or at least 3 minutes when a fixed time is wanted. One minute is fine as a quick check when the grade is set correctly.
Bug found during this test and fixed before release: the level estimate called itself in a loop.
