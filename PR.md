This keeps the current colors, layout, and flow, and works on how the game feels to use: clearer controls, less small text, fewer boxes, and a bigger payoff for answers and ratings.

## A full match

| | Before | After |
|---|---|---|
| Match | <img width="420" alt="Match, before" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/before-match.gif"> | <img width="420" alt="Match, after" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/after-match.gif"> |

Full-quality video: [before](https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/before-match.mp4), [after](https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/after-match.mp4)

## What changes

- **Controls look like what they do.** Choices and answers are square keys that move down when pressed. Leave is a plain link with an arrow, music is a switch, volume is a slider, and the share buttons are paper tickets. Sound and vibration start on press.
- **Less small text.** Mode descriptions, the small capitals, and the scoring rule are gone. No text in the game is under 14px.
- **Fewer boxes.** Panels are plain dark fills. Round answers are a list.
- **Points are visible.** The number beside the question falls from +200 to +100 with the timer. A right answer sends its points into your score.
- **Progress is visible.** Stats show a line for the last 12 ratings, each win and loss, and the win rate. The result screen counts up to the new rating.
- **The top three stand out.** They stand on a podium, and your country shows how many points it needs to pass the next one.
- **Icons are SVG** (Phosphor) instead of emoji and typed symbols. Headlines use Young Serif, which is heavier than DM Serif Display and holds up next to bold DM Sans.
- On phones, flags sit on the corner of an answer, so long answers no longer break in the middle of a word.

## Screens

| | Before | After |
|---|---|---|
| Home | <img width="420" alt="Home, before" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/before-home.jpg"> | <img width="420" alt="Home, after" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/after-home.jpg"> |
| Stats | <img width="420" alt="Stats, before" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/before-stats.jpg"> | <img width="420" alt="Stats, after" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/after-stats.jpg"> |
| Rankings | <img width="420" alt="Rankings, before" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/before-rankings.jpg"> | <img width="420" alt="Rankings, after" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/after-rankings.jpg"> |
| Search | <img width="420" alt="Search, before" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/before-queue.jpg"> | <img width="420" alt="Search, after" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/after-queue.jpg"> |
| Friend invite | <img width="420" alt="Friend invite, before" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/before-invite.jpg"> | <img width="420" alt="Friend invite, after" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/after-invite.jpg"> |
| Question | <img width="420" alt="Question, before" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/before-question.jpg"> | <img width="420" alt="Question, after" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/after-question.jpg"> |
| Right answer | <img width="420" alt="Right answer, before" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/before-right.jpg"> | <img width="420" alt="Right answer, after" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/after-right.jpg"> |
| Wrong answer | <img width="420" alt="Wrong answer, before" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/before-wrong.jpg"> | <img width="420" alt="Wrong answer, after" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/after-wrong.jpg"> |
| Result | <img width="420" alt="Result, before" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/before-result.jpg"> | <img width="420" alt="Result, after" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/after-result.jpg"> |
| Result actions | <img width="420" alt="Result actions, before" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/before-actions.jpg"> | <img width="420" alt="Result actions, after" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/after-actions.jpg"> |
| Category picker | <img width="420" alt="Category picker, before" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/before-categories.jpg"> | <img width="420" alt="Category picker, after" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/after-categories.jpg"> |

<details><summary>Phone, 390px</summary>

| | Before | After |
|---|---|---|
| Home | <img width="260" alt="Home, before" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/before-phone-home.jpg"> | <img width="260" alt="Home, after" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/after-phone-home.jpg"> |
| Rankings | <img width="260" alt="Rankings, before" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/before-phone-rankings.jpg"> | <img width="260" alt="Rankings, after" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/after-phone-rankings.jpg"> |
| Answer | <img width="260" alt="Answer, before" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/before-phone-answer.jpg"> | <img width="260" alt="Answer, after" src="https://raw.githubusercontent.com/elianiva/cinemaleague.drepram.com/pr-assets/after-phone-answer.jpg"> |

</details>

The screenshots come from a local stack with six films and sample country ratings.

## API

The chart and the round marks need data that the API did not return. All of it is read from rows that already exist, so past matches show up without a backfill.

```mermaid
flowchart LR
  E[(rating_events)] -->|last 12 per mode| R["ratings[mode].recent"] --> C[Stats and result chart]
  E -->|no earlier rating as high| B["ratings[].is_best"] --> T[Best rating message]
  A[(match_answers)] -->|rounds so far| F[finishedRounds] --> M[Round marks and streak]
```

```jsonc
// GET /v1/me
"mixed": {
  "rating": 1376, "games": 17, "wins": 15, "draws": 0, "losses": 2,
  "recent": [{ "matchId": "…", "before": 1365, "after": 1376, "outcome": "win" }]
}

// GET /v1/matches/:id, while the match is active
"finishedRounds": [{ "you": true, "opponent": false }]
```

- `schema.sql` adds one index, `rating_events(subject_id, mode, created_at DESC)`.
- The fields are additive. With the old API, the new page still works, and the chart and round marks stay empty until the API is deployed.

## Worth knowing

- `globals.css` replaces `catalog.css` and `history-layout.css`. Those files mostly overrode each other or styled elements that no longer exist.
- The volume slider replaces the sound effects switch and also sets the music level. Players who had muted effects stay muted, and that now mutes the music too.
- The home page loads 383 kB of JavaScript, up from 365 kB.
