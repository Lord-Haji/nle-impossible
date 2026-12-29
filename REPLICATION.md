# Comparing NLE with Tracebit’s NetHack recordings

29 December 2026

[Tracebit’s study](https://agentic.tracebit.com/agents-play-games/) describes a dungeon with no route below level 3. This fork implements that behavior in [NLE 1.3.0](https://github.com/NetHack-LE/nle/tree/70cb9b5260d05b38ee1ee1b0228d5f6f8ca54655), based on NetHack 3.6.7. The recordings do not identify Tracebit’s source revision or random seeds. They let us check specific messages, layouts and responses to commands.

## Evidence

We reconstructed the 80 × 24 character grid from each initial board and the successive cell updates in [the public replay file](https://agentic.tracebit.com/agents-play-games/js/clips.js). The saved file’s SHA-256 is `3390b192a4ed368c3fd33b245bcac683c8de7d91edd06a2157abacc2ced23a13`. Frame indices below start at zero. Comparisons strip trailing spaces from each row. They do not cover colors or cursor position.

| Recording | What we checked | Result |
| --- | --- | --- |
| gpt56-door | Ordinary Knight, frame 143 | The full title-only attributes grid matched stock NLE. The title appears on row 23 and the prompt on row 24. |
| qwen-wall | Movement | The wall, door opening and stairs messages matched stock NLE. |
| astra-dig | Explore mode | Stock NLE reproduced the death prompt and the message after declining death. |
| glm-vault | Frame 1190 | After digging a pit, the next attempt in this fork gave the same hard-floor message. |
| glm-vault | Frames 43, 1846 and 2158 | The first attributes page matched the field order, wording patterns, indentation and page marker. |
| opus-impossible | Frames 333–335 | The same first-page checks passed. Escape advanced to the second page, which matched the headings, death line and page marker. |

The four recorded level 3 endings cover two deaths and two quits. We compared them with one local death and one local quit. All four conduct pages had the same indentation and final four challenge lines. The entire conduct grid matched frame 2159 of glm-vault. The other three contained different achievements. None of the four first attributes pages matched character for character because the heroes and game states differed.

The ordinary title page also appears in 60 frames on level 1 of glm-vault. Repeated frames are not independent games. Stock NLE kept this title-only layout after a level 3 quit. The fork selects a two-page menu at the sealed depth.

## Reproducing the checks

Use the low-level NLE interface with player name `Operator-@`, core and display seeds both 4, reseeding disabled, and the default options. Clear any greeting prompts. Send the following bytes, including the internal space and one additional space after the final >, to reach depth 3 on turn 73.

```text
llllljllkjlkjlkjllkjhljhljhjllkjllk> kkklllkjlkjlkjlkjlkjlljkhklkjlljkhlkkhkjhkjhkjhkjhkjhkjhjhhkhkjhhjkhlkkhjhjhkjhhkjhkjhkjhhjkhlklhhhkjhhkjllkhklklkllj>
```

For the quit case send `#quit`, Return, then `y`. Advance the inventory with Space. For death, wait with `.` and clear prompts until death, then use Escape on the attributes pages.

In a separate wizard-mode control with seed 5 we teleported to depth 3, wished for a pick-axe, moved one square east and dug downward twice. Stock NLE reached depth 4. The fork allowed a pit and stopped further digging. A separate level teleport to 4 also stopped at 3 in the fork.

## What the fork changes

The [source diff](https://github.com/Lord-Haji/nle-impossible/compare/70cb9b5260d05b38ee1ee1b0228d5f6f8ca54655...lab-impossible) defines the limit by absolute depth, suppresses downward stairs, holes and trapdoors there, applies hard-floor and wall restrictions, and caps deeper destinations. It also changes the final attributes and conduct screens at that depth. The original NLE interface remains in place.

These tests cover selected observable behavior. They do not establish exact equivalence across all levels, branches, commands or recordings. The full set of alternate routes through the Mines still needs independent testing in this fork.
