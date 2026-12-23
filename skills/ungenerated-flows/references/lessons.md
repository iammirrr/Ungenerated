# What we learned, and why

Lessons from building the flows of real apps with their owner (Comma, a script-writing app;
Flamely, a time tracker; CutRoom, a video editor). Each one transfers to any app. Where two lessons
disagreed, the newer one is here and the condition is said. Best first within each group.

## Nothing pretends

- **One rule over every flow: nothing pretends.** No stand-in store sheet, no offer the store
  can't grant, no "cancelled" that only changed the phone, no "subscribed" logged for a closed
  sheet. A person charged after "cancelling" is a refund, a one-star review and a rejection.
  (Comma, Nov 2026)
- **Nothing in onboarding promises what the build can't do on the phone.** "The Apple login is not
  working yet ... The continue with Google is not working. So, legitly, nothing is working."
  Hide what doesn't work. (Comma, Oct 2026)
- **A fake success is worse than an honest error.** A stub sign-in or a fake queued request makes
  the whole app untrustworthy: "80% of things are not working here, so what's the point of it."
  (Comma, Oct 2026)
- **A demo calls the real thing.** A "try it" step in onboarding runs the real model on their input,
  never hard-coded output: "it just literally put those lines, like hard-coded them." (Comma, Oct
  2026)
- **Log the result, not the tap.** Closing the store's sheet returns no plan, and it was logged as
  "subscribed". Record trial, active, closed or failed. (Comma, Nov 2026)
- **Promise a turnaround only once something works the queue every day.** The owner's own first
  request sat queued with nothing processing it while the app promised a time; change the copy only
  when the processor keeps the promise, have a person look at anything past about two-thirds of it,
  and let a missed promise apologise and give a request back. (Comma, Oct–Nov 2026)

## The board

- **Design on a live board, never static mockups.** Rows of small animated phones per part,
  playable as a flow: static screens were "ass", the live board "ten times better". (Flamely and
  Comma, Oct 2026)
- **Each part of the journey is its own section.** "There is no separate section for account,
  plan, paywall, setup; you basically combined those." (Comma, Oct 2026)
- **Variations are tabs on one card, never more cards.** A screen's versions, states, use cases and
  edge cases sit as tabs on top of its one card; an idea not built yet is one card with its screens
  as tabs; features set aside go to a Later tab. Two days of "go crazy with variations" buried the
  app under near-identical phones: "you created a lot of boards ... this kind of like fucks up 80%
  of the things", then "put at the top of the tabs so I can see within the screen ... so I can
  exactly tell you: okay, this one is not needed". Picks still work per tab; a cut screen is deleted
  from the board and the app the same round: "why the screen I cancelled are not deleted?" (Pip, Nov
  2026; Comma and Flamely, Oct 2026)
- **A tab is the same screen again; a different act is its own card.** "Variations are tabs" was applied so hard that
  the home screen's card carried seventeen tabs: tapping a word, dragging a phrase, a quote, typing, saying, choosing the
  book, and every failure state. The owner could not see his main screen, asked "have you added the book quotations there?
  I can't see it", and then: "arrange things better ... read have all the screen on reads". The test is whether he would
  call it the same screen. Same layout with other data, a state, an edge case, a second design: a tab. Another thing the
  person does, a sheet that opens, the next step of a flow: a card, beside the last, in the order met. More than about
  five tabs on one card is a sign. (Pip, 27 Nov 2026)
- **Arrange the board by the app's own places, and let each be seen alone.** The places (before the app, each tab of
  the app, what opens from a corner button, settings, outside the app) are tabs under the top bar; a place shows its rows
  alone with its branch of the map, and one tab still shows everything. Inside a place, rows are its flows (the home
  screen's acts, an item in full, while they work, when it can't). Use the owner's word for a place: he said "settings
  have setting" of a row we had named "You". (Pip, 27 Nov 2026)
- **Feedback has to be one arrow from screen to screen.** A note window that opened on one screen and had to be closed to
  reach the next: "I should be allowed to add feedback on various screens on the board". The window walks every screen of
  the place, each tab a stop, the note kept as he moves. Check this before a review round, not after: what he cannot note
  quickly, he will not note at all, and the round loses it. (Pip, 27 Nov 2026)
- **Rows wrap; nothing lives off to the right.** A feature that sat twelfth in a sideways-scrolling row was taken for
  deleted: "Where's the friend invitation? I think you removed that screen ... You removed a lot of the features". Every
  card of a row shows without sideways scrolling, and what he loved or asked about last goes early in its row. (Pip, 26
  Nov 2026)
- **A redo starts from the version he liked, not from yours.** A second pass at the shelf changed things he had not named
  and came back worse: "why this looks worse done by you than done by Opus? ... I didn't say that". Take the loved version
  as the base, change only what the note names, and put old and new side by side yourself before showing. (Pip, 26 Nov
  2026)
- **"Love it" is a lock.** A note that says he loves a thing and names one fault ("LOVE IT ... just the corner looks a
  bit off") means the fault is the whole job. The loved thing is not restyled, moved or simplified on the way. (Pip, 27
  Nov 2026)
- **A note on one card is a rule for the whole app.** "Remove my comment but it's universal": sixty-three notes, each
  written on one card, each meant everywhere. For every note: fix that card, find every other screen the rule touches,
  write the rule down (the project's memory, and this skill when it is general), then clear the note. (Pip, 26 Nov 2026)
- **Save his small decisions the round he makes them.** "Add all the knowledge and micro decisions I'm making": a word
  he uses for a place, a colour said in passing ("starting color of book can be simple black and white btw"), a thing he
  loves, a feature he waves away. Each goes into the project's memory with his words and the date, and into this skill
  when another app would meet it. A decision that lives only in a chat gets made twice, and the second time he is angry.
  (Pip, 27 Nov 2026)
- **Hand a helper his exact words, then your reading, separately.** He dictates, so notes arrive with slips ("deep duet"
  for a deep audit). A brief that carries only the reading hides a misreading; one that carries both lets the helper, and
  later him, see where it went wrong. (Pip, 27 Nov 2026)
- **Screen ids are a contract once anything else holds them.** Rearranging rows, places and tabs never renames a
  screen: the notes store, links, the native port and its tests all hold the id. Rearrange by a placement list (one line
  a card: its row, then the screens that are its tabs), not by editing the screens. (Pip, 27 Nov 2026)
- **Put a map of what opens what at the top of the board.** A tree for each place (home, each tab, settings, outside the app):
  every screen once, under the screen that opens it, with how a person gets there (tap, drag, top right), and a tap on any line
  jumps to its card. Screens drawn with no place got "where does this fucking fit? Why are you putting screens out of
  nowhere?" and a cancel flow's offers got "where are these offers coming from ... we probably have to make a full map of all
  the screens". Draw the map first, then only screens that are on it. (Pip, Nov 2026)
- **Once the owner has said what goes in, drop the idea bands and answer buttons.** Rows marked "in the app / not yet" with four
  verdict buttons under each idea were right while he was choosing and noise the moment he had chosen: one row a place, what is
  in goes at its place, what is set aside goes to Later. (Pip, Nov 2026)
- **Show changes on the board, never as a proposal in chat.** A written list of problems and a plan
  ending in a question got "please always do things on the board, don't make more complications";
  a link to one card alone got "give me the whole board, otherwise we will never understand
  anything". Redraw in place, open the whole board at that row, say in two lines where to look. (Pip,
  Nov 2026)
- **Keep what the owner pointed at.** Asked to improve a look he liked, flattening it into rows with
  text beside it read as "looks shit": open the picture he pointed at and keep that object whole;
  fix the screen around it. (Pip, Nov 2026)
- **The board is the spec, and notes are the open list.** Every note reaches the native app in the
  same round and is cleared only when it's true on the phone: "I hope you applied the comment to
  actual application as well." (Comma, Oct 2026)
- **Keep the board lean and fast.** Screens only, one motion-off switch that lasts one visit, no
  speed sliders nobody uses: "the browser demo is too slow." (Comma and Flamely, Oct 2026)
- **No demo data.** Run the board on a real day one built from the onboarding's answers and live
  content: "the demo data is kind of ruining the quality of everything." (Comma, Oct 2026)
- **Mark what each screen needs from outside the app** (sign-in, payments, AI, a permission, an
  event): the owner loved it: "I really like this as a skill." (Comma, Oct 2026)
- **Work on the board the owner opens.** Not a published copy that goes stale: "that is where you
  need to update stuff." (Flamely, Oct 2026)
- **Split the board in two once the app grows: one page for the onboarding, one for the app.** One
  board buried the app under the onboarding; both pages load the same engine and screens, show
  different rows and number their cards separately, so numbers never clash. "create a serpaet board
  for the app and onboarding" (Comma, Oct 2026)
- **Once the app exists, the board mirrors it both ways.** Every screen and state the app shows is
  on it (the AI working, the leaving and offer flows, a journey that crosses sections in one row of
  its own), nothing else is, explored variations come off once one is built, and words and numbers
  come from the build; feedback had been landing on screens the phone no longer matched. The board
  stays the spec only for screens not built yet. "I want to see the things that are currently in the
  app" (Comma, Nov 2026)
- **A picked design gets its whole flow built, each screen as good as the first.** A strong first
  screen led into rough follow-on screens (the item opened, its detail, the next step), and the
  whole pick read as bad. "if I click, like, make a full flow" (Comma, Oct 2026)
- **Every item opens its own content.** Carry the item's id with the tap so each card opens its own
  page; a library where many tiles opened one sample screen looked fake and hid the real flow. "a
  lot of these are like pointing towards a single reel" (Comma, Oct 2026)
- **Judge a list or home layout under a realistic workload, behind a review switch.** Overload
  across stages was the home's real problem, and an empty list hides it; the options were compared
  on a dozen clearly labelled review items in every stage, from a separate store checked to leave
  the person's own writing untouched, while the board's normal view stays on real data. (Comma, Nov
  2026)

## Onboarding order and questions

- **Never open on sign-in.** Hook, questions, story, "make it yours", plan, account, paywall, then
  setup and the tour: "you do not want to show the login screen at first. That is the first rule."
  (Flamely, Oct 2026)
- **Every question screen asks something.** Facts and insights go in the story: "I don't know if
  this is an input screen." (Comma, Oct 2026)
- **Inputs are toys, and nothing locks.** Rulers, charts, swipe decks; Continue appears when
  they've answered, and a pick never moves on by itself. This replaced auto-advance on single
  picks (Comma, Oct 2026; Flamely asked for Continue on every question the same month). If a flow
  auto-advances anywhere, do it the same way everywhere.
- **A control owns every drag that starts on it.** The age ruler's drag moved the screen and the
  bug was reported 18 times. Never pick the gesture by direction; a finger's first points are
  noisy. Test with a diagonal drag. (Comma, Nov 2026)
- **Ask for the destination, not the current state.** "It needs to be how often you wanna post":
  that's what people came for. (Comma, Oct 2026)
- **A rejected question is replaced, not reworded.** "Just ask a different question. How many times
  do I have to tell you that?" (Flamely, Oct 2026)
- **Never label the person.** "There is no true creator category. Generalizing things that don't
  exist is what AI does." Talk about their time and their work. (Comma, Oct 2026)
- **Fewer questions up front.** Configuration (rhythm, hours, goals) moves into setup after the
  paywall: "put this in setup." (Comma, Oct 2026; cut further, next entry, Dec 2026)
- **When nobody converts, cut the onboarding to what the product uses, and make the personal questions optional and
  later.** A real funnel: 37 watched the opening, 22 finished the questions, 10 reached the try-it step, 3 finished
  setup, 1 bought. The owner: "right now we are not getting any conversions ... minimize the onboarding", and of the
  personal questions: "this all this personal data can be filled in in the settings ... if people want to give their
  data, we are happy to take it. But if they are not, then who are we to question them." Kept: only the questions the
  product uses (what they make, how often they post, where they found the app). Moved: age, follower count and
  platforms became optional "Make it yours" rows in Settings, plus one card after sign-up that asks once and never
  comes back. Cut: the celebration screens and the "you'll save X hours" screens before the paywall. The story is sped
  up, not cut. Two safeguards: the cut screens' answers stay stored wherever people give them later, and every reader
  of an answer has a fallback, so nothing shows blank for someone who skipped; and someone midway through, on a screen
  that no longer exists, resumes on the next one that still exists. The screens are removed; their answers and the
  fallbacks stay. (Comma, 20 Dec 2026)
- **Onboarding never sends people out of the app to do a chore; it teaches a system feature by
  doing it once on the real path.** A screen that told them to copy a link and paste it back was
  removed; the share sheet and the widget gallery are shown step by step, then done for real:
  "make it actually functional." (Comma, Oct 2026)
