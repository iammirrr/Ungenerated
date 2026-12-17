# What we learned, and why

Each lesson is the rule, the reason (the owner's words where there are some, dictated, so spelling is his), and where
it came from. Comma's own look (its palette, its clapperboard character) appears only as the example of a general rule.

## Real brands

1. **A real brand is always its original artwork, Apple's App Store icon included.** Never a lookalike, a generic
   glyph, an emoji or a drawn approximation. "if I write App Store, it is giving me … false icon … I do not want that
   for any application"; "App Store is supposed to have App Store original icon". (Comma, Oct and Nov 2026; Flamely,
   Oct 2026: "the app icons supposed to be 100% correct")
2. **If the original isn't in your library, go and get it; don't substitute.** "my library doesn't have Blender logo,
   then fucking download it. That is the point." (CutRoom, Nov 2026)
3. **Real characters are the real ones too.** A redrawn Duolingo owl read as wrong at once: "not even Duolingo
   original mascot … it could have gotten Duolingo mascot anywhere". (CutRoom, Nov 2026)
4. **Real icons big enough to read.** "the Figma icon, the Claude, ChatGPT icon … supposed to be bigger". (Flamely,
   Oct 2026)
5. **No shadow behind any icon, logo or emoji.** "I do not like the shadow behind the TikTok, Instagram"; "every icon
   have a shadow which I do not like". The soft contact shadow inside an illustrated icon's artwork is a different
   thing and stayed. (Comma, Oct and Nov 2026)
6. **Several platforms at once read best as one overlapping mark,** each cut out with a thin ring in the ground colour.
   "Instagram and TikTok overlapping logo, do that." (Comma, Oct 2026)
7. **Check the licence of every mark and set you ship.** Third-party icons in onboarding are an App Review 5.2.1 risk,
   and open-licence sets (Lucide ISC, Fluent MIT) need their notices in the app. Other companies' mascots need their
   fan-content terms checked before marketing. (Pip, Oct 2026; CutRoom, Nov 2026)

## The list

8. **Build the icon list from the code: open every screen, record every icon it draws and its size.** Comma's first
   list was written from memory and missed the labels, the credits and the sun: "the list was not properly made to
   begin with … Please analyze deeply." (Comma, Nov 2026)
9. **Make the complete list before generating anything.** Asking for icons in pieces meant the set never matched.
   (Comma, Nov 2026)
10. **Placeholders stand in until the owner's file exists,** and the importer swaps them by name. Design keeps moving
    while the icons are made, and one approved file can serve several names. (Comma, Nov 2026)

## Line or illustrated

11. **Small UI stays line icons; illustrated icons go where the icon is an object or a moment with room.** "the
    navigation bar completely looks fucked" with illustrated icons; "small stuff looks better with the icons that we
    currently have, but the leagues icon, the sun icon … script or camera … looks better". (Comma, Nov 2026)
12. **Don't add an icon that only repeats what the tab or title already says.** "What a thing is doesn't need an icon
    when the tab already says it." (Comma, Oct 2026)
13. **Use small icons instead of word labels on content layers** (a voice wave, a screen, a camera). Words like
    "B-roll" and "voice" on every layer were noise. (Comma, Oct 2026)
14. **In a grouped list, the group's icon shows once, in the header.** "why there are like fucking four icons for the
    freaking draft". (Comma, Nov 2026)
15. **A camera view is a plain viewfinder, never an illustrated person.** "I do not like this person image." (Comma,
    Oct 2026)

## Meaning

16. **One meaning per icon, across the whole app.** "idea stands for bulb in my game". (Comma, Nov 2026)
17. **States get icons distinct enough to read without words, and each object type gets its own state set.**
    "different icons that are like differentiator … psychological"; "IDEAS SUPPOSED TO HAVE SEPARATE ICON SET".
    (Comma, Nov 2026)
18. **A state is an icon, never a coloured row.** From the owner's own summary of the look: "A script's state
    is an icon, never a coloured row." (Comma, Nov 2026)
19. **Pick icons that fit the meaning, and check their orientation.** "use a better icon than the brain on 'My own
    thoughts'"; a calendar icon was drawn the wrong way round. (Flamely, Oct 2026)

## Style

