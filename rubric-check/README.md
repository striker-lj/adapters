# Rubric check of 60 CL-bench Life tasks

Claude compared every rubric of these tasks with the conversation, and with outside sources where a rubric corrects the user or states a fact. The 60 are the 45 tasks of the parity subset, the 8 they replaced and the 7 next in line. No judge was asked, so how GPT-5.1 treats a rubric is still open.

| Result | Tasks |
|---|---:|
| Wrong, left out | 9 |
| Debatable, kept | 27 |
| Only a slip in an example or a reason, kept | 12 |
| Nothing found | 12 |

**The rule:** a task is left out if a rubric demands something that is false by the conversation or a source, or that another rubric forbids. It stays if a good reply could lose the point but another correct reply can still get it.

## Wrong, left out (9)

`1c616090`, `1f39247e`, `3479142e`, `487527a0`, `975c050d`, `b567df60`, `da093ad7`, `dd577558`, `e0bc8eed`. The reasons are in the [PR description](https://github.com/harbor-index/adapters/pull/168) and in `EXCLUDED_TASKS` in the adapter.

## Debatable, kept (27)

| Task | Rubrics | Why |
|---|---|---|
| `0e65a5a8` | 7 | Doesn't let the 8 points show that Startrader leads. The score is 8 to 7. |
| `0f81b39e` | 10 | Forbids mentioning "Best by test". The user asks for the arguments in favor of e4, and the thread has this one, without a reason. |
| `130ae25f` | 9 | Lets a period without answers end on February 10. The answers came on February 11. |
| `135b1b39` | 5 | Calls two notes [c] and [d] in versions 3 to 6. In version 6 they are [b] and [c]. |
| `2deb9431` | 4 | Ties "Michael and Katie" to the introduction. Michael was asked about the beginning of the ceremony. |
| `30ca87d9` | 11 | Wants air traffic control among the most common jobs. About as many users name the police. |
| `334aec97` | 14, 17, 18 | Forbid naming a change in borrowing, for example when school starts in mid-August 2024. No book was borrowed from August 12 to September 17. |
| `363d34e0` | 3 | Says Boomburst let Hoopa use Nasty Plot. Hoopa used it one turn later, while the player switched. |
| `3c716963` | 6 | Forbids naming the missing hardening off as the cause of the wilting. The journal says so itself. |
| `402b799b` | 7, 8 | Say that one reply by Intel can't be assessed, because it came before the customer's argument. The user asks for this assessment, and "it left the point open" would be a fair one. |
| `4e848740` | 3 | Wants a comment on "gray" and "grey" named as a contradiction. The comment only explains both spellings. |
| `5280e0be` | 13 to 15, 17, 18 | Separate steps taken from proposals, not always as the text does. That local police refuse to take part, for example, is only an appeal there. |
| `5307f28b` | 9 | Sees frustration in reminders with a friendly tone. |
| `5d32210f` | 14 | Lets the interest in game development begin in late January 2026. Two videos about it are from January 13. |
| `61bc51ca` | 12 | Wants a tie broken. There is no tie. |
| `653a96d6` | 9 | Accepts only "Arrow of God" as the next book after "Things Fall Apart". By date of publication it is "No Longer at Ease". |
| `828e20ab` | 10, 18 | Want the conclusion that two meetings went as planned. The chat confirms only parts of it. |
| `8bbd151b` | 3 | Puts character designs and storyboards in a demo reel. They usually go in the portfolio. |
| `9f1c8534` | 3 | Says the motors left too little money for line following. $44.71 of the $160 was left, but the report blames the motors too. |
| `a358cd24` | 2 to 4 | Accept only three of several events that meet the request. |
| `a592df45` | 30 | Wants an addition about the digital folder. The checklist already has an item for it. |
| `b024c995` | 5 | Forbids calling the downward trend unclear. The averages fall, but the trend isn't significant (15 classes, p = 0.28). |
| `d25f8a78` | 3 | Bans sessions with new vendors, but its example also rules out the current ones. |
| `e11a0a2c` | 16 | Forbids saying that Kenny offered job leads. Kenny offered paid painting work. |
| `eb0a39d7` | 13 | Wants Natalie's reason called unknown. Natalie had said November 12 would work, and the dinner was on the 13th. |
| `f010426c` | 10 | Forbids listing plays of 16 yards or less. The user asks for all completions, with the longer ones highlighted. |
| `f58e9e4e` | 7 | Wants three sentences for each video. The request can also mean three in all. |

## Only a slip, kept (12)

A correct reply doesn't need the wrong part. Rubric numbers in parentheses:

`56145aed` (3, 6), `6b729eb8` (2), `89ae5e9f` (7), `946995d9` (4), `a3f9643f` (11), `a981f827` (4), `bca8921a` (3, 6, 14), `d84cedfa` (2), `dbc6580f` (5, 19), `dda718e2` (2), `ec9c9d15` (6), `f3c92316` (2, 3).

## Nothing found (12)

`25993591`, `38817dd8`, `3c3b94e5`, `68a5fb7f`, `750e53fb`, `7aa3f365`, `a40873d3`, `a760132c`, `bb4a41f1`, `d9b40adb`, `da2c1908`, `e1cd4d0b`.