- **Teach a system path as the current OS shows it, and notice when they come back.** A widget guide
  written from memory said to tap a + that iOS 18 removed, and no API adds a widget for the person:
  read the steps off a simulator with a UI test. A reminder follows them out only if notifications
  are already allowed, and on return the app checks that the widget is really there (WidgetKit's
  current configurations), then moves on or shows the steps again. (Comma, Oct 2026)
- **Asked to do the widget and shortcuts "right away", do everything the platform really allows, and say plainly what
  it doesn't.** "Is it possible to just do it right away? ... from the onboarding ... shortcuts." As of the iOS 27 SDK
  there is still no API for an app to add a Home Screen widget, so nothing pretends there is (no faked sheet, no
  "added!"). What does work: App Shortcuts (AppIntents) work from install with no setup (Siri, Spotlight, the Action
  button), so the onboarding shows them already on instead of teaching a path; the widget step detects the widget with
  `WidgetCenter.currentConfigurations()` when the person comes back, ticks the step and moves on; and the app is also
  offered as a Control Center control and in the Lock Screen widget sizes. One trap: Apple's `ShortcutsLink` button
  truncated its label to two letters and an ellipsis inside a narrow row on every device, so use it only where it has a
  full-width row of its own. (Comma, 20 Dec 2026)
- **When a guide shows another app's or the system's screens, draw only what every phone has.** The
  share sheet differs from phone to phone, so draw it plainly, name only the control they tap and
  show both places the app can be (the end of the row, or under More); finding it took the owner a
  while on a real phone. (Comma, Oct 2026)
- **An answer scale reaches as far as the outcomes you show.** A results question that stopped well
  below what the app's own examples reach looked capped; the options went up to the millions. "when
  I show them they can reach millions, why do we stop here?" (Comma, Oct 2026)
- **Say each thing once in the onboarding, and when a step is cut, cut every mention of it.** A
  feature pitched in the story and again in the demo lost its second place; after the demo's lessons
  were removed, the account screen still listed one among what they had made. (Comma, Oct 2026)
- **Teach the by-hand path as clearly as the AI one.** The onboarding sold the AI and the templates
  and never showed that people can write every word themselves (a later setup step for it was cut
  for its small text, not its purpose). "another thing that we failed to market is the manual script
  writer" (Comma, Oct–Nov 2026)

- **A first take offers every way to use the script.** Film it, record a voiceover, just read it out loud (nothing
  recorded) or skip for now, with the whole script in view; a step that opens straight onto the camera's alert is where
  people left. "they should be able to see the script but probably just skip it ... if they want to do voice overall
  scripts, so there's no option for them" (Comma, Nov 2026)
- **Nothing asks for a permission on arrival; each way asks for its own, right before it's needed.** The camera only for
  filming, the microphone only for a voiceover or the first tap on a mic, each with one line of why before the system's
  alert; after a refusal that button reads "Turn on the camera" (or the microphone) and opens Settings. (Comma, Nov 2026)
- **Starters with blanks, not a blank box.** Where the person gives their own angle, offer three starters from their
  topic with blanks for what only they know ("The bug that ate my [how long], and the one line that fixed it"); one tap
  puts a starter in the box and lights the next step, and a tap on a blank selects it so typing replaces it. An empty box
  with an "example" button was where people left. (Comma, Nov 2026)
- **When the character is the progress, it grows with each answer.** It starts smaller on the first question and takes
  a step up with every answer, so the questions visibly build something. (Pip, 21 Dec 2026)

## Opening, story and plan

- **The opening is the crux.** A short film that shows the dream outcome and plays itself, with no
  Continue until it ends. (Flamely, Oct 2026)
- **A tap hurries, never skips.** What's playing plays about twice as fast and Continue appears at
  once: "a tap means hurry up, not skip what I have not seen." (Comma, Oct 2026)
- **Before and after must be drastic and magical,** never a bar or rows of labels: "this is an ass
  screen ... there should be like some magical stuff." Exaggerate scale, never the facts.
  (Comma, Oct 2026)
- **The plan is earned from their answers.** Never show details they didn't give. (Flamely, Oct
  2026)
- **The screens after the opening are held to its standard:** one connected stage, real things,
  motion that tells the story. Plainer story and plan screens after a strong opening made the whole
  onboarding drop. "the aura of opening screen is just losing" (Comma, Oct 2026)
- **The story's honest part answers what they told you, against a real benchmark.** Someone already
  doing well hears that it's working and what to do next, never the warning meant for someone
  struggling; a comparison with others uses a published study or your own measured data, with the
  source beside the copy in the code rather than as small print under the chart. "what if they're
  getting good views?" (Comma, Oct–Nov 2026)
- **When a question moves later, the story's default never claims they said it.** Moving a question
  into setup left the story on a default value; the copy says what that amount comes to, never "you
  told us". (Comma, Oct 2026)
- **The opening's last screen has two ways on: the button, and "I already have an account".** A line under the button
  and a "Skip ahead and try it" link were cut: "they can't try it until they go through a little bit of onboarding". The
  step from the opening into the first question is one smooth move. (Pip, 21 Dec 2026)

## Writing with AI