20. **Offer style options, get a pick, then generate.** "codex can generate images, and Claude can't … it will give
    them a couple of options to choose from design style … if they confirm, he will generate". (Comma, Nov 2026)
21. **The illustrated set takes its style from the app's character, and the main tasks look identical everywhere they
    appear.** "needs to be consistent across the board … I like the style of the character". (Comma, Nov 2026)
22. **The look that won was flat and quiet:** clean filled silhouettes, softly rounded corners, broad very subtle
    gradients, three brand colours, no strokes, readable at 32 px. "it looks absolutely bangers." (Comma, Nov 2026)
23. **Clay, matte plastic, inflated, puffy, bevelled and glossy icons were rejected outright.** The first batch came back clay and
    was thrown away whole; the flat style that won is the opposite. (Comma, Nov 2026)
24. **People, hands and faces in a subject are drawn faceless, and objects never get eyes or limbs.** It keeps the set
    as objects and leaves the face to the character. (Comma, Nov 2026)
25. **An open-licence glossy emoji set can beat generating,** for answer cards and emoji-like moments. Fluent emoji on
    answer cards: "I really like this screen, amazing." (Comma, Oct 2026)
26. **Illustrations that explain something are crafted little scenes, and each must read when still at its smallest
    size.** Two diagrams that looked the same at small size: "These are looking really ass." (Comma, Oct 2026)

## The brief

27. **Claude writes the brief and the list; the image model makes the pictures.** Claude can't make images, and a
    hand-drawn SVG standing in for the real set wastes a round. (Comma, Nov 2026)
28. **One style paragraph, word for word, plus two references (the character and one approved icon), then one icon at
    a time: "Next: `file-name`: subject".** This is how the approved set was made. (Comma, Nov 2026)
29. **Transparent 1024 × 1024 PNGs, named exactly, about 78% fill, imported by a script.** The exact name is what lets
    the script replace each placeholder on the board and in the app at once. (Comma, Nov 2026)
30. **Redo weak icons by name, with the reason.** Regenerating a whole set to fix two loses the ones already approved.
    (Comma, Nov 2026)
31. **Claude makes the banners; the icons go to the image model as written drafts.** "BANNER SHOULD BE MADE BY CLAUDE
    ICON SHOULD BE WRITTEN DRAFTS TO CODEX". (Comma, Nov 2026)
32. **When the owner has the ChatGPT app, Claude runs Codex itself.** The app bundles a signed-in Codex CLI with image
    generation on: `/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex exec -C <art dir> -s workspace-write -i
    <refs…> -- "<style prompt + subject + output path, true alpha>"`, one picture a run, three runs in parallel, about two
    minutes each. The `--` matters: `-i` takes several files and swallows the prompt. Check every file's size and alpha
    (`sips -g hasAlpha`), lay them on a contact sheet on light and dark beside the approved set, and only then put them in
    their rows. "CAN YOU USE CODEX CLI FROM WITHIN AND CREATE THE ASSETS HERE": thirteen icons and a gift card's art came
    back usable in one pass. (Pip, Nov 2026)

## The character and the app icon

32. **Animate the owner's character drawing; never redesign it.** New poses come from moving his parts about their
    joints; missing parts are drawn in his palette; any blush is crisp, never a soft glow: "we do not want soft, like
    soft blush". (Comma, Oct 2026)
33. **When the character changes, it changes everywhere at once, the app icon included, with no fallback.** An old
    octopus surviving in one corner: "FUCK IS OCTOPUS". (Comma, Oct 2026)
34. **The app icon follows the character.** When the clapperboard replaced the octopus, the icon went the same day.
    (Comma, Oct 2026)

## Working with the owner

35. **Never ask the owner to pick something he can't see.** Put every option at its real size on one page, light and
    dark. "the paywall, I want you to show me, like I can't see". (Comma, Oct 2026)
36. **Log each verdict first, rejected styles included, then change the set.** He shouldn't have to reject clay twice.
    (Comma, Oct–Nov 2026)
37. **Every icon approved on the board lands in the app in the same round.** The importer writes both, so they can't
    drift. (Comma, Nov 2026)

## Painted scenery

