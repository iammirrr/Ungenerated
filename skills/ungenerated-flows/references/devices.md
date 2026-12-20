# Every device: tablets and foldables

A phone app also runs on tablets and foldables, and the store asks for their screenshots. Most apps
look fine on the phone they were designed on and broken everywhere else: phone-sized parts lost on
a big screen, a background that stops in a box, a button sitting on a list row. Doing the niche
devices properly is what separates a good designer from a bad one: "make it optimized for these
very niche designs and niche devices ... that makes every good designer differentiated from a bad
designer". The bar is the phone: "there should not be any weird spacing, just like in the iPhone."
(Comma, Dec 2026)

This page is the method: decide the layouts at the start, build them with the few traps below in
mind, then run the device pass (every screen, every device, by picture and by test) before the
owner sees anything.

## 1. Decide at the start

At concept time, list every device the app will run on and every state of each:

| Device | States to design | Its layout |
|---|---|---|
| Phone | the smallest and largest you ship (320 to 430 pt wide) | the design itself |
| Tablet | upright, sideways, a half-width window (Split View, Stage Manager) | the phone, bigger (§2) |
| Foldable, closed | its cover screen (often shorter, sometimes with a system column at one side) | the phone, short (§4) |
| Foldable, open | the inner screen, a fold down the middle | a two-page book (§3) |

An iPhone-only app still runs on every iPad, and App Store Connect shows empty iPad and foldable
screenshot slots. Plan for them from day one, not after a reviewer's or the owner's complaint.

## 2. On a tablet, the phone app made bigger

Never lay phone-sized parts across a big screen: they read as "small, wide and weird". The owner
wanted it "sort of like an iPhone, but bigger iPhone". The two-page spread belongs to the open
foldable only.

- **Lay out every screen as a tall phone and scale it.** Lay it out at compact width and a fixed
  height of about 880 pt, then scale the whole thing by `s = max(1, screenHeight / 880)`. Upright,
  its width is `screenWidth / s`: a little wider than a phone, filling the tablet edge to edge, so
  nothing is cut at a column's edge. Sideways, it's a column in the middle,
  `min(screenWidth / s, 620)` wide.
- **Draw it at the scale it's shown at,** so the type is sharp. In SwiftUI, multiply
  `displayScale` by the same factor. In Compose, provide a `LocalDensity` multiplied by `s`, which
  lays out and draws at the bigger size in one go.
- **Sheets and full-screen covers get the same frame** inside a page-sized sheet. A sheet that
  skips it shows the tablet's native, tiny version of the app inside the big one.
- **Size class stays compact inside the frame,** so the phone's own layout decisions hold. The
  device idiom doesn't change, so check the system's own parts (bars, menus, keyboards) in the
  pictures, not in code.

```swift
// The shape, not a library: one root wrapper and one modifier for sheets.
struct BigPhone<Content: View>: View {
    @Environment(\.displayScale) private var displayScale
    @ViewBuilder var content: Content
    var body: some View {
        GeometryReader { full in
            let room = full.size, s = max(1, room.height / 880)
            let w = room.width > room.height ? min(room.width / s, 620) : room.width / s
            content
                .frame(width: w, height: room.height / s)
                .environment(\.horizontalSizeClass, .compact)
                .environment(\.displayScale, displayScale * s)   // sharp, not a blown-up bitmap
                .scaleEffect(s)
                .frame(width: room.width, height: room.height)
        }
        .ignoresSafeArea()
    }
}
```

Pass the safe area in yourself (divided by `s`), and publish `s` and the margin either side
(`bleed`) to the views that need them (§5).

## 3. On an open foldable, a book

- **Two pages switch on only in regular width,** read from the window, never from the device
  model. A tablet in a half-width window must not suddenly become a book.
- **The trailing page is exactly the closed screen,** same size and place. Opening only adds a
  leading page (the level above, or what they work from), so folding loses nothing and the phone
  never stretches.
- **Writing is a book:** both pages are the same paper, the text runs down the left page and on
  to the right, and the next two pages come with a page turn. Tools stand in the outer margins and
  under the pages, never between them.
- **A wide step is a book too:** the title on the left page, the content and Continue on the right, so nothing spans
  the fold.
- **The fold is barely drawn:** one faint 1 pt shade at most. A drawn groove reads as a line
  through every screen.
- **Popups open over the real pages,** one dim over the whole display, on the page their subject
  is on, never centred across the fold where their buttons land in the crease. Centre overlays on
  the content, not on a display that has a system column on one side.
- **Two backgrounds never meet in a hard line at the fold.** A sky fades in from the fold, papers
  meet with a soft edge, and a flow that is all sky takes the whole display.
- **Strips that scroll sideways fade where they're cut** (at a system column, at the fold).
- **When the platform gives no sizes for its chrome, measure the maker's device art** (a camera
  hole gave the side column's width).
- **When a right page holds a pushed screen, the tab bar stays,** and a tap on the left page
  replaces the right page instead of stacking behind it.

On Android, the fold comes from Jetpack WindowManager (`WindowInfoTracker`, a `FoldingFeature`
that is separating); use its bounds for the gap, and window size classes for the switch.

## 4. On a closed foldable, a short phone

- **The cover screen is your shortest display.** Check every screen there first: a deciding
  button must never need a scroll, and words under it stay on one line at every width.