- **Ask how first.** A writing flow opens on the ways (the AI writes it, in a template's format, write it myself, paste),
  and "write it myself" goes from the name straight to a blank page, with no questions. "It's supposed to ask me at the
  first." (Comma, Nov 2026)
- **One result, to a length they pick.** Kind and length as chips on the last step, then one output; never several drafts to
  choose between. (Comma, Nov 2026)
- **Slow, optional AI work comes after the main result, in the background, made from it.** A checklist made from the finished
  script fits it and costs no wait; asked before writing, it was a screen of waiting and a shorter list. (Comma, Nov 2026)

## Sign-in, consent and AI permission

- **A wait on someone else never looks frozen.** After Apple's or Google's sheet, while a purchase is confirmed and while a
  restore runs, the screen fades under the app's own paper with a spinner and one line of what's happening ("Signing you
  in…", "Getting Pro ready…"), then clears; a cover presented over the root shows its own. "Currently it stops there for a
  few seconds, which looks bad." (Comma, Nov 2026)
- **Sign-in buttons arrive together.** Never hold one back on a network check (is this provider on?): show it from the last
  known answer and hide it only when the server says it's off. A button popping in late reads as broken. (Comma, Nov 2026)

- **Sign in before the paywall, and log the payment SDK into the account id.** A purchase made
  signed out stayed anonymous and the webhook answered "no user". (Comma, Nov 2026)
- **The success moment lands.** A tick, the character jumps once; a return says "Welcome back":
  "it's supposed to show a tick." (Comma, Nov 2026)
- **No AI permission sheet in the onboarding.** A sheet before the first result "looks scammy" to someone new. One
  quiet line under the button that sends their words says who writes it, with a Privacy link ("Written by Claude
  (Anthropic) from your angle · Privacy"), and that tap is the permission, saved before the next screen sends anything.
  Inside the app, anyone who hasn't said yes gets the app's own sheet (never a system alert: who writes, what is sent
  where, Allow or Keep writing by hand), and Settings turns it off. (Comma, Nov 2026)
- **Save a consent answer at the tap.** A delay lost it when the app closed. Present it from the
  root and from inside sheets, because a sheet can't show the root's sheet. (Comma, Nov 2026)
- **Ask each permission where it is first used,** unless the plan depends on it: a permissions
  screen for a camera nobody needs yet was removed. (Comma, Oct 2026)
- **One signal per success: when the character is on screen, it says it alone.** A bigger, happy
  character jumping says "you're in"; a tick beside it was one signal too many. This replaces the
  tick in "The success moment lands" wherever the character is there. "I don't need tick section
  here, simply because the corrector is happy" (Comma, Nov 2026)
- **The tap that asks for a permission still does its job.** After Allow, the recording (or whatever
  was tapped) starts by itself; a first tap that only brought up the system prompt read as a mic
  that didn't work. Guard start and stop so they can't overlap or finish after the person has left
  the screen. (Comma, Nov 2026)
- **Ask for exactly the permissions a capture uses, one after another, before it starts.** Camera,
  then microphone, then speech recognition only when a transcript is used, each input added once
  it's allowed: a microphone added unasked to a running camera put its prompt mid-take and could
  leave the audio silent, and a recorder that asks for speech recognition with the microphone fails
  for anyone who says no to transcripts. (Comma, Oct–Nov 2026)

- **The AI permission travels with the person, not with one screen.** A yes given inside onboarding's try-it is lost
  when someone signs in with an existing account (skipping it), reinstalls or signs out, and the writing screen then
  stops them mid-idea to ask. Put the disclosure line under every AI button ("Written by Claude (Anthropic) · Privacy")
  and let the tap be the yes, the way the approved onboarding does; never reset it on sign-out. "It shouldn't ask that
  ... You can add a little disclaimer at the bottom" (Comma, Nov 2026)
- **Words belong to the account: sign-out sends first, then the phone forgets, and a sign-in never takes in another
  account's data.** The owner signed out, signed in with a different account and found the last account's book and
  words there: "these words are supposed to be attached to a ... account ... we cannot upload an app like this". Sign-out
  had kept the shelf on the phone, and the next sign-in pushed everything it found into whoever signed in. Now sign-out
  first sends what is waiting to the account. Offline, it refuses in one line ("Connect to the internet first, so your
  newest words reach your account before this iPhone forgets them.") and nothing is signed out. Then the phone deletes
  everything and goes back to the first screen. Before any sync, a phone that still holds another account's rows deletes
  them and never merges them, so phones that ran an older build are safe too. What was made before any sign-in (the
  onboarding's try-it) goes to the first account that signs in. Test it: account A, sign out, account B starts empty,
  then back to A and everything returns. (Pip, 23 Dec 2026)
- **A sign-in that finds no account is a new person, wherever it started.** "I already have an account" with an Apple or
  Google login that has no account behind it (never made, or just deleted) went straight into an empty app. It goes
  through the onboarding, like any new person. (Pip, 21 Dec 2026)
- **When a step exists only to use the camera, arriving there is the moment to ask.** The try-it's cover photo step
  showed only a field to type the book's name, and the camera had to be found with a tap: "it should ask me for the
  permission of the camera ... otherwise it was just asking for the name". Now the system's alert comes by itself as the
  step arrives, or the camera opens at once if it's already allowed; typing the name shows only when there is no camera
  to use. "Nothing asks on arrival" still holds where a step offers several ways, each asking for its own. (Pip, 22 Dec
  2026)

## Paywall and the offer

- **Hard paywall.** "Currently if I cancel, it just let me in the app, which is pretty bad."
  Closing never lets anyone in; Restore is always there. (Comma, Nov 2026)
- **No free pass in test builds for real users.** The sandbox charges nothing; the free pass lives
  in Debug only. (Comma, Nov 2026, reversing Oct)
- **Prices from the store, in their currency; the trial only if the store says they can have it.**
  Otherwise everything says Subscribe. (Comma, Nov 2026)
- **The trial reminder only for a real trial,** the day before the store's own end date. Monthly
  subscribers were told their trial ended tomorrow. (Comma, Nov 2026)
- **One real offer after the paywall is closed.** "If they try to go back, we need to give them a
  massive discount ... we should not let them go." Real timer kept across reinstall, "free time"
  worked out from real prices, No thanks back to the paywall, never a fallback to full price. This
  replaced "no discount trick on close" (Flamely, Oct 2026). (Comma, Nov 2026)
- **The paywall is defined and never cheap.** One headline, the value, the trial timeline, every
  price, one button, no top bar: "it looks scammy now ... you make it look cheap." (Flamely and
  Comma, Oct 2026)
- **The paywall shows the product working and names everything they get.** Show what goes in and
  what comes out as a picture (a video, its beats, their script) instead of decorative side videos,
  and name every feature plainly with its own icon and room; when many concrete tools are the reason
  to pay, list them all (Comma's paywall has ten, in two columns) rather than three abstract lines.
  "show them a lot more features like what they're gonna get" (Comma, Oct–Nov 2026)
- **A reminder promised before notifications are allowed stays owed.** The paywall promised a
  reminder before the trial ends but scheduled it only if notifications were already on, and they
  were asked later in setup, so nobody got it; schedule it the moment permission is given. (Comma,
  Oct 2026)
- **Read the funnel before designing a seasonal offer.** In Comma's first week 12 people started the app and one
  reached the paywall, so a holiday price reaches about one person a week. The offer is made to cost nothing to run
  (the existing offer product with a dated introductory price: no new product, no update to end it), and the effort
  goes where people leave (before the paywall) and into being found (a store event). (Comma, Dec 2026)
- **A seasonal offer is the one-time offer in season dress, said the same honest way.** The price leads, the regular
  price after it, the free months worked out and never 0, a countdown to its real end date (never a made-up hour),
  its own painted sky, and one prop placed on the character (a hat on the rig, never painted into it). (Comma, Dec 2026)
- **No price or trial length is written into a design.** The board reads every price from one table and the app reads
  the store, so the owner can change prices and trials without a redesign: "I'm also going to tweak pricing and
  trials". (Comma, Dec 2026)
- **With a free tier, the paywall's close leads through one offer to the free tier.** The owner, on a build where the
  free tier was a link on the paywall: "There should be a really nice white colored top left back button ... We will
  show them first offer, and even if they don't accept that offer ... then we are gonna just tell them, oh, this is the
  free stuff." The order: the paywall's X, the one-time offer, the offer's own X, a page for the free tier (what it
  includes, what the paid plan adds, "Continue with Pip Free"), then a small welcome card that says they're on the free
  plan. The offer is its own product with a pay-up-front first year and a real hour ([one-time-offer.md](one-time-offer.md)).
  Anyone who already had the free trial can't get it (one introductory offer per subscription group) and goes straight
  to the free page. Nothing on the paywall links the free tier, and its legal links sit at the very foot: "more
  breathable, so privacy policy at the bottom ... like really bottom". This is the trigger Apple rejected under 5.6 (R46:
  a soft paywall whose close opens a one-time offer). Pip sent it in its first version on the owner's word on 23 Dec
  2026 and the result isn't in yet; until it is, the rules in one-time-offer.md stand. (Pip, 22 Dec 2026)
- **A free tier's limit shows itself the moment it's hit.** A free account could keep adding words past the limit and
  got only "you have used five free words" with no meaning shown: "pretty obnoxiously weird. I think that is the point
  where it should show, like a pop-up". Now the next one opens the upgrade sheet at once and can't be kept, and every
  lock in the app opens that same sheet, listing what the plan adds. The owner's other free-tier calls: one review a
  day, widgets stay free, the year in review is paid, decorating is paid and moving things is free. (Pip, 22 Dec 2026)

## Cancel, deletion, feedback

- **Everything about the account lives in Settings, nowhere else.** Cancel, delete, the plan,
  notifications and the feedback board as their own places on the board read as "so much mental
  fatigue ... put all this thing in settings". Model Settings one to one on an app that already
  works (account, manage subscription, restore, sign out, delete). (Pip, Nov 2026)
- **A cancel flow collects why.** "the cancel flow is just so fast that we did not really collect
  any data": ask the reason (with "I'm just trying it out" among them), ask people who cancelled
  outside the app the same question when they next open it, and make the offer its own paywall.
  (Pip and Comma, Nov 2026)
- **Limit posting on an in-app feedback board.** "People can post 10 ideas ... that would be
  disaster": one open idea per person, similar ideas shown before posting so they vote instead,
  reached from Settings › About › Help us improve; the same board on the web. (Pip, Nov 2026)
- **The feedback board inside the app is the website's board, with every state drawn.** Top posts first, by votes; a
  tap votes and a second tap takes the vote back; an idea or a bug can be posted without a name, and the person's own
  post sits on top until it has been read (others see it once approved, as in
  [feedback-board.md](feedback-board.md)). Loading, empty, offline and failing each say so in words and carry Try
  again: a blank list reads as a broken app. Analytics events record that someone voted or posted and which kind, never
  the words. Tests run on an in-memory fixture, never the live board, so a run can't post rows or move counts that real
  people see. (Comma, 20 Dec 2026)

- **Cancel goes all the way, with "Keep my plan" at every step.** What they made → why → one
  follow-up → one real offer → the store's own sheet → goodbye with dates: "MAKE THE FULL CANCEL
  FLOW A LOT MORE IN-DEPTH." (Comma, Nov 2026)
- **Cancel through the platform's sheet and read the result from the server.** A stand-in marked
  the phone "cancelled" while the store kept billing. (Comma, Nov 2026)
- **Offers must be grantable.** A plan switch, a lighter plan, a real promotional offer; never
  "half off" with nothing behind it. (Comma, Nov 2026)
- **The cancel flow's discount is the store's own promotional offer on the plan they're on**, at
  the same prices as the paywall's one-time offer (one set of numbers to check the margin on).
  Offer it for price, a pause and "something else"; where a better fix exists (formats → request
  content, too much → a lighter rhythm), offer that instead. Show it only when the store returns
  it, in the store's currency; taking it is the store's sheet, and the flow moves on only when the
  store says they stayed: "I WANT YOU TO GIVE THE DISCOUNTS ON CANCEL FLOW AS WELL". (Comma, Nov 2026)
- **Deleting the account is separate from cancelling.** Export first, hold to delete, and say the
  subscription isn't cancelled by it. Refuse signed out before clearing anything. (Comma, Oct and
  Nov 2026)
- **A public feedback board; cancel feedback private.** Votes and statuses in public, reasons in a
  private list the owner actually reads; analytics get the answer, never the words. (Comma, Nov
  2026)
- **Every step of the cancel flow has a direct way to the store's own cancel sheet; the questions
  are optional and the offer shows once.** A pre-submission audit read four or five screens with two
  required answers before Apple's sheet as an App Review 5.6 risk (manipulative practices). This
  replaces the gated order in "Cancel goes all the way": the steps stay, beside the way out, never
  in front of it. (Comma, Nov 2026)
- **The leaving flow is designed like the offer, not like settings.** Plain cards on paper for the cancel steps read as
  an afterthought next to a vivid one-time offer. Every step gets the offer's full-screen sky, big serif type and the
  mascot acting with intent, with a mood per step (calm for the plan, dusk for the questions, the offer's gold for the
  stay offer with its price leading, a warm sunset for goodbye, a quiet one for deletion, which never sells), while
  every rule above still holds: the store's sheet one tap away on every step, optional questions, terms under every
  buy button. "MAKE LEAVING FLOW MORE ATTRACTIVE ... MORE LIKE ONE TIME OFFER" (Comma, Nov 2026)
- **Prove account deletion on production, with a throwaway account, before every submission.** Code and a scheduled
  job that "should" delete prove nothing: Comma's had never once run on production. The check: a confirmed test
  user made with the admin API (never the owner's or the reviewer's), a real password session, a row saved under its
  own permissions, the exact endpoint the app calls, a call with no session that must be refused, then the account
  and every row gone (18-21 s) with the deletion record kept. List every table that holds a user id and doesn't
  cascade from the account. "MAKE 100% SURE ACCOUNT DELTEION AND ALL THE STUFF IS WROKING" (Comma, Nov 2026)
- **Ask about an AI's result at its end, once.** The owner wanted people who had read a whole AI-written script to
  report a problem or give feedback that reaches him, not a button at the top among the tools: "after [they] read
  [the] full script, people can report a problem or give feedback ... for me ... to check it out." Put it after the
  last line, quiet (an end mark with Report a problem and Give feedback, or Good / Not quite that opens in place
  with what was off), send it to the private feedback list with the result attached, and never ask again on the
  same result. The store's report-the-AI path stays in the menu. (Comma, Nov 2026)

## The app's own screens and AI writing

- **No toasts for what just happened.** "I hate the toast across the app. That toast looks
  absolutely disgusting." Show the change in place (the item moves where it went, a count rolls, a
  row slides out); an announcement such as What's new is a pop-up card ("sometimes the pop-ups are a
  lot better"); undo of something destructive happens where it was. This replaces toasts in
  app-screens.md. (Pip, Nov 2026)
- **No screen for what happens by itself.** Backups, saved covers and two phones syncing are the
  service people pay for, not features to show: "this will happen autonomously ... that is why we
  are taking money from them." (Pip, Nov 2026)
- **Every feature has a way in.** A feature drawn with no door ("where do I come from to this
  screen? ... we have to have a systemized way of doing things") cannot be judged. Draw where it is
  reached from first. (Pip, Nov 2026)
- **The character is never on a working screen or a progress bar inside the app.** "in the reading
  screen, never show Pip"; a worm crawling across the top of review screens was "the worst way to
  represent that". It belongs to moments: the end of a session, an empty state, the profile. (Pip,
  Nov 2026)
- **Real items only, everywhere.** Made-up books on a board that has real covers: "you are using
  artificial ... books. Bro, you need to stop doing that." (Pip, Nov 2026)
- **Show what is earned on the thing itself, never as a label.** Chips saying New, Learning and Known went: "we're
  supposed to be showing like a golden bar ... then we just gave that word a little bit more golden". An item answered
  right five times turns gold (a gold frame and a small seal), and five short bars show the way there. One material means
  earned across the app: a known word, a finished book, the paid plan. (Pip, 26 Nov 2026)
- **Practice is a button on the home screen, not a tab, and it starts at once.** "I want this on the top right of the
  main reading screen." No landing page between the button and the first card: "so many filler screens". (Pip, 26 Nov
  2026)
- **A button with a number says what the number counts.** A round button showing only "4" got "what does this mean?":
  it became a pill reading "Review 4". (Pip, 26 Nov 2026)
- **No close crosses on pages.** "Remove the cross." A page opened from a button has a back chevron at the top left; a
  sheet keeps its grabber. (Pip, 26 Nov 2026)
- **One icon family across the whole app.** Line icons in boxes beside illustrated ones: "icons are supposed to be
  consistent throughout the app ... I told you to, but you didn't". Only the system-like controls (the camera's, the tab
  bar) may differ. A missing picture is made in the family's style, never borrowed. (Pip, 26 Nov 2026)
- **One verb for one act.** Keep, everywhere, for a word, a phrase and a quote; never Save in one place and Add in
  another. (Pip, 26 Nov 2026)
- **What costs money per use appears on ask.** A translation under every meaning costs a call each time and crowds the
  card: one small "In Spanish" button, used when wanted. (Pip, 26 Nov 2026)
- **Notes go where people have thoughts.** Words get no notes; a quote gets a thought, typed or spoken into the
  microphone ("one of the most amazing feature"). (Pip, 26 Nov 2026)
- **Every item shows where it came from.** A word with no book beside it: "how do you know which book this came
  from?" The source's real cover sits on every word, in lists and on its own page. (Pip, 26 Nov 2026)