38. **Brief hero scenery (sky, clouds, sun) to the image model as separate layers that replace the code-drawn ones one
    for one.** Each layer gets the exact box it fills, is wider than the screen by its drift so no edge shows, keeps a
    flat spot where the character stands, and stays crisp and small (no glow, under about 40 KB); the sky gradient
    stays in code, one set serves every screen, and the code-drawn version stays as the fallback until the owner
    picks. "we can make them a lot more attractive using, like a codex image generation" (Comma, Nov 2026)
- **Paint the ink, set the letters.** A postmark drawn in code looked thin on a painted ticket: "make stamp using codex a
  little more nicer". The image model paints the rubber-stamp ink (uneven edge, heavier on one side, the wavy lines) as a
  transparent picture with no letters or numbers and an empty band; the date is set over it in the app's own type, so it
  stays true and sharp. The same split works for seals, tickets and certificates. (Pip, 27 Nov 2026)
- **One painted world a place, three candidates each.** Ask for three paintings that differ from each other, look at each
  on the real screen, keep the best and offer the second as a tab; never reuse the paywall's painting elsewhere. (Pip, 27
  Nov 2026)

## Partners and the paywall

39. **An icon for an integration shows the idea, never the partner's logo drawn into your art.** Working inside an AI
    assistant became a plug clicking into a chat bubble: brands don't allow their marks redrawn inside someone else's
    artwork, and where the brand itself must show, it is its original artwork. (Comma, Nov 2026)
40. **The paywall's feature list gets illustrated icons, even where ordinary rows keep line icons.** The perks were
    first left as small line icons like the other rows; on the screen that sells the app the owner asked for custom
    ones, lifted. "lift them up a little bit and make a little bit of custom icons using codecs" (Comma, Nov 2026)

## The brief and the count

41. **When an approved exception breaks the house style, name it in the brief with its own reference and change only
    the mark.** Stamps keep a bevelled rim although bevels were rejected for every other icon; new stamps get the
    approved stamp as a third reference, with the same rim, size and depth, and only the mark is new.
    (Comma, Nov 2026)
42. **Count what is left to make from the files on disk, never from an earlier list.** Notes disagreed (67 left, or
    102) while most were already made; checking every folder took the list to 9, and a week later a job list still
    told the image model 33 were open when only 2 were. (Comma, Nov 2026)

## Store pictures

43. **A share or app row in a store screenshot draws only your own app's icon.** Other companies' app icons stay out
    even as their original artwork: a share-sheet row with four messaging and notes apps held a screenshot back from
    the listing (Guidelines 5.2.1 and 2.3.10), and the fix draws the app's own icon alone. (Comma, Nov 2026)

## Painting from the terminal

44. **Codex can paint the whole set from the command line, one picture per run.** Its built-in image generation
    works headless: `codex exec "<style prompt> Subject: <one line>" -i <reference 1> -i <reference 2>`, with the
    prompt before the `-i` options (they take several values and swallow a prompt after them) and stdin closed
    (`< /dev/null`), or it sits waiting for input. Ask it in the same run to save to an exact path and check with
    Pillow that the corners are truly transparent. About a minute and a half each; run them in sequence in the
    background while the board work goes on, and review a contact sheet on light and dark before importing.
    "Claude Code uses Codex CLI to call that out and then retrieve that" (Comma, Nov 2026)
45. **A settings page that should pop wears the objects themselves.** Each row's picture sits at about 30 pt with no
    grey well behind it, the character stands on a painted ground at the top of the page, and the destructive row
    (delete the account) stays plain red words with no picture, on its own. Take another app's way of working (an
    image model, one style prompt, small scene elements, a ground), never its look or palette. "I really like the
    Pip's ... it can create clouds, it can create all these little elements that make things pop" (Comma, Nov 2026)
46. **Paint a moving background as separate layers, never one picture.** A sky that drifts (a far bank, a near bank, the
    sun, small passing clouds) is painted one layer per run on a transparent canvas, each bank with a straight base
    line across the whole width and both ends cut off by the canvas edges. Trim each to its alpha and swap it in for
    the code-drawn shape on the same element, so the code keeps the motion. One set per mood, the same prompt with only
    the colours changed. The gradient, rings, rays and sparkles stay in code (geometric, already crisp), and so does
    any edge that must meet a surface with no seam. (Comma, Dec 2026)
47. **Attach the screen the layer goes on, for placement and palette only,** beside an approved painted picture for
    the finish, and say so: "never copy its flatness, its text or its character". (Comma, Dec 2026)
