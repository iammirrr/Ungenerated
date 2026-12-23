<!-- Part of ungenerated-flows. Was the `onboarding-questions` skill. -->
> **When:** Design onboarding questions that are quick and varied - one question per screen, the answer is the button, a mix of formats (rows, tiles, app grids, calendars, dials, sliders, swipe decks), each answer reused later. Use when building a quiz, survey, personalisation or "tell us about you" flow, or when questions feel long, text-heavy or repetitive.

# Onboarding questions

## Rules

1. **One question per screen.** A heading of 3–7 words, an optional one-line hint.
2. **Continue appears once they've answered,** and a pick never moves on by itself, so people can
   change their mind and play with the input (Comma, Oct 2026; this replaced auto-advance). Inputs
   are toys: rulers, charts, decks; nothing locks. If a flow does auto-advance anywhere, do it the
   same way on every single-pick question, and ask the owner once.
3. **Vary the format** so ten questions feel like five: rows, a 2×2 tile grid, an app grid with
   real icons, a calendar week, a dial, a slider, a swipe deck (yes/no, five cards at most).
4. **Every answer shows up again.** If nothing later uses an answer, cut the question.
5. **Ask for estimates as guesses.** "How much of your workday goes to distractions?" with plain
   options, not a slider that pretends to measure.
6. **Group long option lists by kind**, each with real icons: Social, Messages, Video, Meetings.
7. **No typing** unless the answer is a name. No login before value.
8. A thin progress bar at the top, a back chevron. Nothing else in the top bar. If the app has a character, it can be
   the progress instead: small on the first question, a step bigger with each answer (Pip, Dec 2026; lessons).
9. **Ask the team size even before team features exist** ("How big is your team?": just me, 2–10,
   11–50, 50+), and say why in the hint ("Teams are on their way. This helps us build them.").
   It shapes the roadmap and pre-fills the workspace later.
10. **Every question screen asks something.** Facts and insights go in the story, where they
   can't be mistaken for an input ([story-screens.md](story-screens.md)).
11. **Ask for the destination,** what they want, not where they are now ("How often do you want
   to post?").
12. **Never label the person** with a persona ("The Silent Drafter"). Talk about their time and
   their work.
13. **A control owns every drag that starts on it.** The screen never slides with a ruler or
   slider (`ungenerated-motion` › gestures (references/gestures.md)).
14. **Ask only what they will SEE change.** "Used later" is not enough: an answer that only tunes
   copy or a hidden setting reads as profiling, and people notice ("we're collecting a lot of data
   intentionally, and people might know that", Pip, Dec 2026). Keep the three or four answers that
   visibly reshape the app (how much they read sizes the story, their language turns on
   translations, their reading time sets reminders); everything else gets a sensible default and
   lives in Settings. Ten questions became three.
   If the funnel still shows nobody converting, go further: keep only what the product uses, and move the personal
   ones (age, followers, platforms) into Settings as optional rows plus one card after sign-up that asks once, never a
   required screen: "if people want to give their data, we are happy to take it. But if they are not, then who are we
   to question them." Keep the answers stored and give every reader a fallback (see lessons).

## Ask it plainly

- The question must be understood in one read. Clever framings ("How long is *just a minute*?")
  make people stop and decode; ask the thing itself ("How much of your workday goes to
  distractions?") with three or four plain answers.
- Pick the familiar control for the kind of answer. Days: one compact calendar week (day and
  date, lit when chosen) with presets such as Weekdays and Every day. Hours: the same range the
  product already uses elsewhere (Start around · the window · Finish around, one rail, two
  handles). A whole month or a pair of wheels is more than the answer needs.
- **Ask how they work with pictures of a day, not a dial or technique names.** Rows with a thin
  calendar strip under each (focus, breaks, meetings) read faster than "how long can you focus?".
- One decision per screen. A form that grows toggles and sub-fields is two screens.
- Default to the answer that makes the story land, then let them change it; never hide the choice.

## Format catalogue

| Format | Use for | Feel |
|---|---|---|
| Rows | 3–6 options with an icon each | bloom from the finger, check pops |
| Tile grid | 4 options with a strong picture | press 0.97, bloom |
| App grid | "what do you use" with real app icons | tap to pick, a check badge pops |
| Calendar week | work days | one row of days with dates; presets light them in a wave |
| Range | work hours | the product's own two-handle range, times above, axis below |
| Day strips | how their day goes | rows, each with a thin calendar strip of focus and breaks |
| Dial | a duration, sparingly | drag round the hero; stops at sensible values with a tick (people often prefer day strips) |
| Slider | a quantity with a live consequence | thumb glides; the consequence updates as you drag |
| Swipe deck | yes/no statements | card follows the finger; stamps on the side |
| Chips | several small tags | press 0.95 |

## Anti-patterns

- Twelve list screens in a row.
- A paragraph under every question.
- "Which of the following best describes your current workflow?" Write "How do you work?"
- Asking for information the app could detect.
- A rating ask or a "How's it going?" stars screen. A vendor reports onboarding rating prompts
  rejected under 5.6.3, and 5.6.1 disallows custom review prompts; the system prompt comes later,
  after a real win ([app-screens.md](app-screens.md); `ungenerated-audit-app-review` ›
  rejections.md R50).

## Events

- `screen_viewed` {screen: the board id}
- `question_answered` {question, answer: the option id}. Never typed words.
- `onboarding_completed` at the end of the whole onboarding