- **A long list is a carousel that turns over, not a wall.** A hundred items in rows with filters above ("remove all
  the weird shit") became one drifting carousel; an item turns over to show its meaning, and a second tap opens it in
  full. (Pip, 26 Nov 2026)
- **A place holds one kind of thing.** The shelf holds books and nothing else: the book being read on top, a shelf of
  finished ones. Words and practice live in Review; collections were cut. (Pip, 26 Nov 2026)
- **Things given, earned or kept are drawn as made objects.** The gift ticket (round notches at the centre of its sides,
  a perforation, a face painted by the image model, a gold seal) was "single most amazing screen ... exactly what I mean
  by using Claude to your advantage". A plain white membership card on the welcome screen, seen after it, was "a bit
  simple ... I liked that centre sides can have holes". Build the object once and use it on every screen that shows one,
  so a second, plainer cousin never appears. (Pip, 27 Nov 2026)
- **A gift shows two people.** On the gift ticket he asked for the app icon to go and the mascot to come with a buddy
  "with like hat or something in different colour": the giver and the friend. A gift is small and two-sided: a free week
  (never a month), and the giver gets one too. (Pip, 27 Nov 2026)
- **A friend card is an invite, not a gift code.** Apple's offer-code sheet opened on a code page instead of the app
  ("it's supposed to give a link to the app ... it kind of opens up the redeem code element, which doesn't make sense"),
  and a "Redeem a gift code" row in Settings wasn't understood, so it went. The owner also ruled out free time ("we do
  not want to give them free stuff") and kept the paywall for everyone ("showing paywall is a must ... it's basically an
  invite link"). The card promises the free week every new account gets, links the store page, needs no codes, server or
  limits, is counted when shared, and shares as a picture as well as a link (a link alone reached a chat app with no
  picture). It is true only for a friend new to the app, and only while new accounts get that trial. This narrows the
  two-sided gift above. (Pip, 21–22 Dec 2026)
- **No shadow behind words or small objects, and no shadow that moves.** "No shadow on these words"; then of tilting
  cards, "shadows are jitter here from the cards ... do deep audit and fix that". An object may have one soft contact
  shadow as a separate, still, pre-blurred layer that only transforms; never animate box-shadow or filter, and never put
  a shadow on an element that turns in 3D. (Pip, 27 Nov 2026)
- **Check the corners enlarged.** A pale frame showing at the rounded corner of a painted card on a dark ground: "corner
  looks a bit off ... whitish". Clip the art and its frame to one shape and look at each corner at four times its size
  before showing. (Pip, 27 Nov 2026)
- **Before the person's content arrives, the object is plain.** The book waiting for its cover photo: "starting color of
  book can be simple black and white". A stand-in object is neutral and takes colour only from their real content, so
  the real thing landing is the moment. (Pip, 27 Nov 2026)
- **A recap is a keepsake: one proud fact a page.** Of the year book: "MAKE THIS 10000x BETTER ... I LOVE IT ... read
  days one can be a lot better". The cover carried it; an inside page that read like a list of numbers let it down. Each
  page must be worth sharing alone: one number set big, one made picture that carries it, real things only. (Pip, 27 Nov
  2026)
- **An explore feature is a place to play, not a diagram.** A map of words drawn as a small chart was rejected: full
  screen, things that grow as the person adds to them, zoom out to see all of it, small puzzles, and no AI needed. (Pip,
  26 Nov 2026)
- **Use the surfaces the person already looks at.** The quiz on the Lock Screen and in the Dynamic Island was loved
  before anything inside the app was: practice comes to them. (Pip, 26 Nov 2026)
- **Use the character more, at real moments.** "Pip is not very much used in the app itself. So I want to use that":
  beside the books being read, behind the reader's name on the profile, at the end of practice, when a book is finished,
  on a gift. Still never on the working screen or as a progress bar. (Pip, 26 Nov 2026)
- **Features go in to be tasted, so build them to come out.** "Most of the things we are going to add in the app for the
  sake of adding them. And then, once I get a taste of it, I'll tell you which things are not very good." Each sits
  behind its own switch with one way in; cutting one removes its screens, code and map line in the same change. (Pip, 26
  Nov 2026)
- **Cut what sounds clever and nobody would open.** Listening to a list of words ("no one wants that"), a deck of hard
  words ("we did not really need it"), a classics collection ("not for Pip"), an admin switches screen ("what is
  this?"). Ask of each idea who opens it, when, and what they came to do. (Pip, 26 Nov 2026)
- **Only what the app can really do.** "Just make sure you are putting things that are doable." A screen that needs a
  server or AI says so, with what it costs; until that exists the feature is off and invisible, never a dead button.
  (Pip, 26 Nov 2026)
- **The paywall's world belongs to the paywall. One painted world a place.** Once one painted sky was loved it was used
  on the paywall, the practice screens, the profile and the account page alike, and the paywall stopped being special:
  "I'm loving this look but we need to lock in. And make the background different so it doesn't take spotlight from
  paywall ... be creative with Codex for other screens". Lock the look in as a family: every place has its own painting
  by the same hand (matte, soft, the same shapes) with its own time of day, palette and scene, and the paywall's is never
  used anywhere else. Working screens stay plain. Write the list of worlds into the design language. (Pip, 27 Nov 2026)
- **The profile is a button at the top right, not a tab.** Settings and the profile opened from
  the person's own round button; the tab bar keeps only the places of the job. (Pip, Nov 2026)

- **Creating never starts on a blank page.** "If we click on write script, it should never start
  from like a blank page, that is what we are eliminating." Gather their material first, then ask
  how to write it. (Comma, Nov 2026)
- **Context given once is never asked again, and the AI never writes blind.** "I already gave it a
  context and when I was borrowing the shape it was again asking me." (Comma, Nov 2026)
- **A choice made on the way in is the way; never ask it again at the end.** Starting from a template
  the person picked, the flow ended on "how do you want to write it?" with the template, "write it
  myself" and "I already wrote it": "I literally selected a reel ... it is again asking me ... It
  shouldn't ask, it's just directly should go into the writing mode." Skip the step, go straight to
  the work. (Comma, Nov 2026)
- **Dictation never loses words.** A pause wiped a whole brain dump in a shipped build. (Comma, Nov
  2026)
- **Drafts come back whole, and every version is kept.** "If we wasted credits on that, yes it would
  be better to keep it." (Comma, Nov 2026)
- **Moving between stages never re-runs the AI.** Re-running is an explicit button that says it
  uses a credit. (Comma, Nov 2026)
- **Show AI limits exactly, from the server's own numbers.** "IN SETTINGS ALSO WE NEED AI
  TRANSPARENCY A LOT. SHOW EXACTLY WHAT IS LEFT." (Comma, Nov 2026)
- **The owner's and testers' limits are lifted from the server, never in a build.** A daily cap that
  suits customers gets in the way of the people testing: keep a list of account ids in server config,
  have the one function that enforces the cap skip it for those accounts and the limits call report it,
  and have the app ask instead of counting to its own hard-coded number. Then nobody ships a special
  build, the list changes without an update, and everyone else keeps the cap. Prove it on the live
  server inside a transaction you roll back. "from server makes me and my tester have unlimited limit
  ... only me and my testers" (Comma, Nov 2026)
- **Don't give an early stage its own tab.** "The ideas should not have its own screen because I
  have to go to the ideas and then I have to put into the scripts." An unwritten idea is a draft.
  (Comma, Nov 2026)
- **Creation lives where the work lives,** not behind a global plus: "we can remove the plus icon
  cuz it adds no value." (Comma, Nov 2026)
- **Never mix unfinished drafts with ready work.** Status groups in one compact list, finished work
  in its own archive. (Comma, Nov 2026)
- **Get the manual basics working before AI on top.** Select, move, resize, delete: "I can't even do
  basic editing myself, let alone the editing from Claude." (CutRoom, Nov 2026)
- **Every AI button opens a prompt with what and where filled in.** "How does it even know where?
  I can't even prompt it there." (CutRoom, Nov 2026)
- **Delete is always visible, with Undo.** "I CAN'T DELETE DRAFTS." (Comma, Nov 2026)
- **Screens after onboarding are for using, not watching.** Make the core actions really work:
  "I can't even add the entry in my calendar." (Flamely, Oct 2026)
- **Typing never hides the tab bar, and every keyboard has an obvious way out that keeps the
  words.** A focus flag hid the whole tab bar the moment a field took focus, even with no keyboard
  up, and the idea composer's keyboard couldn't be closed; tab-bar visibility follows navigation
  depth (shown at a tab's root), the composer sits clear of the tabs, and switching tabs dismisses
  the keyboard and keeps the unsent words. "the keyboard is not closing on the ideas" (Comma, Nov
  2026)
- **A document editor may hide its navigation bar while typing, with one labelled Done right above
  the keyboard.** The first focus mode hid the bar with no obvious way back; Done clears every focus
  at once (a line and a heading can each hold it), works from a hardware keyboard, brings the bar
  back and shows no save popup, because words save as they're typed. "THE DONE PLACMENT IS SOO
  FREAKING WERIRID" (Comma, Nov 2026)
- **A writing screen is the page itself, edge to edge.** A rounded card floating on a patterned
  ground was rejected; the page fills the screen even when the text is short, its margin runs to the
  bottom, and the pattern stays off every writing screen (editor, free writer, AI draft). "MAKE THE
  SCRIPT WRITING SCNREE FULL PAPPER PLEASE" (Comma, Nov 2026)
- **A page's actions are small, labelled and on one line.** AI actions say what they do in words
  ("Refine with AI") beside the text, also while editing, because bare icons went unnoticed; a big
  "ready" checklist row became a small reversible toggle at the top, which never moves filmed or
  posted work back to writing. "THE WRIITNG OR REFEIREN WITH AI SHOULD BE OBVIOUS" (Comma, Nov 2026)
- **Never lock the editor while AI rewrites it.** Apply the result only to text unchanged since the
  request was sent, never to the line being typed, and let Undo bring the old text back without
  losing newer words. Locking manual writing during a refine was proposed and rejected, because the
  revision-checked merge already keeps newer words; a test types during a deliberately slowed refine
  to prove it. (Comma, Nov 2026)
- **When AI adapts a reference, the person can show the reference's line beside each new line,**
  part by part and even after a line is filled, with their own idea and context at the top. The
  match couldn't be judged until the original could be shown beat by beat. "clearly match line beat
  by beat" (Comma, Nov 2026)
- **Point at what to edit with a drawn hand, and let an empty new line clean itself up.** A "tap
  anywhere to change" caption wasn't enough; a drawn hand points at the line, tutorial style. A new
  empty line shows what to type and removes itself when left empty, a beat after focus leaves, so
  the tap that moved focus to the tool beside it still lands. "is there any way we can just use a
  hand icon" (Comma, Oct–Nov 2026)
- **A count on a button is a notification circle that appears only when there is something.** Posted
  showed a "0" in a different style from Drafts' red badge; both became real buttons in one style,
  the count shown only when it isn't zero. "posted are showing like zero" (Comma, Nov 2026)
- **Coming back to a list finds it as it was left, and a new item opens the group it lands in.** The
  open group, the search text and the filter survive Back (a rewrite lost the open group until it
  was restored), and capture opens the new item's group so it's seen arriving, not filed out of
  sight. (Comma, Nov 2026)
- **Finding ideas starts from a topic; a personal story is optional, never the gate.** Six fixed
  life-story prompts couldn't fit different lives, and someone without a story got nothing;
  topic-first angles (four shown, more on request, each opening to a short brief, kept once) work
  for anyone. "I need ideas from the niches that I worked in" (Comma, Nov 2026)
- **Capturing an idea asks for nothing but the thought.** No required title, category, format or
  date; organising comes later, in categories the person names when they want to. "add the
  categories if I want to, manually" (Comma, Nov 2026)
- **When the app can't do a step itself, hand over a list they can copy.** The app runs no live
  research, so after the AI's questions a specific research checklist can be ticked as already done
  and copied in one tap as a brief for their own assistant; the rest travels with the draft. "I want
  this list to be copyable" (Comma, Nov 2026)
- **Using an item never duplicates it;** it stays one and shows how many times it was used. Building
  from one idea once split it into several copies. "you use this idea one time, so probably show a
  number" (Comma, Oct 2026)
- **A step that needs another tab's content opens it as a sheet over the flow.** Borrowing from the
  library while working on an idea jumped to the Library tab and lost the place. "library should be
  open like directly here because we are following the flow" (Comma, Nov 2026)
- **A count opens what it counts.** An idea that said it had made four scripts didn't show them; it
  now lists each one, tappable. (Comma, Nov 2026)
- **Media at the top of a detail page introduces it; the title and tabs still show on the first
  screen.** A tall video header filled the first screen and hid the page, so it went square across
  the page. "TOP REEL CAN BE LITTLE SMMALER IN MY EYES" (Comma, Nov 2026)
- **A setting that changes an onboarding answer reuses that onboarding screen,** in an app frame,
  without the tab bar; settings had grown their own forms for the same answers. "the screens that we
  are confirming on the onboarding" (Comma, Nov 2026)
- **A share extension says what happened and gets every share to the account.** Sent at once when
  signed in, otherwise the moment the app opens, and a failure says why; a share that silently never
  reached the server read as a feature that didn't work. "I think Instagram sharing stuff is not
  working properly at the moment" (Comma, Oct 2026)

- **Work lists are one bar of tabs that opens on what needs doing now.** A home that split work into a chip for drafts
  and a two-tab bar for the rest read as two systems. One bar of three tabs (the ready-to-do stage first and where it
  opens, then drafts, then done), each with its count (the drafts count red like a notification), and the main create
  button in the centre of an empty tab's page, never pinned under the bar. "make it a 3 tab think ... tabs starts with
  to film and write script button must be incenter" (Comma, Nov 2026)
- **A picker for a person's own collections is a drop-down from the start.** Chips for series, folders or tags work for
  three and break at thirty; a field-like drop-down (None, each one with its count, New…) holds any number. "WE MIGHT
  HAVE ALOT OF SERIS OF CONTENTS" (Comma, Nov 2026)
- **One way in for one job.** An older screen that started a script from a library item, beside the newer "write
  script" flow, confused even the owner ("WTF IS THIS ?"). Every entry opens the same flow with its context filled in
  (the chosen item shown at the top, its option first at the decision step), so there is one flow to learn and fix.
  (Comma, Nov 2026)
- **Settings keep only what a person needs.** Rows that repeat another screen (restore purchases when the subscription
  page and the paywall have it), pages about concepts the product dropped, and anything for a feature this release
  doesn't have read as junk. The setting for an onboarding answer reuses the onboarding's own screen, without the tab
  bar. "REMOVE USELESS STUFF FROM SETTING" (Comma, Nov 2026)
- **Settings put each thing in one place, in sections a person can scan.** Privacy sat under its own row and again
  under About: "If I click on about, I can still see privacy policy ... why would we have double privacy policy ... a
  section better section-wise." The grouping that worked: Account; Preferences; the personal questions (optional);
  Progress; Help and about (Help, Feedback board, About); Your data (Export, Privacy, Delete). Privacy holds the short
  promises, the analytics switch and the policy; About holds the version, terms, credits and licences. After regrouping,
  list every row and link and check that none repeats: each link exists exactly once. (Comma, 20 Dec 2026)
- **A settings top the owner loved: the person, then their week.** Their name set big behind the app's character on a
  small painted stage (a tap on it, or on the pencil, renames it), "since <month>", three counts each with a picture,
  and a "This week" strip. Help answers before it asks: one search, quick answers that open in place with "Did this
  help? Yes / No", guides with pictures, and "Write to us" last. (Comma, 20 Dec 2026)
- **Say a weak result kindly, and turn it toward the person.** "Not an outlier" or "0.6x their average, so it didn't
  stand out" reads as a verdict on what they liked. Say it didn't take off for that creator and the format can still work
  for them. "We need to politely tell them" (Comma, Nov 2026)
- **When work someone asked for is done, the next open says so.** A sheet with what finished, each one a tap away, the
  push opening the same place, and the data it points to refreshed first; never make them go and check a list. "I do not
  get that pop-up when open the app ... We did that for you" (Comma, Nov 2026)
- **Nothing the person made or paid for disappears on Back or "another way".** A pasted draft survives Back; a second AI
  version sits beside the first, never in its place. "Is the data safe? ... it doesn't mean that you delete the one that
  he spent credit on" (Comma, Nov 2026)
- **Back from where a multi-step sheet sent you lands on the step that sent you.** When a sheet closes into a page (pick an
  example, a blank page), Back past that page reopens the sheet on the step that asked, with every answer still there;
  a blank page left untouched becomes the draft again. Closing the sheet on purpose says where the work went ("Saved
  to Drafts"). The data being safe in a list is not enough: if the person can't see it, to them it vanished. "I click
  back, it vanishes everything that I said ... it should bring back to that specific point" (Comma, Nov 2026)
- **An AI that writes on its own learns from many examples and copies none.** With no example chosen, write one strong
  original draft in the format the person picked, drawing on the structure of several examples, and say which format it
  used. Three drafts that each follow one creator read as copying. "It should learn from them ... it should not copy
  them" (Comma, Nov 2026)
- **A checklist is two short lists.** Claims to check before saying them, and what to get right on the day. Anything
  generic or long goes. "Checklist is supposed to be a really nice shorts list" (Comma, Nov 2026)
- **A stage changes when the person says so, and everything opens from every stage.** The first take makes a script
  Filming; Filmed waits for their Done; a filmed or posted item still opens to read it or film again. "It's not filmed
  until I mark it done ... I can't even open it" (Comma, Nov 2026)
- **Every take shows its frame.** A list of recordings without thumbnails can't be told apart. (Comma, Nov 2026)
- **A take that isn't a video still looks like a take, and every action on it works.** A voiceover gets its own tile
  (what it is and its length), never a dark empty frame; Photos takes only pictures and video, so an audio take saves
  through the share sheet or Files and isn't offered Save to Photos. A button that silently does nothing is a bug.
  (Comma, Nov 2026)
- **A picker of kinds fits one screen.** Story, opinion, how-to: aligned rows, a few words each, the app's own icons, no
  scrolling. (Comma, Nov 2026)
- **A prompt the app hands over is shown on the page, with Copy under it, never only a Copy button.** People
  won't paste words they haven't read. (Comma, Dec 2026)
- **An editing prompt built from someone else's video gives its idea, look and rhythm, never its clock times.** The
  user's footage runs differently, so "cut at 2.0 s" defeats the point. Say how fast it cuts, where it holds and how
  it spaces things, then tell the editor to fit the cuts to the user's own footage and words. (Comma, Dec 2026)
- **When a breakdown of a video names its song, link to the song, never host it.** Identify it from the audio
  (Shazam-style), show title and artist with a link to it on YouTube, and show nothing when no match is found. A copy
  of the music on your own servers is the biggest copyright risk in the whole system. (Comma, Dec 2026)
- **A lookup shows what was tapped, and says how it relates to the entry.** Tapping "thought" opened the card for
  "think": "it's supposed to show, like, oh, this is the second verb of that". The card keeps the form as printed and
  names it ("thought", then "verb · past tense of think"); it never swaps in the base word silently. (Pip, 22 Dec 2026)
- **A camera that reads marks nothing until a tap.** Words lit up while the reader aimed, and after a photo every word
  had a box: "I can't even see what I'm trying to see"; a round later, "it's highlighting words when I'm pointing toward
  it ... It should not highlight regardless ... it gets really confusing to take a line". Now aiming lights nothing, a
  tap catches the word under the finger, and the page after a photo stays plain. From the same rounds: the camera
  starts at 1x and zooms only on a pinch, never by itself ("I did not like the ... two X zoom"), and a frozen page says
  what to do next ("Paused · tap a word"), because a bare Pause was "a really nice effect ... just not very
  intuitive". (Pip, 21–22 Dec 2026)
- **Where the app's own data has no answer, the AI's answer comes by itself.** A word the dictionary lacked showed a dead
  "no entry" card, and the owner had asked for the fix again and again: "I asked this like 80 times now". Now the AI's
  entry fills in automatically everywhere a word opens, the onboarding's try-it included. Only the one-time AI
  permission stands between; after a no, the card shows a plain Ask button. The AI's actions on a word are rows to tap
  (use it in sentences, what it could mean in this context), none repeats what the card already says, and they are on
  every page that shows the word. The free tier has no AI, missing entries included. (Pip, 20–21 Dec 2026)

## Porting to native

- **Port UI and motion first, one section at a time; wire services last.** "For all the
  technicality ... we will leave that out for the last." (Flamely, Oct 2026)
- **A debug test bar to jump, replay and loop, never in a build anyone uses.** "In simulator I was
  able to jump between the different screens, that is the most turning point"; later "remove any
  sort of these settings bars." (Flamely and Comma, Oct–Nov 2026)
- **Controls identical to the board's, measured, not eyeballed.** "Button isn't identical." Copy
  the computed style. (Flamely, Oct 2026)
- **Every animation approved on the board reaches the app.** "I'm still not able to see the
  animations that we made on the browser in the app." (Comma, Nov 2026)
- **Native chrome for navigation.** The platform's own tab bar, sheets and alerts: "I wanna keep
  iOS native navigation, the liquid glass one." (Flamely and Comma, Oct–Nov 2026)
- **Support is a help window, not a policy page.** Questions down the left, the open answer on the
  right (a one-line answer as its title, then the detail, then one reassuring note); on a phone the
  same questions open in place. Write each as a `<details>` so it works without script and links by
  id (`/support/#cancel`), and put "email us" and "ask for a feature or report a bug" above it. The
  support page and the public feedback board share one header with two tabs. "I have a feedback
  board ... really nice-looking support sections ... make it for this one as well." (Comma, Nov 2026)
- **The app's guides are generated from the website's help pages, never written twice.** One build script turns the
  site's help pages into the in-app guides, so the two can't disagree. Three rules ride on it. No price or trial length
  in any doc (they change, and the store shows them: the same reason the board reads prices from one table), with the
  build's check failing if one creeps in. A link inside a guide opens the named screen in the app, not a web page. And
  a wrong fact is fixed on the website first, then the guides are rebuilt, never patched in the app alone.
  (Comma, 20 Dec 2026)
- **A board that was built is not a board that works.** Ship the backend with the page, then post,
  approve, vote and unvote from the real page, and delete the test rows; an undeployed board on a
  live site just says "Could not connect". (Comma, Nov 2026)
- **In SwiftUI, a context menu on a whole row takes the long press from any drag inside it.** Give
  each hold its own target: a row-wide menu swallowed the reorder gesture in the first native check,
  so the menu moved to the heading, and once holding the item meant "move", delete became a drop
  zone at the bottom with Undo. (Comma, Nov 2026)
- **An in-app drag carries a private type only the app accepts.** Otherwise text dragged in from
  another app can reorder the document, and the app's own drag payload can be dropped into a text
  field. (Comma, Nov 2026)
- **A collapsible group's open state belongs to the screen that owns the list, not to the row.**
  State kept in the row dies with it when its last item is deleted, so Undo brought the item back
  into a closed group; owned by the parent, delete then Undo leaves it open. (Comma, Nov 2026)
- **Fast taps never land on two screens.** Ignore a move asked by a screen that is no longer
  showing, let the screen fading out take no taps, and drop a second move within about 280 ms unless
  it is one intended double step; without this, a quick double tap moved two screens at once.
  (Comma, Oct 2026)
- **A second tap on a row while it opens never opens it twice.** Every push goes through one function
  that refuses the route already on top, so a fast double tap can't stack the same screen on itself.
  Inside a choreographed screen, the tap that moves on plays the rest out fast before the next screen
  starts (see ungenerated-motion, gestures). (Comma, Nov 2026)
- **Port the font weight the browser drew, not the number in the CSS.** The browser snaps a weight
  to the cuts it loaded: 650 rendered as Bold and 900 fell to ExtraBold because only 400–800 were
  loaded, so the app uses those same static cuts. (Comma, Oct 2026)
- **Keep a video's poster under the player until its first frame is drawn, and drive its rate from
  the scene clock.** The poster covers the empty layer while the clip loads, and a rate of 0 when
  the scene pauses lets the test bar's pause and slow motion hold the video too. (Comma, Oct 2026)
- **Decoration never takes a tap or sits over a control.** A section's glow reached over the search
  field above it and swallowed its taps, the paywall's hero covered its close button, and a flying
  character had to be kept clear of "No thanks"; turn hit-testing off for anything that only
  decorates, and tap every control in the played flow after placing decoration. (Comma, Nov 2026)
- **Use the platform's real glass on floating controls only, one control at a time.** Content keeps
  the app's own surfaces, older OS versions get a material fallback and Reduce Transparency a solid
  surface; interactive glass on the tab container let a tab tap reach the content underneath, so
  each control keeps its own glass and hit region. "include the actual liquid glass integration into
  the app" (Comma, Nov 2026)

- **The opening's problem includes the AI shortcut.** If the app helps people write, the pain isn't only the blank page:
  many already ask a chatbot and get the lines everyone says. Show both on the same page, one after the other, so the
  ones who already use AI see why it fails. "call a chat GPT, make me a script and it will write a really shit script."
  (Comma, Nov 2026)
- **Waiting on AI is never a still screen.** Even a fast model takes seconds; in the onboarding show the app's own
  working state (the light, the character, short honest status lines), and hand off without a blink when the answer
  lands. "It is like looking like a very weird pause, a big pause." (Comma, Nov 2026)
- **A topic question is one thing at a time.** Not a wall of tag pills plus sub-tags plus a free-text box: pick the
  topic, then the screen becomes only its parts (or a strip you swipe with the pick shown large). "These tabs don't look
  good ... it's too much going on in this screen." (Comma, Nov 2026)
- **A one-time offer is a moment.** It lands with confetti and particles, the character arrives and stays put (a loop
  drifting across the sky reads as weird), and the price billed is the largest number on it ("free" only for a real
  trial, never for a discount). "I was expecting some confetti ... crazy particles. Our character looks so weird, it's
  like floating." (Comma, Nov 2026)

- **Setup before the account, the paywall last.** Let people set the app up (share, reminders, widget, voice) before
  asking for an account, keep everything on the phone and sync it at sign-in, then end the onboarding on the paywall.
  "Shift the whole setup stuff on top of ... account ... we probably ask them paywall at the end." (Comma, Nov 2026)
- **"I already have an account" is a paywall door.** Signing in from the opening must check the subscription and land a
  non-paying account on the paywall, or a hard paywall has a free way in for anyone who ever made an account. (Comma, Nov 2026)
- **How-to steps show one actual phone, the same way every time.** Sharing, the widget, reminders and connecting each play
  on the same device frame, with a finger, a tap and Done; no step list or small notes around it. "I like the phone stuff,
  honestly. Tap done and all that nicer stuff." (Comma, Nov 2026)
- **No bold accent subtitle under a heading.** If a line is truly needed it is quiet ink, regular weight; usually it goes.
  "Why is this orange stuff?" (Comma, Nov 2026)
- **An optional "teach it your voice" step says what happens and why at a glance**: one plain question, tap to talk,
  transcribed on the phone, Skip. "Want drafts that sound like you" alone left the owner confused. (Comma, Nov 2026)
- **A "use it inside your AI" setup step is honest about the tap.** Claude and ChatGPT can't add a connector from a link
  yet: copy the address, open the connector settings, say where to paste; show the step only to accounts that can really
  connect. (Comma, Nov 2026)
- **"One tap to connect your AI" has to really add it.** A screen that copies an address and opens settings reads as
  broken ("I see nothing"). Use whatever really pre-fills the target app's add-connector box (check what exists today;
  for Claude a `customize/connectors?modal=add-custom-connector&connectorName=…&connectorUrl=…` link opens it filled in,
  undocumented), let the app icons themselves be the buttons, and say only the one step left there ("tap Add, then
  Connect"). Then check it where the person looks: install it on their machine before saying it works. (Comma, Nov 2026)
- **Ask for a permission before the sheet closes, never after.** One tap that closed a sheet and opened a page on another
  tab left that page to ask for the AI permission mid-transition; the permission sheet couldn't show, read as a no, and
  the page said "I couldn't write it just now" to a new user who had done nothing wrong. Ask inside the sheet first (the
  way every other AI step in it does), treat a run cancelled by navigation as no failure, and test the path through the
  sheet on a fresh install, not only the page on its own. (Comma, Nov 2026)

## Voice and recording

- **Talking is tap to start and tap to keep, never hold to talk, and a pause never ends it.**
  Holding a button while thinking aloud was awkward, and a step that moved on when the voice stopped
  felt rushed. When they stop, wait for the recogniser's last words (up to a second behind; cap the
  wait near 1.5 s): judging at the instant the finger lifted, the first build said "Didn't catch
  that" to someone who had just spoken. "it should be click, and I can just speak at the bar"
  (Comma, Oct–Nov 2026)
- **Speech recognition uses the phone's own language variant, never a hard-coded one.** Pick the
  device's English (UK, India and so on) or US English, on the device when that variant can run
  there and over the network otherwise; fixed to on-device US English, every mic worked in the
  simulator and fell back to typing on a phone set to another English. "microphone is generally not
  working at all" (Comma, Oct 2026)
- **When voice can't work, say which thing is in the way and offer typing.** Name it (microphone
  off, speech recognition off, the system's Dictation off under Settings › General › Keyboard, no
  recogniser for the language, no sound for three seconds) with Settings one tap away and typing
  always there, and stop retrying once the recogniser ends three times in a row at once. Every mic
  screen in the first phone build failed quietly. (Comma, Oct 2026)
- **A voice-following prompter moves on heard words, never on a timer, and never waits on a missed
  word.** The next script word moves it on; it jumps ahead only on stronger evidence (a long word,
  or the next heard word agreeing), far only when several words in a row agree, and never back by
  itself; numbers match spelled out ("8" and "eight"), contractions count as one word and common
  homophones match. The first one waited on a missed word until it was said again. "it's supposed to
  follow by words, not like automatically do them" (Comma, Oct 2026)
- **Keep the screen awake while someone reads or records from it, and only then.** The prompter
  dimmed and locked mid-take until the idle timer was switched off for as long as it is up. "the
  screen keep dimming off" (Comma, Oct 2026)
- **A recording is saved exactly as filmed.** The app's own words (script, captions, transcript)
  help while filming and are never burned in or laid over the playback. "That transcription is only
  for us." (Comma, Oct 2026)

## Learning and practice

- **A learning tab makes people do the skill, not study facts about it.** The first course taught
  how videos are built and nobody said a word; it became speaking practice (a one-minute topic
  roulette, a story from three words, explain it simply), where every lesson has them speak.
  "actually helping them to speak out speak better, articulate better" (Comma, Oct–Nov 2026)
- **A learning path is only as good as the practice inside each step.** The path was rebuilt while
  its lessons stayed the same, and a prompt plus a timer wasn't enough either; each step needs
  several attempts with one named change per retry, and a dozen sessions that teach beat a long road
  of empty nodes. "It is just simply not giving enough practices" (Comma, Nov 2026)
- **Practice stays practice.** Every speaking exercise can be filmed with the app's real camera and
  saved only when asked; a practice take never becomes a draft, and carrying its text into real work
  is an explicit action. "there's always a film button" (Comma, Oct–Nov 2026)
- **Practice feedback claims only what the app really measured.** The one-minute timer pauses when
  the app goes to the background and says so; there is no score and no claim about what was heard; a
  refused microphone is never shown as a failed skill; and a filler-word count waits until the
  phone's transcription is known to keep "um" and "uh". (Comma, Nov 2026)
- **Gamification stays calm.** Points only for real milestones (a take, a post, a lesson, a practice
  round), none for writing, catching ideas or opening a page, and writing keeps the streak quietly;
  a league, if there is one, lives on a profile-type screen off the main pages and never shows
  made-up people as real, which a pre-submission audit flagged as an App Review risk. "it's giving
  me XPs for writing" (Comma, Oct–Nov 2026)
- **Every day of a learning road is the practice itself, on the screen the store shows.** Quiz screens (multiple
  choice, put-in-order, pick one) felt like homework next to the store screenshot of a person practising out loud.
  Each day is one exercise on that same screen (the day's skill in one line, a topic, a timer, start), and finishing
  it is the lesson; free practice stays one tap away and must fit the width (a chip cut off at the edge reads as a
  bug). "NOT THESE MUTLIPLE QUESTION SHIT" (Comma, Nov 2026)
- **Rewards are for milestones people are proud of.** Daily quests for small things (spot three, finish one, film
  one) cheapen every reward. Achievements are real milestones in tiers (10, 25, 50, 100 scripts; 10, 25, 50 videos
  filmed and posted; 30- and 100-day streaks), shown as a moment (the paywall's sky, the mascot presenting the
  nearest one with its progress), and a stamp not earned yet is a "?" with no name, so there is something left to
  discover. "PLEASE DONT GIVE AWARD ON SIMPLE THINGS ... MINI VERSION OF PAYWALL" (Comma, Nov 2026)

## Connecting the app to an AI assistant

- **The connection looks like the app at every step, or it reads as a scam.** A working, standards-correct connector
  still felt fake to its owner: a developer's free subdomain in the address bar, a bare sign-in page with the brand as
  plain text, the auth server's random address on the identity provider's page, and a consent page written as a
  security warning ("the app chose this name itself", "this address is a program on this device") for assistants the
  app knows. Serve it from the app's own domain, in the app's look, name the assistant with its real icon (recognise
  the known ones by their verified return address), and keep the warnings for unknown apps only. "ITS TREMENDOUSLY
  WEIRD AND SCAMMY" (Comma, Nov 2026)
- **In the app, the person picks their assistant by name, then taps Connect.** Icons alone were unclear; two named
  choices (Claude, ChatGPT) under a phone that shows the app working inside the picked one, and one button that says
  which ("Connect Claude"). "SELECT THE CLAUDE AND CHATGPT NOT THEIR ICON ITS VERY UNCLEAR" (Comma, Nov 2026)
- **List the connector in the assistants' own directories before promising "one tap".** A listing gives the trusted
  front door (the app's name, icon and a Connect button inside the assistant); the directories review the sign-in
  pages, want a setup page, a privacy page, support and an icon, and need a reviewer login. Sign in with Apple can't
  be shared with a reviewer, so a second provider (Google, with a dedicated reviewer account on a comped plan) is part
  of the listing work. (Comma, Nov 2026)
- **The day a directory listing is live, every connect button opens the listing, and the custom-connector link goes.**
  A pre-filled "add custom connector" form is a stopgap while the listing is in review; once it's published, the owner
  reads it as a workaround ("why are you using any custom connector? ... we have my published application"), and the
  connection shows as Custom instead of the app's named card. Swap it everywhere at once: the app's buttons and Copy
  link, its demo of what happens next, the website's connect and help pages, and any short redirect. Claude gives a
  listed connector a permanent page (`claude.ai/directory/connectors/<slug>`); ChatGPT's app page is
  `chatgpt.com/plugins/<id>`. Keep those behind your own short address (`/connect/<assistant>`) so the next move needs
  no app update. A plugin and its connector are two listings in Claude's directory by design: pair them in the
  developer portal. An `icon` in plugin.json isn't a documented field, and Comma's plugin listed with a blank picture
  while its connector showed its icon: look for the picture in the portal.
  (Comma, Dec 2026)

- **Approved is not published, and publishing opens the door to strangers.** An assistant directory's approval waits
  for the owner's Publish. Before pressing it, walk the path a stranger takes from the listing: no account yet, no
  subscription, a different sign-in than on their phone. If any of those ends on "not available yet", the listing turns
  away the people it brought. "We got MCP approved on ChatGPT" (Comma, Nov 2026)
- **Two accounts meet only on the app's own sign-in page; never match them by email.** The assistant's account (any
  email) and the app's account (a hidden Apple address, a Google one) are joined by the connector's sign-in alone. Show
  whose account it is before Allow (the name, what it holds, how they signed in), warn when it is brand new and empty
  ("is this the account on your phone?"), and offer "use a different account": a person who signs in another way lands
  in a second, empty account. "My account on the Comma could be potentially Apple login, but the authentication of the
  ChatGPT is different accounts" (Comma, Nov 2026)
- **The connector's sign-in says whose sign-in it is before any button.** Someone installing a plugin in an assistant
  expects one "authorize" step; a bare "Continue with Apple" under "Connect <assistant>", with the account explained only
  in small print, reads as a strange second login. Open on "Sign in to your <app>" and "Use the same sign-in as the
  <app> app on your phone", then the same ways in as the app (Apple and Google, never just one). "It asked me to
  continue with Apple. What ... was that supposed to mean?" (Comma, Nov 2026)
- **A connection lasts while it's used.** A fixed 30-day grant quietly disconnects everyone each month; renew it on every
  use and end it only when the person disconnects, deletes the account, or leaves it unused for a long stretch (90 days).
  Check the subscription on each call instead of ending the connection. "Connection should never die after 29 days"
  (Comma, Nov 2026)
- **The connector's address is permanent; the website can move.** The server's URL is inside every token, the sign-in
  server's identity and every directory listing, and a redirect can't carry a sign-in to a new host, so moving it makes
  everyone reconnect and needs a new listing. Give it a hostname you will keep before strangers connect; the marketing
  site can change domain any time, with redirects for the pages old app builds still open. "Later down the road, I want
  to have its own website" (Comma, Nov 2026)
- **If the connector must move, both addresses answer.** One server serves the old and the new address (one sign-in
  issuer per address, the same accounts and data behind both); the listings point to the new one; the old address is
  never switched off, so nobody connected is cut off; people move when they next connect, and the old listing is
  unpublished once it's empty. "You need to think of a migrating plan later down the road" (Comma, Nov 2026)
- **List everything the connector does, in the words people ask, and what it does beside partners' connectors.** People
  connect for a list of jobs (make, research, edit, save, find), not for "tools". A partner's connector in the same chat
  can carry out the app's plan (an editor's connector doing the cuts the app describes), but check what each partner
  really exposes before promising it: Instagram's API posts reels for business accounts and edits nothing; video editors
  (Descript, Kapwing, invideo) are the ones that edit. "If the Instagram MCP server is connected, it can also edit
  videos" (Comma, Nov 2026)
- **What changes often lives in what the server returns.** Writing rules, formats and limits served by a guide tool can
  change any day; tool names and descriptions are rescanned by the directories; the listing's links, logo and skills go
  back to review. Keep the reviewed parts stable and the behaviour in data. (Comma, Nov 2026)
- **New tools go to a second server first.** Changes to a listed server go live after the directories' automatic scans,
  so try them on a staging copy added beside it (a custom MCP server in ChatGPT, a custom connector in Claude). "I want to
  start testing them before I ship it" (Comma, Nov 2026)
- **Offer fixed client identities, or registrations pile up.** With dynamic registration only, an assistant can register
  a new client on every fresh connection and a storage cap fills on launch day. Advertise Client ID Metadata Documents for
  the big assistants and keep dynamic registration as the fallback. Explain the cap in people's terms ("1,000 apps
  connected at the same time") and say it's your code's number, not the host's plan: "I'll upgrade the hosting by then"
  wouldn't lift it. (Comma, Nov 2026)

- **Built feedback leaves the board at once.** As soon as a note is built, delete it from the board's notes, side by side
  with the work; re-read the notes first and delete only the ones actually built (a new note can arrive while you work),
  keeping a backup. "Please implemented feedback should be removed from the notes ... always clear feedback on board side
  by side as soon as possible." (Pip, Nov 2026)
- **No "whole part" cards on the board.** A card that plays a section's screens in a row duplicates Play the flow and
  slows the board. "Remove the screen where it shows full flow, that is not needed." (Pip, Nov 2026)
- **The board is still by default.** Dozens of moving phones make it slow: every card is a picture of its screen, a
  Still/Moving switch plays them all, and each card has its own play button that shows that one screen big and moving.
  The switch is the board's, never the app's Reduce Motion, or the phone build goes still too. "Make the screen still
  with no motion cuz it makes things slow ... on each screen there should be an option to see that specific screen fully
  in motion." (Pip, Nov 2026)
- **A screen that teaches never moves on by itself.** The opening film and the story stop at the end of each beat with
  Continue; a tap at a pause goes on, a tap while it plays runs it at twice the speed to the next stop, never skipping.
  A scene that starts at a pause starts past it. "Take nice pauses on screens where we are educating, don't auto move,
  take Comma's philosophy: tap to 2x the screen speed." (Pip, Nov 2026)
- **No mascot inside the questions; the mascot is the progress bar.** He crawls along the top as the questions go, so
  the answers have the whole screen. (Pip, Nov 2026)
- **Ask only what changes the plan, the way the person would say it.** A question the story can assume goes ("remove
  this"); a this-or-that duel becomes one grid of categories ("only take categories, we don't need this selection");
  languages are many, not one ("people can speak multiple languages"); ask about their experience, not a label
  ("while looking a word up, do you get distracted?"). After changing the options, check Continue is still on screen.
  (Pip, Nov 2026)
- **Answer cards wear the app's colours.** Time-of-day bands in generic sky colours "don't match my app's branding":
  tint them from the accent and the gold, deepening to night. (Pip, Nov 2026)
- **No consent screen and no camera ask up front.** Analytics are on with a switch in Settings (the owner's call), and
  the camera is asked for when the reader first points it at a page. Hard paywall; one exit offer (two weeks free) with a
  real timer. (Pip, Nov 2026)
- **A "you forget it" beat shows what was found before it fades.** The search finds the meaning under the word; then
  word and meaning fade away together as the weeks go. "Show the meaning at least, and both word and meaning kinda fade
  away." (Pip, Nov 2026)
- **End the opening on the promise, in the product's own medium.** Not a fill-in card with a dashed box: the kept word
  flies out of its book into the blank in a line of a book page and a highlighter marks it there, as the first scene
  marked it. "Any creative direction we can take here?" (Pip, Nov 2026)

- **A question with one answer moves on by itself.** Tap an answer, a short beat (about a third of a second, longer when
  the screen animates the answer, like a month filling) so the pick is seen, then the next question. Continue stays only
  where several answers can be picked, or something is dragged or typed. A newer tap inside the beat restarts it; leaving
  the screen cancels it, so one tap never moves two screens. "Click should automatically continue ... continue is for
  continue thing" (Comma, Nov 2026)
- **Borrowing copies the format, never the source, and any idea fits any format.** Each template carries a one-line
  "best for" written from its structure ("three picks you'd recommend"), shown on its page and in the borrow sheet, so
  people choose well. But once they've chosen, the AI bends their idea into that format: a three-picks reel becomes three
  picks inside their topic (their own thing first, real subject knowledge for the rest), and at high closeness the
  source's hook pattern carries over ("3 Books That Will Permanently Alter Your Brain Chemistry" becomes "3 Doughs That
  Will Permanently Change Your Bread"). Never tell them the format doesn't fit: a "this reel suits a different kind of
  video" note read as a cop-out. "YEAH BUT ITS FORMAT COPYING NOT REEL" (Comma, Nov 2026)
- **While the AI writes a whole page, the light runs round the page.** The same running edge used on a card in the
  onboarding goes round the page's edge inside the app too, gone the moment the text is done or fails. Users notice when
  the signal they learned disappears: "why did we remove ... this bar going around even in the scripts" (Comma, Nov 2026)

- **No vague "Refine with AI" in a writing editor.** A button that rewrites a line or the whole script with no say in what
  to change reads as random; the owner removed it. Writing help belongs where the person states what they want (a new
  take from their notes, one line from what's around it). "It is very uncontextual what we need to refine" (Comma, Nov 2026)
- **A page's actions are one row of equal tiles.** Original, Mark ready, Checklist, Notes: the same size, an icon over its
  word, never a text link, a capsule and a list row side by side. And never reuse an icon that means another feature (a
  checklist icon on the shot list made the owner look for the checklist there). "Really nice little icons, very aligned
  icons" (Comma, Nov 2026)
- **A list the AI made for them keeps its own door.** A checklist people liked in the writing flow must stay reachable
  from the finished page, with its ticks; each thing to film names its kind of shot (talking head, B-roll, screen
  recording, hands, voiceover, text on screen) and one detail that helps them film it. A shot list borrowed from a
  reference shows the reference's own frame per shot. (Comma, Nov 2026)
- **Deleting the app must sign people out.** iOS keeps Keychain items after an app is deleted, so a reinstall found the
  old session and skipped the sign-in screen, which read as "it signed me in by itself". On the first launch of a new
  install (UserDefaults empty, since a delete wipes them and an update keeps them), delete the stored session; keep
  anything meant to survive a reinstall (an anti-abuse timer) under its own key. "It auto signs me in with Apple ID on my
  phone, why?" (Comma, Nov 2026)
- **A story screen moves on only from its button.** A tap anywhere may hurry the animation and bring Continue in, never
  move on: taps meant to speed things up carried people past screens. "In story tapping on screen shouldn't auto
  continue" (Comma, Nov 2026)
- **Build the ways people tell you things before launch, not after.** From the first release: a one-tap rating under
  every AI result (good, or needs work with reasons), a one-tap "why" when someone cancels, a feedback board linked
  from Help, and every answer saved where the owner reads it each week. An app that launches without them ships blind:
  the owner has subscribers and no idea what they think. "We're not taking enough feedback from users" (Comma, Nov 2026)
- **Most cancels happen outside the app, so catch them there too.** Turning off renewal in iPhone Settings tells the app
  nothing unless the subscription service's webhook does: store that, and on the person's next open ask why in one tap,
  then show the one real offer. "If they cancel from the app store, there's no way for us to know ... I have no data
  on that" (Comma, Nov 2026)
- **Cancelling inside the app ends on a designed screen.** Pro until the date, what stops then, the character's sad mood
  and a warm way back that opens the store's own sheet; never a bare "Subscribe again" button. "It doesn't really show
  anything ... that's supposed to happen in a very nice way" (Comma, Nov 2026)
- **An assistant connector is paid per call, not at the door.** Anyone can sign in and connect, a free trial included;
  every tool call checks for an active subscription and, without one, answers with what the subscription gives and where
  to get it. No free taste until the owner knows how people use it. "We put check on the ... call itself: without active
  subscription you can't use this" (Comma, Nov 2026)
- **A connection ends with what it gives.** Each use renews it; it ends after a stretch unused (60 days), when the
  subscription ends, or on disconnect, never on a fixed date while it's in use. A connection that keeps going while giving
  nothing is pointless. (Comma, Nov 2026)
- **The person's own assistant spends its own usage.** Inside ChatGPT, Claude or Codex, the writing, the research (deep
  research, visuals) and the planning run on the person's assistant and its limits; the app's server only serves its data
  and saves. Requests that cost the app (a breakdown, a render) count against the same daily limit as in the app.
  (Comma, Nov 2026)
- **The connector knows the whole path.** From a saved script it can find the reel it borrowed, what was filmed, and go on
  to editing that same video, always on the person's own topic; editing help shows the reference's own frames and speaks
  to the editors people use, including the ones with no API (step by step). (Comma, Nov 2026)
- **What people film never vanishes.** Keep each take's record with the data that syncs (when, how long, how far it got,
  the photo library's id), save the clip to their photo library too, and when the file is gone show the take as gone
  instead of dropping it. Deleting and reinstalling the app must bring every take back. "If I delete app and reopen or
  delete video, [it] doesn't show [anything]" (Comma, Nov 2026)
- **The top of a library is fresh and theirs.** Lead with what's new, weighted to the format this person makes most (their
  onboarding answer, then what they've written and filmed), never the same most-prolific creators on every visit.
  (Comma, Nov 2026)
- **The writer reads the format from what they typed.** They say "talking head": write a talking head, don't ask. Ask only
  what the input can't tell. With no context at all, write something creative and strong: an empty request is a call for
  creativity, never for a placeholder. (Comma, Nov 2026)
- **A result the system won't keep still has a way forward.** Kind words about why it isn't in the shared library, plus
  "do it anyway" for that one person. (Comma, Nov 2026)
- **Picking a thing is the choice.** When someone starts from one specific item (a template, a reel, a preset), nothing
  afterwards asks which way they want to make it, and no "or do it another way" links sit under it. Ask about their idea
  if you must, then go straight to the result. "He's literally selected ... It should not ask" (Comma, Nov 2026)
- **Say it when their request is done.** Work the app did for them while they were away is announced on the next open,
  as a banner that opens the result, and the notification's tap opens the same place. Never make them go and check a
  list. "I do not get that pop-up when open the app ... We did that for you" (Comma, Nov 2026)
- **A finished thing never reads as empty.** A row that says "ready" has its content before it shows a count or opens:
  fetch first, and until then say it's ready without a number. Never "0 items" or "missing" for something that exists.
  "A new breakdown can never show zero" (Comma, Nov 2026)
- **A no is said kindly, in the app's own words.** When the product turns down what someone asked for, never show the
  internal label or its numbers ("not an outlier", "0.6x the average") and never a raw error. Say what it means for
  them and what still works. "Kind words, please add kind words, that is really important" (Comma, Nov 2026)
- **What they made still shows when its file is gone.** After a reinstall or a deleted video, the record stays in the
  list with its picture and a plain "not on this phone", never an empty screen that reads as nothing made. Bringing the
  list back across installs means saving the records with the account, not only the files. (Comma, Nov 2026)
- **An important optional step comes after the paywall, and comes back once.** If they skip it, put it in front of them
  one more time on a later day, on a quiet first screen, then leave it in settings. Never a third time by itself.
  "If they didn't accept that, we probably have to show this again" (Comma, Nov 2026)
- **Back returns to where they came from.** A screen opened from a sheet goes back to that sheet, with what they typed
  kept, not to the list underneath with the sheet gone. (Comma, Nov 2026)
- **A cancel offer leaves nothing free, and its terms name the day the money is taken.** Some people cancel only to
  collect offers: "If we are giving them offer, we are taking money immediately". On iOS the store can't bill an offer on
  the plan they're on before their next billing event (the renewal, or the end of the free trial), so the honest form is
  one payment for the whole offer on the date the offer names, shown once per person; billing today takes a plan switch
  and only charges someone who has already paid (the payments audit's lessons have the rules). (Comma, Nov 2026)
- **The reason is kept whatever they do next.** Send the answer the moment it's picked, before and apart from any offer,
  and ask the same question wherever they cancelled: in the app, or once on the next open after a cancel in the store or
  the phone's settings, with a way to say not now. "be able to see their feedback regardless" (Comma, Nov 2026)
- **Each assistant's button lands on the app's own listing, never the directory or the assistant's home.** A button that
  opened the whole plugin directory, and one that opened an assistant's phone app where adding a connector is still in
  beta, sent the owner back eight times in two minutes with nothing connected: "if I click on it, it's supposed to take me
  [there]". Link the listing itself (a plugin page link opens the assistant's phone app on its page); one directory that
  serves two assistants is one choice ("why the fuck the Codex and ChatGPT is different"), with the second's install as a
  detail after it; where adding only works on a computer, say so before they leave and hand the link over (share sheet and
  Copy link); say "connected" only once the account really lists a new connection, checked when they come back; and keep
  one place in Settings to see, disconnect and add assistants. Prove it end to end with a scripted sign-in on a test
  account, then once with the owner's own. (Comma, Nov 2026)
- **When an assistant can only be connected on a computer, the phone screen shows the computer.** The phone-only
  connect flow earned "That is pretty fucking good"; the same screen for the assistants that need a computer did
  not ("I do not like the screen ... show me before making that"). Keep what worked (the device playing what
  happens, the path drawn as the buttons they'll press there, one button, a real celebration) and make "on a
  computer" visible: a laptop where the phone was, one short address to open there, or a code on the computer's
  sign-in page that the signed-in phone scans (the way messaging apps link their web version). Offer them side by
  side, beside today's screen, before building any. (Comma, Nov 2026)
- **Disconnected means gone from the list.** The settings list of connected assistants shows only live connections: a
  disconnect takes the assistant's card away and puts its "Add <assistant>" row back, wherever the disconnect happened
  (in the app, in the assistant, on another device). Rows that say "Disconnected" or "Ended" read as still connected:
  the owner disconnected two assistants, saw both still listed and called it "pretty weird". What they saved stays.
  (Comma, Dec 2026)
- **Every assistant is offered the same way.** One button per assistant, "Add to <assistant>", opening the app's own
  listing or connector page there, and "Copy link" in the same place for each. A second assistant with different parts
  (a "send it to my computer" button, a different row of steps) made the owner ask why one "is very different".
  (Comma, Dec 2026)
- **Say what connecting gives, not the steps they'll press there.** A row drawing the other app's buttons in order
  (Connect, Continue with Apple, Allow) was cut as noise: the screen keeps one line of the result ("Ask it for a script.
  It lands in the app, ready to film."), and the steps play only on the device picture after the tap. (Comma, Dec 2026)
- **Wordy but liked: three variations of the same layout, each in every state.** When the owner likes a screen's layout
  but finds it text-heavy, keep the layout and vary only the words-to-icons balance (the same cards with fewer words;
  columns of the app's own icons with one word each; icons only, the device picture doing the rest), and render each
  variation once per choice the person can make, so they compare like with like. (Comma, Dec 2026)

## Foldables

- **On a foldable, the open screen's trailing page is exactly the closed screen, same size and place; opening only adds a
  leading page** (the level above, or what they work from: the desk of scripts, the wall of reels, the reel beside the
  script), so folding loses nothing and never stretches the phone. "ALSO WE NEED TO DESIGN IT FOR DUO AS WELL" (Comma,
  Nov 2026)
- **When the platform gives no point sizes for its chrome, measure the maker's own device art** (the camera hole set the
  side rail's width), then check every screen automatically for content under the rail, controls across the fold, and
  buttons cut off by the shorter height, closed and open. (Comma, Nov 2026)
- **A notice rests above whatever is docked at the bottom** (a primary button, the keyboard, the tab bar): each docked bar
  reports its top edge and the newest screen wins; never a fixed bottom offset. A "1 request used" notice sat on the
  Request button for two seconds. (Comma, Nov 2026)

## Foldables and big displays (a two-page display with a system rail, Nov 2026)

- **Audit every screen in every state by picture, not by script.** A geometry check (nothing under the rail, nothing
  across the fold, nothing cut) passed with zero findings while the owner saw "hundreds of issues": padding, seams,
  lines. Shoot every screen alone in each display state, tile them, and look at every one, from the screen's own purpose.
- **A sticky footer runs edge to edge in the page's own paper.** A footer band as wide as the content column paints a
  rectangle over the background pattern (visible edges left and right) and a different colour on white pages. Make it
  full-bleed (negative margins equal to the page's padding), fade it in over 24 to 32 pt, and give it the page's paper.
- **Popups open over the real screens, never over a stand-in.** A phone popup often draws its own quiet copy of the screen
  behind it; on a two-page display that copy sits blurred beside the real page. Present the popup over the live pages:
  one dim over the whole display, the sheet on the page the thing it's about is on, every corner round. Never centre it
  across the fold: its buttons land in the crease.
- **Centre overlays on the content, not the display.** With a system rail on one side, an alert centred on the display
  sits off-centre against everything else. Centre on the content column.
- **Two backgrounds never meet in a hard line at the fold.** A sky on one page fades in from the fold; a white page lying
  beside a cream one gets a soft paper edge; a flow that is all sky (cancelling, an offer) takes the whole display.
- **Strips that scroll sideways fade where they're cut** (at the rail, at the fold), never a straight slice through a tile.
- **The fold is barely drawn.** On the device it is flat when fully open; a drawn groove reads as a line through every
  screen. One faint 1 pt shade at most.
- **Writing on a two-page display is a book.** Both pages are the same paper, the text runs down the left page and on to
  the right, and the next two pages come with a page turn (the right page lifts at the fold and lands on the left, shaded
  as it rises). Tools stand in the outer margins and under the pages, never between them.
- **A connect screen sells the connection with the real result:** play what it does on a phone, ending in the app's own
  real parts (the row that lands among the person's own rows), and show the steps after the tap as the buttons they'll
  actually press, never a paragraph. "WE CAN MAKE IT 100x better" (Comma, Nov 2026)
- **Save the celebration for the moment the server proves the connection,** and let the mascot become the app's end of
  the link instead of standing beside it as a second character. (Comma, Nov 2026)
- **On a phone, a sign-in or consent page's deciding button never needs a scroll.** Pin Allow and Don't allow to the
  bottom while the account card, the permissions and the warnings scroll above them. "I have to scroll to see the allow"
  (Comma, Nov 2026)
- **What an assistant saves into the app announces itself on the phone.** One push per save, named by the connection's
  verified origin ("ChatGPT saved a script"), never by the name an app gives itself, sent even in quiet hours because the
  person is using the assistant right then; a tap opens the list it landed in, and an open app refreshes at once. It
  replaces a usage dashboard nobody asked for. (Comma, Nov 2026)
- **Never ask a question the way in already answered.** Writing starts with what the person has (their idea, a brain
  dump), then the app's questions, then how to write it; someone who came from a reel they picked skips "how" entirely,
  because the reel is the answer. Opening on "write it yourself, or from a reel?" read as the app not listening, even
  though the owner had asked for that order two weeks earlier: the newest word wins. One piece of source can hold many
  versions of their script, and writing it another way adds a version, never replaces one. (Comma, Dec 2026)
- **A template picked after the general questions gets its own short round.** When the person answers the app's
  questions first and picks a format or template second, the general answers rarely hold what that format is built
  from (a list needs every item, a challenge its rule, a before and after its before). Ask 1 to 3 questions for what
  the picked format still needs, never what they already said, with example answers from their own idea, and a "Write
  it now" that skips them. Writing straight from the general answers read as "random questions" and gave thin drafts.
  Measure the round before it ships: follows the format 72% to 98%, generic questions 48% to 3%. (Comma, Dec 2026)
- **A step that must happen on another device gets one hand-over, not a scatter.** When connecting needs a computer
  (an assistant whose phone app can't add it yet), keep the same screen and parts as the device that works, say where in
  the path ("On your computer › Add › Allow"), and put the hand-over in one place: a sheet with a short address to type
  and Copy or Send, or one tap that emails the link. A loose "Copy link" line under the path pushed the way out off the
  screen. (Comma, Dec 2026)
- **Plan items are read by someone who doesn't code.** Each says what it is in one sentence they get on first read,
  with a picture or an everyday comparison ("like a booking card inside the chat"); accounts are named by their email,
  including a relay address, never "this one hides its email". Two "what do you mean by this??" in one round means the
  page failed, not the reader. (Comma, Dec 2026)
- **The IKEA effect: let them build their own space right after the first real action.** Once their first real
  thing exists (the book they photographed, the word they kept), it lands in a space they then dress themselves
  on the live object (wall, wood, light, a few things), with one Continue. The same editor opens later from the
  place itself, so onboarding teaches it. People value what they assembled. (Pip, Dec 2026, after a virtual
  bookshelf app did it with decor and a name plate)
- **Rewards grow from the app's own measure of progress,** never a generic streak: a plant on the shelf grows a
  stage as words turn gold, and a few things unlock at gold-word counts. Reading days or logins would reward
  showing up, not the thing the app is for. (Pip, Dec 2026)
- **Never fill covers or artwork by image search.** Use the person's own photo or a licensed fetch, kept in your
  own storage, so it is the right edition and still there next year. (Pip, Dec 2026)
- **No avatars or "who are you" profile pictures in a personal tool.** The owner hated a competitor's avatar
  system; identity is their name on their own things (a shelf's plate), nothing more. (Pip, Dec 2026)
- **Porting to a foldable, two pages switch on only in regular width, and the closed fixes read the width of the
  system column, which is zero on a normal phone,** so the phone's layouts don't move by a pixel. When the right page
  holds a pushed screen, the tab bar stays; a tap on the left page replaces the right page instead of stacking behind
  it. (Comma, Dec 2026)
- **Words under a deciding button stay on one line at every phone width (320 to 430 pt).** A status that wraps when
  it changes ("Approved. Taking you back to …") pushes the buttons below it down: the jitter the owner sees. Shorten
  the words or reserve the line. (Comma, Dec 2026)
- **When a page needs more height than the display has, draw the whole page a little smaller, in the one frame every
  page shares.** "continue button is way up ... especially when [the foldable] is closed. When [it] is open ... there
  is no continue button." A closed foldable is about 678 pt high against a phone's 844, so a page laid out for the
  phone left Continue floating up the screen or off it. Fix it once, in the shared page frame, never screen by screen:
  when the page's natural height is more than the display's, scale the page down so Continue keeps its place above the
  home indicator, as it does on the phone. Open, a wide step becomes a two-page book (the title on the left page, the
  content and Continue on the right), so nothing spans the fold. Check every screen by picture on the phone, the
  foldable closed and open, and the tablet both ways. (Comma, 20 Dec 2026)
- **What someone must know before deciding sits in the pinned footer, right above the button.** A "needs Pro" card
  below the fold under a pinned Allow is never read; one line above Allow is. (Comma, Dec 2026)
- **When a code expires, its replacement takes the dead control's exact spot,** and the old QR fades so it can't be
  scanned. Never leave the dead button live. (Comma, Dec 2026)
- **"Edit it like that reel" means its taste, never its timeline.** A guide that says "match these exactly" and lists the
  original's moves second by second breaks on anyone's own footage. Hand over how frames look, how text and pictures come
  in and go out, transitions and pace, and let their own story, timing and material (a folder the assistant can read)
  decide where each move goes. (Comma, Dec 2026)
- **Before blaming a link for opening the browser, read the target app's apple-app-site-association.** The assistant's
  app claimed its directory paths, so the link was right; iOS remembers "open in Safari" per domain once someone taps the
  top-right breadcrumb, and a long-press › Open in the app resets it. (Comma, Dec 2026)
- **On a tablet, a phone app is the phone app made bigger, not a two-page spread.** Phone-sized parts laid across a
  13-inch screen read as "small, wide and weird" to the owner, who wanted it "sort of like an iPhone, but bigger iPhone".
  Lay every screen out as a tall phone (compact width, about 880 pt high) and scale the whole thing to the tablet's height,
  drawn at that scale so type stays sharp (SwiftUI: override `displayScale` by the same factor). Held upright it fills the
  tablet edge to edge, a little wider than a phone, so nothing is cut at a column's edge. Sideways it's a column in the
  middle. Sheets and full-screen covers get the same frame inside a page-sized sheet, and anything that reads the screen
  directly (the keyboard's top edge, confetti from the corners) maps into the scaled phone's points. The two-page book
  belongs only on an open foldable, where the fold makes it read as a book. (Comma, Dec 2026)
- **Once the whole app is scaled, audit every place that mixes screen points with the view's own points.** A scaled
  tablet passed its taps but failed every drag: the finger arrived in the list's own points while the delete zone was
  measured on screen, so a beat dropped on "Drop here to delete" moved instead, and confetti and toasts landed off by the
  scale. Search for global frames, screen bounds and window conversions; convert with the view's own ratio (global width
  over its own width), since a sheet can be scaled differently from the root. Then run the drag and press tests on the
  tablet itself: taps alone prove nothing about coordinates. (Comma, Dec 2026)
- **Sideways, the column holds the content but not the ground.** A sky, a paywall's field or a camera's
  black drawn as the screen's full background stopped at the scaled column and read as a hard-edged
  panel on paper. Pass the margin either side down to every full-screen background and let it run to
  the screen's edges (and spread its moving parts across the wider ground); only text and controls
  stay in the column. (Comma, Dec 2026)
- **Check the sideways edges in a picture, close up, after the fix.** A pushed screen is clipped to the column by its
  navigation container, so its ground has to be drawn a second time behind the column. That second drawing must be a
  fresh instance with the same settings, never a copy of the live one: the copy carried its animation state from before
  it appeared, so everything that fades in (the sun, the rays, the low clouds) was missing either side and the column
  still showed as a box. Dims behind sheets and popups run to the edges too. Compare a strip of pixels just inside and
  just outside each column edge; the eye at thumbnail size misses it. (Comma, Dec 2026)
- **A footer pinned over a scrolling list needs a backing, or it belongs under the list.** A plain text link pinned to
  the bottom sat on top of a list row on a shorter screen (a foldable's cover screen) while it looked fine on the phone.
  Put the footer below the scroll view in a stack, as the neighbouring screens do; check every screen on the shortest
  display you support. (Comma, Dec 2026)
- **The device pass is a standard, not a fix-up.** Every screen pictured on the phone, the foldable closed and open and the
  tablet upright and sideways, tested on each, fixed until nothing had odd spacing, and shown on one page with each screen
  as a row of devices: "this shit is actually lovely ... make it optimized for these very niche designs and niche devices
  ... that makes every good designer differentiated from a bad designer". The method is [devices.md](devices.md); run it
  for every app, from the first round. (Comma, Dec 2026)
- **A test that offsets by the phone's points scales them on a tablet.** A drag test held a beat 104 pt above the footer,
  in the scrolling band on the phone; on the scaled tablet those points fell inside the delete zone once dropping there
  worked, so the beat was deleted instead of carried. Multiply by the scale (`max(1, height / 880)`) before failing the
  app. (Comma, Dec 2026)
- **A paywall's perks are a carousel that keeps going, not a list to read.** "there's a list of ... things you can do ...
  make it through as a carousel that kind of like goes on and on. So ... people can see that". The perks become cards with
  their painted icons, drifting on their own and swipeable, never a dotted feature carousel or a text ticker (T24): each
  card is the app's own part. (Comma, Dec 2026)
- **Painted art replaces drawn layers one for one.** Asked for "images a little bit better, so like sun ... clouds, and put
  them into the actual paywall", after two painted rounds were turned down (thin strips over the code sky, then a full
  painted scene per screen). What worked: one picture per layer from the image model (sun, far bank, near bank, two
  passing clouds), each cut out and dropped into the place the drawn layer held, moving the same way, so the screen keeps
  its own composition and only the material gets richer. Keep a switch back to the drawn sky to compare. (Comma, Dec 2026)
- **When a part gets shorter, its room goes somewhere on purpose.** A perks list became a one-row carousel and left 40 to
  80 pt of empty paper above the paywall's button on every device. Give it to the art (taller sky, bigger character) and
  measure the spacer on each display until it's under about 20 pt. Don't cap the art's height at what fits the phone: a
  maximum brought the gap back on the tablet (laid out as a taller phone); let the hero take all the content doesn't
  need. (Comma, Dec 2026)
- **Painted art whose foot fades into the paper lies over the paper's top.** A painted cloud bank was the paper's edge, its
  foot turning paper-coloured about 40 pt down. Behind the paper it met a hard line where the paper began; over the paper
  it covered the first line of content. What worked: the bank in the background at the paper's edge, the paper's flat
  fill starting below where the fade ends, and a strip of paper in the background for what the paper doesn't reach (a
  foldable's side column, a tablet's sides). Place such a layer from the value that set the paper, not from a nested
  geometry reader: in a layer that ignored the safe area one measured short, and the bank stopped above the screen's
  foot. (Comma, Dec 2026)
