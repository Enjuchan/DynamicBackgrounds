# Changelog

All notable changes to this project are documented here.

Versioning follows [Semantic Versioning](https://semver.org):

- **PATCH** (x.y.Z) - bug fixes only. Nothing added, nothing removed.
- **MINOR** (x.Y.0) - new features that leave existing settings untouched.
- **MAJOR** (X.0.0) - something is removed, or stored data has to be migrated.

Rule of thumb: if someone has to reconfigure anything after updating, it's a
major release.

---

## 5.1.0

The last version in this repository. The plugin has moved to
[Lewdelle/DynamicBackgrounds](https://github.com/Lewdelle/DynamicBackgrounds),
and this version looks for updates there. All changes since 4.0.0 are listed in
the [changelog](https://github.com/Lewdelle/DynamicBackgrounds/blob/main/CHANGELOG.md)
of the new repository.

---

## 4.0.0

### Added

- **Achievements.** 108 cards in eleven areas, with levels from bronze over
  silver and gold to rainbow: collecting and sorting images, the slideshow,
  every transition, atmosphere and motion effect, the look of the image, Photo
  mode, ember and smoke, privacy and backups, and coming back on many days.
  Fifteen of them are secret and show only a riddle until you find them. What
  your collection already holds counts right away. Every level earns points
  toward your trophy level. The trophy page in the manager has tabs for each
  area, filters, a search and a list of all rewards; a small pop-up shows each
  new level. Progress is stored locally with a checksum, so editing the file by
  hand resets it. Pop-ups never show an image or a category name and stay
  hidden in Streamer Mode and while the privacy switch hides images. The
  settings can turn achievements or pop-ups off and reset them.
- **Rewards.** Achievements and trophy levels unlock extras that are new; every
  feature that existed before stays free. New atmospheres Fireflies, Hearts,
  Shooting stars and Rain on glass, new transitions Pixel dissolve, Shatter and
  Ink, new motion effects Sway and Dream, tile frames (Golden, Rainbow, Neon,
  also drawn around each category stack), tile shines (Glitter, Aurora), colour
  schemes for the manager (Midnight, Sakura, Neon), titles under the trophy,
  pop-up styles (Holo, Neon, Retro, Minimal), smoke colours Rainbow and Galaxy,
  sparks at the ember and smoke rings as a third way to exhale. Locked extras
  show a lock and what unlocks them.
- **Privacy switch.** Any category can be marked as private, with the Private
  button in an opened category or in the new Privacy section of the settings.
  One switch hides them all: the button with the eye in the header of the
  manager, the F9 key (changeable or off) or the settings. While hidden, a
  private image is never shown as background, neither by the slideshow, Next,
  a click, the hover preview nor at startup. If one is running when you hide,
  a public image takes its place at once and without a transition, or the
  background stays empty when there is none. Both image layers, the picture in
  the manager header and the accent colors are cleared of it as well. An open
  media viewer closes at once, and the whole document is searched, right away
  and a few more times within the next seconds, for images, videos and
  backgrounds that show a private image; their address is
  taken out (nothing is deleted) and put back when you show them again. In the
  manager, private categories disappear completely, with their names, counts
  and entries in menus, filters and lists. Standing in one takes you back to
  the overview.
- **Hide automatically in Streamer Mode** (on by default). Private categories
  are hidden while Discord's Streamer Mode is on. If its state cannot be read
  (including the moment between start and the first reading), they stay hidden
  to be safe. If that lasts more than a few seconds, a message says why and
  that you can turn this setting off. The image, the manager and the settings
  keep working meanwhile. The state is also checked every two seconds as a
  safety net for as long as this setting is on. The switch can always hide;
  while the state cannot be read, turning this setting off shows them again.
- **Photo mode.** Hold F8 (changeable or off) to hide Discord and see only the
  background, or press the camera button in the header of the manager to keep
  it until the next click or key press; that click or key press does nothing
  else, however long you hold it (the time limit only starts when you let go,
  and losing focus ends it). Dimming and blur are off meanwhile, the other adjustments stay. It ends
  when you release the key, when the window loses focus, when the document is
  hidden and when the plugin stops. It needs no class names from Discord.
- **Keys section in the settings.** A row takes a new key (click, then press
  it), shows it, clears it or resets it. A key without Ctrl, Alt or Meta must
  be a function key, because anything else would get in the way of typing, and
  the same key cannot be used for both functions. Only one row records at a
  time. A row accepts only keys that type nothing (on macOS Option alone does,
  so it needs Ctrl or Cmd as well), which is why they also work while the chat
  box has the focus.
- **Two new transitions.** Heart opens the new image as a growing heart from
  the middle, undistorted in any window shape and covering every corner at the
  end. Smoke turns the old image itself into smoke: a ragged front runs up from
  the bottom, and what it reaches comes loose in its own colors, rises, swirls,
  turns white and drifts apart, different every time. It is a fluid simulation
  on the graphics card; without WebGL 2 a simpler smoke mask takes its place.
  Both follow the set duration and leave no mask
  or clip behind. If you change the image while a Heart is still opening, it
  finishes quickly instead of jumping into view.
- **Atmosphere.** A separate ambient setting with Smoke, Glitter, Snow and
  Cherry blossoms, drawn above the image and below Discord, with strength and
  speed. Smoke is a small fluid simulation on the graphics card: exhaled in
  breaths from the edges, dense at first, it rolls, floats and swirls for a
  long while before it drifts apart. Every frame is computed, so it stays
  smooth at any speed. It runs in a worker and needs WebGL 2. Atmosphere combines with Ken Burns and
  the other ambient effects, stands still while the window is hidden and, with
  "Pause when Discord is not focused" (off by default), without focus. Reduced
  motion stops the movement. The textures are drawn in code only while needed
  and redrawn once after you resize the window; with None nothing exists, not
  even a listener.
- **Ember and smoke.** Lets the cigarette in an image glow and smoke. Right-click
  an image, choose "Place ember and smoke" and click the ember, where its smoke
  rises to, the lips, and how strong the breath is: the stream holds together up
  to that point, then it fans out and moves on. "Straight up", "Ember only" and "Exhale only" skip
  steps. An image can have up to eight smokers, each with its own size and look.
  Marks can be dragged, and a click on one adjusts or removes only that ember
  or exhale. "In sync" makes several smokers start exhaling at the same moment,
  each breath still its own. Base width widens the smoke where it starts, for
  incense, candles or a fire instead of a cigarette.
  Scroll on the image to zoom in for placing points, drag with the right mouse
  button to move around, "Fit" shows the whole image again.
  Smoke can be blown out or just drift from the lips, to the side or toward the
  viewer. It rises because it is warm, cools down, hangs in the air and slowly
  spreads over the image; only a breath moves it. It clears away when the image
  changes, and nothing is drawn into the image itself. "Next without points" goes
  on to the next image, "Sliders for all images" copies the look to every image.
  Look and timing, including smoke strength, are set per image in the editor.
  The settings only hold the switches for ember and smoke, for the ember, for
  exhaling and for sparks, and a button that removes the points of all images.
  Ember smoke and exhaled smoke can have different colors; "Natural" makes the
  first bluish and the second slightly warm. As long as no image has points, nothing runs. The points belong to the
  content of the image and are not part of the ZIP export.
- **Parallax.** The image follows the mouse a little. A slider in the Image
  section sets the strength in percent; 0 (the default) is off and adds no
  listener.
- Settings sections Photo mode and Privacy, each with a reset. A reset never
  changes which categories are private or whether they are hidden.

- **Automatic backup outside Discord's storage.** The collection is copied to
  `DynamicBackgrounds-backup` inside the BetterDiscord folder. Each image is
  stored once as a file named after its content, and a state is a small list
  with name, category, favorite and position of every image plus the
  categories. At most three states are kept; when a fourth is made, the oldest
  goes, and image files that no state uses any more are deleted. A backup is
  made one minute after the last change to images, categories, favorites or
  order, never because the slideshow switched the image. At startup one is made
  if there is none or the newest one does not match the collection. An empty
  collection or a failed load is never backed up, so a bad state cannot push
  out the good ones. Before writing, the free disk space is checked and a
  warning appears if it is not enough.
- **Restore backup.** The manager menu lists the available states with date
  and number of images. After a confirmation the collection becomes exactly
  that state, including categories and favorites. Missing or damaged files
  stop the restore before anything is replaced.
- **Saving problems are reported.** If saving fails, a message names the cause:
  storage full, database blocked, database missing or recreated, or the error
  text. The save queue can no longer get stuck after a failed save.
- **Warning for a recreated database.** If the image database turns up empty
  after it once held images, a message points to Restore backup.
- **The overview shows where the running image comes from.** The category
  stack that holds the current image gets a frame in the accent colour and the
  Now label, like the image card inside a category, and its top card is the
  current image. It follows every change, including the slideshow while the
  manager is open. The small dot next to the category name is gone. If you
  browse that stack with the mouse, the current image returns to the top when
  the pointer leaves.
- **Settings view in the manager.** The gear opens a view with Back button and
  five sections: Playback, Transition, Ambient, Image and Category hover. Each
  has its own reset to the defaults. Transition and ambient effects are tiles
  with a small preview that plays only while the mouse is over the tile or
  right after you pick it. Position X and Y now have sliders.
- **Category hover effects.** Every time the mouse moves over a stack, it
  turns one image further: the top card goes to the back and the others move up.
  The effect decides how: Shuffle (lift and dive behind), Swing out (a sideways
  arc with a turn), Slide (flat, down and to the right), Spotlight (rises, grows
  and holds, then sinks), Hop (a quick jump that lands with a bounce) and Jelly
  (squash and stretch, the whole stack wobbles). Random gives every category
  its own effect until the manager is closed. A category with a single image
  only twitches. After the move all cards sit in their normal places, the new
  top card is never covered longer than the way to the back takes, and the
  effects respect reduced motion. The previews in the settings turn three
  cards the same way.
- **The holographic shine and the Now frame belong to the card.** A stack card
  is now an element that holds its image, so the shine and the frame move with
  it instead of staying behind. The shine appears only on the top card and the
  card that is travelling, only while the mouse is over the stack, and follows
  the pointer across that card. The frame stays on the card of the running image.
- **Reset for single values.** Every slider in the settings has a small reset
  button next to its number field. It sets just that value back to its default,
  takes effect at once and is disabled when the value already is the default.
- **A menu of its own for the three dots.** It matches the manager instead of
  Discord's context menu, with icons, a scrolling list that stays inside the
  window, Backup states and Open category as a second level with a Back entry,
  and the same confirmations as before. It closes on a click elsewhere, on Esc
  (the manager stays open), on a second click on the button and after an
  action, and works with the keyboard.

### Changed

- Only the display is filtered while private categories are hidden. Saving,
  backups, restoring and the ZIP export always work with every image; the
  export screen says so. Remove all favorites only touches what you can see, and
  the restore backup question says that images in private categories are
  replaced too. While private categories are hidden, neither the backup list
  nor that question shows a total number of images.
- The transition duration goes up to 10000 ms (3000 ms before).
- Deleting a private category asks first and says that its images are no longer
  private afterwards; the mark goes with the category.

- **Saving writes only what changed.** Images are written when they are new or
  changed, and deleted only when you delete them. Closing the manager saves
  through the same queue as everything else.
- **Images keep their ID for good.** Deleting and reordering no longer renumber
  them; the position is a separate field. Existing images get their current
  position once when the plugin starts. Reordering by drag and drop now moves
  the image you drag, also inside a category.
- **Adding from the Discord context menu uses the same path as adding in the
  manager.** The image is converted to WebP like any other and has a preview,
  and it appears in an open manager at once.
- **Back and Delete category are easy to tell apart.** Inside a category, Back
  has an arrow and a label and sits on the left. Delete category has a bin icon
  and a label, sits at the right edge, is neutral until you point at it and
  turns red only then. The confirmation before deleting stays.
- **Next background follows the slideshow's selection.** The button and the
  slideshow timer now share one selection, so favorites and category filters
  apply to the button as well, with the same order and the same shuffle rules.
- **Exported files are named after the original file.** The extension matches
  the image data, so a picture converted to WebP is exported as `.webp` instead of
  keeping a misleading `.png`. Images without an original name are called
  `background_<id>`. Duplicate names in the ZIP get `(2)`, `(3)` and so on, and
  names that differ only in capitals count as duplicates.
- **The slideshow updates an open manager.** The highlighted image and the list
  can no longer disagree.
- **Dropping or pasting files that are not images shows a message** instead of
  doing nothing.
- **The migration from the old Standard category runs once.** A category named
  Standard that you create yourself is left alone.

### Fixed

- **"View image" opens the media viewer again.** Discord had moved the function
  behind it, so the menu entry did nothing.

- **Switching the image while the settings were open could release the images
  of the open manager.** The code took the missing grid for a closed manager.
  It now asks whether the manager is open.
- **After the settings the window could not receive pasted images, and the new
  category field had no focus.** The focus is given back to the window when the
  settings close.
- **Image sliders act at once.** Grayscale, saturation, contrast and position
  no longer follow the transition duration; only the image change itself uses
  it. The blur transition keeps working.
- **Images could disappear.** Adding through the context menu while the manager
  was open, and the slideshow switching the image, could remove other images
  from storage. Saving never deletes images that merely are not in the list
  any more.
- **Reordering inside a category moved the wrong images.** The drop used the
  position in the filtered list as a position in the whole collection.
- **The context menu on messages could throw an error** on messages without
  forwarded content.
- **Favorites and category filters were ignored by the slideshow until the
  manager had been opened once after a start.** The slideshow now reads them
  from the settings.
- **The speed field of the ambient effects accepts nothing above its maximum.**
  A larger number is limited while you type, not only when you leave the field,
  and the arrow keys and the mouse wheel stop at the limit too. Other number
  fields in the settings menu and the settings panel stop at their maximum the
  same way.
- **An export larger than 4 GiB** is refused with a message. The built-in ZIP
  writer has no ZIP64 support and would have produced a broken file.
- **Restoring a backup no longer depends on the manager staying open.** The new
  images are written and the old ones removed in one transaction. If it fails,
  the old collection stays as it was and a message says so; the success message
  appears only after the write. Closing the manager during a restore can no
  longer leave the old images deleted without the restored ones.
- **Restoring a backup read the image files wrongly inside Discord**, so every
  file counted as damaged. They are read as bytes now.
- **A backup that matches the collection is checked against its files.** A
  missing or truncated image file is written again instead of being skipped.
  States now record the file size.
- **Damaged backup states no longer block cleaning up.** A state file that is
  not valid is moved to `stands-defekt` next to the `stands` folder and is
  never deleted automatically.
- **A failed save is not lost when the manager is opened later.** Pending
  additions and deletions are taken over when the manager loads, and the next
  save tries again.
- **A recreated database found while saving pauses the automatic backup**, as it
  already did while loading.
- **Opening the database has a time limit** with a clear message if it is
  blocked or does not answer; a connection that arrives too late is closed.
- **The Standard to Uncategorized migration cannot run twice**, even if writing
  the converted images failed once; the next save repeats the write.
- **Deleting an image while the manager closes cannot bring it back.** The image
  also leaves the in-memory copy, so no later save or load writes it again.
- **A backup state that is briefly locked is not treated as damaged.** It is
  read a second time before being moved, and a run that moved a state deletes no
  image files.
- **Images are rescued if Discord empties its storage during a session.** When
  the manager opens on a freshly recreated, empty database while images are
  still in memory, they are written back and a message says so. Automatic
  backups stay paused.

### Notes

- This is a major release because stored data is migrated once: every image
  keeps its ID for good and gets an `order` field, and the settings now have
  one source. Nothing has to be set up again by hand.

- The Photo mode and Privacy keys are stored in `photoKey` and `privacyKey`,
  the private categories in `privateCategories`, the switch in
  `privacyHidden` and the automatic mode in `privacyAuto`. Older settings
  files work unchanged.

- The settings have one source now. The manager, the slideshow and
  BetterDiscord's settings page read and write the same values, so a change in
  one place shows up in the others at once. BetterDiscord's page stays as it was
  and gained the category hover effect. Options that exist only there: enable
  drop area, override theme CSS variable, context menu entry and Delete Database.
- The old settings menu on the gear is gone; everything it offered is on the
  new settings view.
- The backup folder is created next to the plugins folder, for example
  `%APPDATA%\BetterDiscord\DynamicBackgrounds-backup`. It holds an `images`
  and a `stands` folder and can be deleted at any time; the next change makes
  a new backup.
- When a new state has fewer than half the images of the largest existing one,
  the largest is kept and the oldest of the others is dropped instead. If the
  image database turns up recreated, automatic backups are paused until you
  restore a backup or restart Discord.
- Internal cleanup: unused module lookups (spinner, focus lock) and unused
  upload bookkeeping are gone, the two preload routines are one, and the
  context menu and the category list are no longer rebuilt on every render. A
  real change of the background (slideshow, Next, clicking an image) now goes
  through a single function, separate from the hover preview.
- The new `order` field is added to the stored images automatically. Older
  versions ignore it, so going back keeps all images.

---

## 3.12.1

### Changed

- **Uncategorized comes last in the remaining lists too.** The category
  buttons of the slideshow filter in the settings and the category choice on
  each image card are now sorted like the manager, with Uncategorized at the end.

### Fixed

- **ZIP import has size limits.** A single image larger than 100 MB is
  skipped and counted as failed, and a ZIP that states more than 4 GB in total
  is refused with a message. Entries are also checked while they are unpacked,
  so a file that contains more data than it states is stopped instead of
  filling the memory.

---

## 3.12.0

### Added

- **Import ZIP.** The manager's menu has a new entry next to Export ZIP. It
  reads a ZIP such as the one the export creates: each top-level folder becomes
  a category, files outside any folder go to Uncategorized. Only images are
  taken. Images that are already there (same category, same size) are skipped.
  A progress bar shows the import, and a message at the end says how many
  images were imported and skipped. Images go through the same steps as when
  you add them by hand (conversion to WebP, preview, dimensions).

### Changed

- **The mouse wheel no longer flips through a category stack.** It caught the
  wheel and stopped the list from scrolling. Stacks still flip on hover.

- **Uncategorized always comes last.** It used to be sorted in at U; now it
  follows the last category everywhere categories are listed in order.

### Fixed

- **The settings no longer depend on Discord components that load late.** The
  section titles in the plugin settings are looked up when needed and fall back
  to a plain heading, so a missing component cannot break the page.
- **The plugin's own text fields are used for number input.** The Discord
  component it looked for no longer exists, which caused a warning at every
  start.
- **A failed first load can no longer wipe the collection.** Nothing is saved
  before the images have been read successfully.

### Notes

- Importing a WebP image converts it again, like any added image, so images
  restored from an export are re-encoded once more.
- ZIP64 archives and encrypted entries are not supported.

---

## 3.11.0

### Added

- **The manager has a new header.** The current image is its background, with
  the selection and the position in it next to a large play button. A ring
  around the button shows the time until the next image. Next and Shuffle sit
  beside it.
  When the image changes, the new one is dealt in like a card, shown together
  with a small preview card.

- **The accent colour comes from the current image.** It glides along with the
  image and a wave of colour runs out from the play button. Text on the accent
  switches between light and dark automatically.

- **One toolbar replaces the two rows of chips.** It holds the switch between
  all images and favorites, the category field, buttons for adding images and
  for the more-actions menu, and the settings button.

- **Add tiles at the end of the grid.** With **Enable drop area** switched on,
  the whole manager accepts dragged images.

- **Category stacks lean toward the mouse and glow in the accent colour.** They
  show their image count as a badge, and the mouse wheel flips through a stack.
  The riffle on hover is softer.

- **Opening a category flies its cards out of the stack** into their places,
  and back again when it closes.

- **Image tiles have a holographic shine that follows the mouse.** The current
  image has a ring and a "Now" marker. Marking an image as a favorite plays a
  small confetti burst. Delete asks on the tile itself, and the tile drops out afterwards.
  Resolution, size and format show on hover.

- **The window unfolds from the toolbar button.** The header buttons are
  magnetic, and a soft light follows the mouse.

- **Views for an empty library and an empty category, loading placeholders and
  a styled error tile.** Empty categories appear in the overview and can be
  opened. The ZIP export shows its progress.

### Changed

- **The settings page uses the accent colour, and all visible text is English.**
  Some labels were German before, for example "Diashow aktivieren".

- **Motion follows the system setting for reduced motion.**

- **The manager is still when nothing happens.** Apart from the progress ring,
  nothing animates; effects run on mouse movement, clicks and image changes.

- **Add-image buttons always use the selected category.**

### Fixed

- **The manager no longer runs past the right edge of the Discord window.**
  Discord's popout shell has a fixed width of 420px, and the manager is wider,
  so it was cut off.

- **Opening the manager just before a slideshow change left the background
  empty until the next change.**

## 3.10.2

### Fixed

- **Adding an image after deleting one no longer overwrites another image.**
  New images got the id `number of images + 1`. After a deletion that number
  already belonged to an existing image, and since the id is the IndexedDB key,
  saving the new one silently replaced it. New images now get the highest
  existing id plus one.

## 3.10.1

### Fixed

- **With shuffle off, the slideshow goes through categories alphabetically
  again.** It used to jump from A straight to E with two C categories in
  between.

  There was no ordering at all. The list comes from IndexedDB `getAll()`, which
  returns records in key order, and the key is the auto-incrementing `id`. So
  sequential mode ran in **upload order**, and categories came up in whatever
  order their images had once been added.

  It is sorted with the same comparison the manager already used for its own
  category list, so what you see and what plays now match. Within a category the
  order stays by `id`, which is how the images appear in the grid.

  Both paths were affected and both are fixed: the slideshow tick and the
  **Next background** button each had their own selection logic, and they now
  share one comparison function so they cannot drift apart again.

- **The manager window is opaque again.** Since 3.10.0 it had been see-through,
  with the wallpaper showing through its own surfaces.

  Making Discord's surfaces transparent turned out to include the plugin's own
  interface, which took its colours from `var(--background-secondary)` and
  `var(--background-tertiary)`. The fallback in those `var()` calls never
  applied: the variable is defined, just as `transparent`.

  The manager now uses fixed colours.

---

## 3.10.0

### Added

- **The plugin now works on its own, without a theme.** Until this version it
  did not: Discord paints its own surfaces completely opaque, so the image was
  drawn correctly and then covered up. A background image plugin that shows no
  background image unless you also install a theme.

  Discord's background variables are set to transparent whenever the plugin is
  enabled. There is no switch for it, on purpose. Having to find an option
  before a background appears would make the feature look broken rather than
  configurable.

  Themes are unaffected. BetterDiscord loads `bd-themes` after `bd-styles`, so a
  theme's own values win over the plugin's at equal weight. The plugin overrides
  Discord's defaults, a theme overrides the plugin. Nothing to switch either
  way, and no `!important` anywhere in it.

  If a theme paints its own background over the image, **Override theme CSS
  variable** is still the answer, unchanged. That setting is about a theme's
  background variable and has nothing to do with transparency.

### Changed

- Dimming now defaults to `0.3` instead of `0`. With surfaces transparent, text
  sits directly on the image, and on a bright wallpaper it is barely readable
  undimmed. Existing installations keep whatever they have set.

---

## 3.9.2

### Changed

- Accent colours are worked out at most once per image instead of on every
  switch. Two stages: the same image source in a row does nothing at all, and a
  small table remembers what was already calculated.

  This matters for the hover preview above all. Moving across the grid switches
  the background constantly and puts the previous one back on leaving, and each
  of those was a full decode for a result that was already there.

  The table is capped at 200 entries and cleared on shutdown, because its keys
  are object URLs that stop pointing anywhere once they are revoked.

---

## 3.9.1

### Fixed

- **The manager closes again when you click outside it.** It had to be closed
  through its own toolbar icon, stayed on top of everything, and did not go away
  when another plugin's panel was opened.

  Two separate causes, both of which had to go.

  Discord removed `trapClicks` from the module the plugin looked the layer
  container class up in. The lookup returned nothing, the selector became
  `.undefined`, and the effect bailed out before registering any click handlers.
  The lookup now falls back to `layerContainer`, and it no longer bails out at
  all: it falls back to the attribute selector, and failing that to the window
  itself. A missing Discord class may make a feature less precise, never switch
  it off.

  The second one only became visible after that: the guard that keeps the window
  open while you use a context menu inside it listed `[class*="layer"]`, and
  Discord puts the whole app under `layer__ baseLayer__`. It matched every click
  anywhere, so the condition was always true. The question is now asked the
  other way round: anything inside the base layer is ordinary app content and
  closes the window, anything above it does not. If the base layer cannot be
  found either, it deliberately falls back to closing, which is the harmless
  direction.

---

## 3.9.0

### Added

- **Two accent colours are published from the current background image**, as the
  CSS variables `--db-accent-1` and `--db-accent-2`. They are rewritten on every
  image change, including the hover preview. Any theme can read them; the plugin
  itself does not use them.

  [LovelaceSettings](https://github.com/Enjuchan/LovelaceSettings) 1.5.0 has a
  switch that points the Lovelace glow at them, so the glow follows the
  slideshow.

  The two colours are picked from a hue histogram of the image at 64 pixels
  wide, weighted by saturation so a large dull area cannot crowd out a small
  vivid one, and the second colour has to sit at least 60 degrees away from the
  first so you do not get the same tone twice.

  Saturation and lightness are lifted into a range where a glow actually glows.
  On dark wallpapers the hue comes from the image while the brightness does not,
  which is deliberate: the raw values are usually too dim to read as light.

  Resizing to 64 pixels first means an image change decodes about 4,000 pixels
  for this instead of four million.

---

## 3.8.0

### Added

- **The grid draws thumbnails instead of full-resolution images.** Every image
  now carries a small 480px WebP copy alongside the original, and the library
  view uses that.

  What made this worth doing is that file size was never the issue. A decoded
  image costs `width × height × 4` bytes in memory no matter how well it
  compresses. Measured against a real library: 2688×1536 is 600 KB as a file and
  15.8 MB once decoded, a factor of 26. And because categories are shown as
  fanned stacks of five cards side by side, practically the whole library is
  painted at once. For 34 images that came to roughly 537 MB, all of it to fill
  cards 240px wide.

  With thumbnails the same library needs about 18 MB.

  The originals are untouched. They are still what you see as a background, what
  the hover preview loads, and what the ZIP export writes.

- Images uploaded before this version get their thumbnail generated in the
  background the next time the manager is opened, one at a time so nothing
  stutters, and it is stored afterwards. Until a thumbnail exists the grid falls
  back to the original, so it may be slow once but is never blank.

---

## 3.7.2

### Changed

- **The plugin now goes by one name everywhere.** Console messages, the toolbar
  tooltip, the window heading, the context menu entry and all CSS class names
  say `DynamicBackgrounds`. Until now the code carried a mix: some messages were
  tagged `[BackgroundManager]`, others `[DynamicBackgrounds]`, and every CSS
  class used the `BackgroundManager-` prefix.

  That prefix was inherited from the plugin this one started out from, see
  Credits below. Nothing about your stored images or settings is affected: the
  database has always been called `DynamicBackgrounds` and the settings key
  comes from the file name.

  Lovelace 3.0.2 accepts both the old and the new class name, so an older copy
  of either one keeps working while both updates make their way around.

### Added

- **Credits for the original.** This plugin started from
  [BackgroundManager](https://github.com/Naru-kami/BackgroundManager-plugin) by
  Naru-kami and still contains code from it. The MIT licence requires the
  original copyright notice to be kept, and it had been missing. `LICENSE` now
  names both holders, and the README has a Credits section.

### Fixed

- Six leftover debug messages in the image download path wrote to the console on
  every download. They logged the blob size, the source URL and the file name,
  which was useful while that code was being written and pure noise since.

---

## 3.7.1

### Fixed

- **The whole client no longer jumps up and down by a few pixels while an
  ambient effect is running.** Every few seconds the interface ticked upwards
  and back, and the header row was clipped at the top edge of the window while
  it was displaced.

  Ambient effects enlarge the background container with `transform: scale`, by
  between 2% and 14% depending on the effect. That overscan is deliberate:
  without it, panning would reveal the edges of the image. But a transformed
  element counts towards the scrollable area of every ancestor with its
  enlarged box, and the container is absolutely positioned. The app grew past
  the window, measured at 1626px inside 1610px.

  Discord's own mount point keeps `overflow: hidden` yet still scrolls
  programmatically. As the animation ran, the height oscillated, the browser
  kept correcting the scroll offset, and everything shifted by 16px and back.

  The background layer now clips to the window. Nothing looks different, since
  the overscan was never visible in the first place.

  Only the container itself could not be the place to fix this: it *is* the
  enlarged element, so its own box overflows regardless of how it treats its
  children.

- **Everything the user sees is English again.** One toast after downloading an
  image and four console messages had been left in German, sitting between
  otherwise English ones. Code comments stay German; the line runs between
  comment and output, not between file and file.

---

## 3.7.0

### Changed

- **Scrolling is smooth again, and switching servers or channels is noticeably
  faster.** The background layer carried `background-attachment: fixed`, which
  tells the browser it must not hand the image to the GPU and has to repaint
  the whole surface on every scroll. At roughly two million pixels, on every
  movement in the channel list, DM list or chat.

  It was never needed: the layer is absolutely positioned and fills the
  viewport, so it does not scroll along in the first place. And once an ambient
  effect runs, its transform makes the container the reference frame, at which
  point `fixed` behaves like `scroll` anyway.

- Filters and blur now only apply when they actually do something. They used to
  sit on both full-screen layers permanently, even at neutral values -
  `grayscale(0%) contrast(100%) saturate(100%)` and `blur(0px)` change nothing
  visible but still cost a compositing layer each, and `backdrop-filter`
  additionally reads back the page behind it. Two `data` attributes now switch
  the rules on, set whenever a value leaves its default.

- `mix-blend-mode` is limited to the duration of an image change. It is only
  needed while both layers are visible at once, so the crossfade does not dip;
  the rest of the time it merely forced both into separate layers.

- The inactive layer is now `visibility: hidden` outside of transitions. At
  `opacity: 0` the browser skips painting it but still keeps the layer and its
  filters around.

### Notes

The measurement that found this: two elements of 1997×1678 with an active
filter, one of them invisible. The filters were the obvious suspect and got
fixed first, but they were not the bottleneck. `fixed` is a single word inside
a `background` shorthand and easy to miss - the symptom, scrolling stutter,
pointed straight at it.

---

## 3.6.3

### Fixed

- All user-facing text is English again. The update notice added in 3.6.0 was
  written in German (`Aktualisieren`, `ist verfuegbar`, `Update fehlgeschlagen`)
  while the rest of the interface is English.
- A handful of older strings had the same problem and are translated now: the
  context menu entries **View image**, **Save image** and **Category**, the
  favourite tooltip, and the clipboard and download toasts. One of them sat
  directly next to an English message in the same `catch` block.

Code comments stay German - they explain reasoning to whoever edits the file,
not to whoever uses it.

### Changed

- The update notice now closes itself once the update has been written. It used
  to stay on screen after a successful update, leaving an offer for a version
  that was already installed.

  BetterDiscord hands the button handler a dismiss function as its first
  argument; it was simply being ignored. If the write fails the notice stays on
  purpose, so the update can be retried.

---

## 3.6.1

### Fixed

- The update button did nothing except log `Cannot read properties of
  undefined (reading 'writeFile')`. The download and the version comparison
  worked, but writing the file used `fs.promises.writeFile`, and the `fs`
  module Discord's renderer hands out through `require` has no `promises`
  property. It now uses the callback form of `writeFile`, which is what every
  other plugin in the wild does.

---

## 3.6.0

### Added

- Update check. On start the plugin fetches its own file from GitHub, compares
  the `@version` in the header, and offers a notice with an "Aktualisieren"
  button if a newer release exists. Accepting it rewrites the plugin file;
  BetterDiscord picks up the change and reloads on its own.

### Notes

The `@updateUrl` field in the header had been there since earlier releases but
did nothing - BetterDiscord does not act on it, so without code behind it the
entry was decoration. This release adds that code.

The download goes through `BdApi.Net.fetch`, not `fetch`: Discord's content
security policy blocks requests to outside hosts from the renderer.

The downloaded text is checked for a parseable `@version` before anything is
written. A wrong URL returns an HTML error page with status 200, and writing
that over the running plugin would break it.

---

## 3.5.0

### Changed

- The fallback category is now called **Uncategorized** instead of the German
  "Standard". Existing images and settings are migrated automatically on load,
  including selected category and slideshow filters - the name is stored on
  every image, so renaming it alone would have left them in a group that no
  longer exists.
- The export dialog is in English: "Download images", "All as ZIP", "Image 1".

### Added

- Deleting a category now asks for confirmation and states how many images
  will be moved to Uncategorized. Empty categories are deleted without a
  prompt - there is nothing to lose.

### Notes

The fallback category still cannot be deleted, by design. Deleting any other
category moves its images here rather than deleting them, so it has to exist.

---

## 3.4.3

### Changed

- Removed the remaining "this used to be broken, here is why" comments. What
  a past bug was is history and belongs in this file; the code only needs to
  say what it does now.

---

## 3.4.2

### Changed

- Trimmed code comments. Explanations of what a past bug was and how it was
  fixed belong in this file, not in the source. Comments that state where
  something lives or why a non-obvious approach was chosen were kept.
- Removed the versioning block from the plugin header - it duplicated the
  rules at the top of this file.

---

## 3.4.1

### Fixed

- Removed two properties the plugin attached to the global `window` object.
  BetterDiscord's guidelines forbid this outright ("Plugins must not modify
  global variables, global objects"), and `stop()` never cleaned them up, so
  they stayed behind after disabling the plugin. The slideshow filter state
  now lives on the plugin's own object.
- `stop()` now releases the cached image list. It previously kept every image
  in memory while the plugin was disabled.
- A running live preview no longer lingers when the plugin is disabled
  mid-hover.
- Two remaining German strings in the category dropdown.

---

## 3.4.0

### Changed

- ZIP export no longer loads JSZip from a CDN. The plugin now writes the ZIP
  format itself in about 80 lines. Since images are already compressed as
  WebP, JPEG or PNG, entries are stored without deflate - the size difference
  is negligible. This was required for submission: BetterDiscord's guidelines
  forbid libraries loaded at runtime.
- Duplicate filenames within a category are numbered instead of silently
  overwriting each other when extracted.
- Full change history moved from the plugin header into this file.

---

## 3.3.1

### Fixed

- Images vanished without trace when their category was no longer listed in
  the settings. The grid iterated over the registered category list rather
  than the groups that actually existed, so the images stayed in the database
  but were unreachable through the interface. Orphaned categories are now
  displayed and automatically written back into the settings.
- The "Slideshow" heading wrapped onto two lines.

---

## 3.3.0

### Added

- Toolbar split into two labelled rows: **Slideshow** controls what is
  playing, **Library** manages the collection.
- The slideshow can be paused and resumed directly from the toolbar.
- **Next** skips to the following image without opening settings.
- **Export ZIP** is visible again instead of hidden in the overflow menu.
- Filter chips spell out their state: "Favorites only" / "All images".

### Changed

- The dot marking the active category is now pink.
- Category tiles lift on hover instead of gaining a background panel.
- Overflow menu and settings form their own group on the right.

---

## 3.2.1

### Fixed

- The slideshow never restarted after a live preview. Clicking an image
  discarded the preview state silently, so the following cleanup bailed out
  early and left the slideshow paused.
- The slideshow now resumes exactly where it stopped, waiting out the
  remaining time instead of restarting the full interval.

### Changed

- The category filter is a labelled chip like the others, rather than a bare
  icon between two framed controls.
- Overflow and settings buttons match the chips in height and corner radius.
- Category tiles lift slightly on hover.
- The category holding the current background is marked with a dot.

---

## 3.2.0

### Changed

- Toolbar rebuilt with labelled chips instead of bare icons. Rare and
  destructive actions moved into an overflow menu.
- The "Categories" pill was removed - it led to the same place as clicking a
  tile. Empty categories are reachable through "Open category".
- Live preview switches instantly and pauses the slideshow, instead of
  triggering a full transition on every hover.

---

## 3.1.1

### Fixed

- The drop area did not react while dragging: the rule targeted a class name
  that does not exist.
- No glow was visible on the category overview - the cards receive their
  shadow through inline styles, which override any stylesheet.

---

## 3.1.0

### Added

- Live preview: hovering an image in the grid shows it as the real background
  after a short delay, and moving away restores the previous one. Nothing is
  saved.
- Subtle glow treatment: ring around the active image, light edge on hover, a
  reacting drop area, a warm glow on set favourites, and a light edge along
  the top of the window.

### Changed

- ZIP export sorts images into folders by category instead of a flat list.
  Categories and favourites live only in IndexedDB, so without folders the
  organisation was lost on restore.

---

## 3.0.0

### Added

- Ambient effects as a separate setting, independent of the transition:
  Ken Burns, Drift, Breathe, Film grain, Scanlines, Glitch.
- Speed slider for ambient effects (10-600%).
- Reset button on every numeric slider.
- New transitions: Slide (from bottom), Zoom out, Spin, Iris.
- Category tiles show name and image count permanently.

### Changed

- Interface language is now English throughout.
- The category stack animation runs as one continuous movement instead of
  three separate phases.
- Category tiles show three fanned cards instead of five and take half the
  vertical space.
- Transition selection uses a submenu instead of a native dropdown, which the
  operating system rendered and which could not be styled or reliably clicked.
- The drop area shrank from 120px to 62px.

### Fixed

- `openDB` never created missing object stores, producing a permanent
  `NotFoundError` with no way to recover.
- A missing `<bd-themes>` element disabled the entire plugin through an
  unhandled type error.
- `setProperty` ran on every DOM mutation without throttling.
- Number inputs in the settings popout accepted no keystrokes, because
  Discord's context menu consumed them.
- Curtain discarded the opacity transition; Wipe left its mask in place,
  leaving part of the image permanently translucent.
- Blur and Blur-to-Focus overwrote the grayscale and saturation sliders.
- Parallax overwrote the horizontal and vertical position sliders.
- The Glitch burst scaled with the speed setting instead of only its interval.

### Removed

- Transitions Pixelate and Particle Dissolve - both had no visible effect.
- Transition Flip - `rotateY` on a full-screen layer stutters in Electron.
- Duplicates 3D Cube and Blur to Focus.

All removed values are remapped automatically on load.
