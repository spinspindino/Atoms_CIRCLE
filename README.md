# ATOMS Circle

An experimental drum machine where each bar is a clock face.

![ATOMS Circle screenshot](screenshot.png)

ATOMS Circle is a circular step sequencer. Every drum has its own ring, and
the hits on a ring join into a shape while a hand sweeps around the clock.
A song loops through 4 to 8 bars. All sounds are made live in the browser
with the Web Audio API, so there are no samples to download.

It is a single HTML file with no build step and no dependencies.

## Play it online

**[atoms-circle.spinspindino.com](https://atoms-circle.spinspindino.com)**

## Run it locally

1. Download `index.html`.
2. Open it in a modern browser (Chrome, Safari, Firefox or Edge).
3. Press **PLAY** (or the space bar).

That's it. It also works on a phone.

## Features

- **Circular sequencer**: tap a ring to add a hit, tap again to accent it,
  and once more to remove it. Rings go from the centre out.
- **Bars**: add, remove, copy, paste and clear bars. *Follow* keeps the view
  on the bar that is playing.
- **Transport**: tempo, tap tempo and time signature.
- **Groove generator**: about 30 groove styles (house, techno, garage,
  hip hop, trap, footwork and more), with swing and variation controls.
  *Mutate pattern* keeps the core beat of the style, changes the rest and
  adds a fill every 4th bar. Locked tracks are never changed.
- **Sound engine**: several synthesized drum kits.
- **Track matrix**: mute, lock and fine-tune each drum.
- **Undo**, and **Files** to save, open and delete songs.

## Where your songs are saved

Songs are saved in your browser's local storage on your own device. Nothing
is sent to a server. Clearing your browser data deletes your saved songs.

The page loads the Inter font from Google Fonts. If you are offline it falls
back to your system font and everything still works.

## Part of DIVA

ATOMS Circle is one of the experimental tools in the DIVA project.

## License

MIT. See [LICENSE](LICENSE).