48. **A picture inside a ring with a translucent fill sits above the ring.** The ring was positioned and the picture
    wasn't, so the ring's milky fill painted over it and the picture read as faded; give the picture its own layer.
    (Comma, Dec 2026)
49. **Keep the app's own look; never paint another app's style onto it.** Asked for painted backgrounds, Comma got
    thin painted strips over its code sky ("still looks ass ... look at Pip's paywall"), then one full painted scene per
    mood made the way the owner's other app does it, and both were taken back: "I'm not liking the same thing for my
    app, not because there is anything wrong with it ... why would you make 19 backgrounds ... I can't even read the
    text". What held: the app's own sky, one calm look the screens share, and a request changing only what it names.
    (Comma, Dec 2026)
50. **Art at the top, words on a clean surface; never text on a busy picture.** The owner's model of a good screen was
    the paywall: "a top stuff, and then the bottom is very clean". A full-screen picture behind cards and fine print
    made words unreadable, and a painted floor that didn't start exactly where the words start put the title on the
    clouds. (Comma, Dec 2026)

51. **Comparison thumbnails show each app's real App Store icon, our own included, cut to the icon shape and lined up
    by code.** The owner's rule for article covers: "if you are comparing two applications, even if it's our own
    application ... use these iPhone type icons ... really nicely aligned", and "do not make it very obviously AI ...
    less cluttered". What worked: an image model makes only a plain background and one object on transparency; code
    places the real icons (a superellipse mask, equal sizes, one baseline or one die-cut sticker edge), the brand's real
    character, and the spacing, so every cover in a look lines up and a new article needs one new object. Three
    layouts covered every site: huge icons running off both edges with the character between them, a level row like a
    store shelf, and tilted stickers. (Dec 2026)
52. **Check the maker of every App Store search hit before using its icon.** Searching by name returned a third-party
    "Unity Hub", the legacy Toggl app and a different teleprompter than the one named; look up by the app's id and keep
    its maker beside it in the source list. A brand with no store app (an engine, a desktop-only app) gets its official
    press mark on a plain tile, and the page says so. (Dec 2026)
53. **A cover tells the article's point, not only who is in it.** Real icons on a calm background read as a logo wall:
    the owner liked the minimalism but not "the level of story that it's conveying". Give each cover one scene that
    shows the job or the outcome the article is about (a wall of text against a timed script, a timeline with gaps
    against a full one, flashcards against a word found in a book), drawn as the apps' real parts by code, still one
    idea per cover. Keep the layouts the owner liked and change only the story. (Dec 2026)
54. **Tell the story with one to three big parts, never a diagram.** The next round showed each article's point with
    stickers, pen notes, arrows, dotted lines and numbered steps, and the owner called every look "a lot of cluttered".
    His rule: a comparison is the two apps' icons side by side (the brand's character between them is welcome); a
    roundup is the apps' icons in a row, "really nice icon-based stuff", on one plain base at most; a guide gets "one
    or two elements", three big ones at most, never the whole method drawn out. The point comes from choosing the
    right element (a stopped timer, a word stamp, a three-second ring), not from adding parts, and every cover has one
    focal point (his note: "too much visual clutter, no focal point"). Keep each site's own style; a product about data
    may use its own charts and timers. (Dec 2026)
55. **No cover crops a logo, and covers never use small icons.** The calm round was approved ("I love how
    everything looks now") with three fixes: icons running off the frame's edges looked bold, but "cutting off the
    logos ... kills the purpose" of a comparison; small icons in a row lost the point; and the brand's character should
    be big "so it's really nicely represented". Keep every icon whole inside the frame, a roundup's outer ones too; size
    a row of five to fill the width; give the character the space of an icon or more. The export crops count as well:
    a roundup's 4:3 and 1:1 crops cut its outer icons, so list a crop only when every icon stays whole in it. (Dec 2026)
- **Briefed is not made.** The paywall's sky (sun, rays, cloud banks) was briefed for the image model and the brief sat in
  a jobs file for a month, so the code-drawn shapes shipped and the owner called the paywall bad "literally everywhere",
  worst on the biggest screens, where flat shapes show most. Make the art in the round you brief it, put it into the real
  screen (board and app) and show it; a brief alone changes nothing the owner sees. (Comma, Dec 2026)