- **A page that needs more height than the display is drawn smaller, as a whole, in the shared frame.** A closed
  foldable is about 678 pt high against a phone's 844. Scale the page down just enough that Continue keeps its place
  above the home indicator, instead of floating up or falling off. Do it once, in the one page frame every step uses,
  never screen by screen; then check every screen by picture, closed and open.
- **A footer pinned over a scrolling list needs a backing, or it belongs under the list.**
  `VStack { ScrollView { … }; footer }`, never a plain pinned link: one sat on top of "Restore
  purchases" on the short screen while the phone looked fine.
- **A system column at the side** (a vertical tab rail) takes the tab bar and back buttons. Design
  for it; keep content out from under it.
- **Notices rest above whatever is docked at the bottom** (a button, the keyboard, the tab bar),
  measured from the docked bar's top edge, never a fixed offset.
- **A panel that scrolls cuts off whatever stands above its top edge.** A cloud bank drawn as the
  paper's own edge, poking up out of a panel, vanished on the short screen once that panel became
  a scroll container, leaving a hard line under the character. On a display where the panel
  scrolls, move the decoration into the ground behind it, its foot painted the panel's colour.
- **Measure the leftover room on every display.** A spacer between the content and the button
  grows silently whenever a part gets shorter. Read its height on each device; past about 20 pt
  give the room to the art at the top (a taller sky, a bigger character) or to the parts, never
  leave it as a gap over the button.

## 5. What breaks when the app is scaled

Search the code for each of these after scaling; each one broke on a real tablet while every tap
test passed.

- **Grounds stop at the column.** Sideways, a sky, a paywall's field or a camera's black drawn as
  the screen's background stops at the scaled column and reads as a hard-edged panel. Pass the
  margin either side down to every full-screen ground and let it run to the screen's edges; spread
  its moving parts (clouds, floating cards) across the wider ground. Text and controls stay in
  the column.
- **Pushed screens are clipped by their navigation container,** so their ground can't reach the
  edges. Draw the newest screen's ground a second time behind the column, from a fresh instance
  with the same settings, never a copy of the live view: the copy carried its animation state, so
  everything that fades in (the sun, its rays, low clouds) was missing on either side.
- **Dims behind sheets and popups** run to the screen's edges too, never a box around the column.
- **Screen points are not the view's points.** Drags, drop zones, confetti from the corners, the
  keyboard's top edge, toasts: anything that reads global frames, screen bounds or window
  conversions. Convert with the view's own ratio (global width over its own width), since a sheet
  can be scaled differently from the root. A beat dropped on "Drop here to delete" moved instead,
  and confetti landed off by the scale.
- **A hold is a long press, never a drag with zero distance.** A tablet holds a still finger for
  0.75 s for its own window gestures before a zero-distance drag sees it, so a 2-second hold took
  almost 3 and a short press did nothing. A long press with a huge minimum duration, whose pressing
  state starts at once, drives your own timer.
- **System bars inside the scaled frame report their old size** to accessibility and tests (a
  64 pt Done button read as 30 pt). Measure tap targets in the picture, and say so.

## 6. The device pass, before the owner sees anything

1. **One simulator per kind, made once with the owner's OK:** a phone, a foldable, a tablet. Boot
   one at a time, never one per task or per agent (each costs 3 to 7 GB).
2. **Picture every screen on every device:** the phone, the foldable closed and open, the tablet
   upright and sideways. Use one UI test that walks a list of screen ids through a launch argument
   and saves a picture of each, then export the attachments. A foldable's fold can't be moved from
   the command line: draw the open layout in a Debug-only preview at the open display's size,
   compiled out of release, and say plainly that the real fold still needs a check by hand.
3. **Look at every picture,** from each screen's own purpose: padding, seams, lines, anything cut,
   anything over something else. A geometry script passed with zero findings while the owner saw
   "hundreds of issues". Then zoom on the tablet's sideways column edges and compare a strip of
   pixels just inside and just outside each edge: the eye at thumbnail size misses a box.
4. **Run the tap tests on every device,** the drag and hold tests on the tablet above all; taps
   alone prove nothing about coordinates. A test that offsets by the phone's points multiplies
   them by the scale on the tablet (104 phone points fell in the delete zone there).
5. **Sort every failure** into an app bug (fix it, rerun) or a tool limit, and prove each limit
   with a picture: taps the test tool can't reach in a foldable's side column, a speech model a new
   simulator won't load, a Home press that never completes, a system gallery. Never call a failure
   a tool limit without looking.
6. **Show the owner one page:** every screen as a row with its device pictures side by side, tap to
   enlarge; what was fixed and where; the test results per device with what's left and why; what
   they still have to do. An owner without the device relies on these pictures ("I don't have
   iPad but you do").
7. **Manage the disk as you go.** Every test run leaves a build folder, and an archive needs a few
   free gigabytes. Delete old test builds and archives between runs; keep the package cache.

## 7. Store pictures

Fill every screenshot slot App Store Connect shows (iPad and foldable included), each made for that
screen, never the phone's picture stretched. Show the app, not the hardware: the thin light frame
of the tablet set at that device's screen shape, one soft fold line at most. See
`ungenerated-store` › screenshots.
