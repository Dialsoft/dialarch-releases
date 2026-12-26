# DIALARCH release notes

> Split the Arrow: a multiplayer archery game in ANSI for The Major BBS v10
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y` section becomes a GitHub release (zip and
Setup.exe) and is shipped in the package as DIALARCH\DIALARCH.RLN.

## v0.1.2 (2026-12-26) Whole pictures

> Rows no longer break at the right edge of the screen

Fixed
- The BBS wraps words in a line that reaches column 80, also in a full
  screen picture. Rows lost their right end, which landed at the start of
  the next row. DIALARCH now places the cursor again before a line gets
  that long.
- The BBS counts sound commands as text as well, and could put a line break
  into the picture just before a sound. That no longer happens.
- No more stray letters after a screen transition. An update could stop
  halfway, and what it left out stayed on the screen.

Nothing else has changed. Players, scores and your settings stay as they
are.

## v0.1.1 (2026-12-25) The Dialsoft installer

> The same installer as DIALMENU, with the animated logo

- New installer and uninstaller: animated Dialsoft logo, live checks of the
  folder, a progress bar, and a last page that says what to do next.
- It finds the BBS on other drives, and notices by itself when you shut the
  BBS down.
- Updates keep what you changed in DIALARCH.MSG. The old file is saved in
  DIALARCH\BACKUP as well.
- Uninstall from Windows Settings > Apps. Players and high scores stay
  unless you tick the box to delete them.
- The game itself is the same as v0.1.

## v0.1 (2026-12-25) First release

> Three taps of the space bar, six worlds, one very small gold spot

The game
- One key: SPACE stops the sights left and right, then up and down, then
  lets go of the bow. Power has to be in the green; hold too long and your
  arms shake.
- The firing line: up to eight archers on a turntable that turns to the
  next one after every arrow. Everybody watches every shot. Join any time.
- Solo games against the ghost of the best score, arrow by arrow.
- A daily challenge: the same ranges and wind for everybody, one try.
- Six ranges: Castle Yard, Pirate Deck (the ship rolls), Frozen Lake
  (arrows bounce off the ice), Clock Tower (shoot past the pendulum),
  Dragon Flyby (the target is on the dragon) and Deep Space (planets bend
  your arrow).

Points
- Rings are worth 1 to 10, the gold middle 25. Good shots in a row count
  double, triple, up to five times.
- Split an arrow that is already in the target: 250 points, and the whole
  BBS is told, except people who are busy or have pages off.
- High scores for today, this week, all time and the daily challenge, plus
  the best at every range. Three initials, as in an arcade.

Look and sound
- The camera flies into each range, rides behind your arrow and zooms in
  on the hit. Twelve kinds of transitions between screens.
- Nine tunes, one for each range, and 23 sound effects in stereo, for
  DialComm and SyncTERM; ANSI music for others.
- 16 colors everywhere, 256 for terminals that have them.

Fair play
- Line delay is measured before every turn and made up for, so a caller
  far away hits what he sees.
- An archer who falls asleep doesn't hold up the line.
- A hangup keeps the score so far.

For the sysop
- 48 settings on three setup screens inside the game. All work at once.
