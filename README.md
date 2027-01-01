# Fall into 2027

A new year website with no bottom. The zero in 2027 is a hole: tap it and fall through ten worlds, each one hidden inside the last, until you land back where you started.

**Live site:** https://rishit-new-year-2027.netlify.app

**Make your own:** https://fall-into-2027.netlify.app

![Six of the worlds](preview.jpg)

## Controls

- **Tap** to fall into the next world
- **Hold** to fall faster
- **Drag** or scroll to move up and down
- **Down and up arrow keys** work too

## The worlds

Name sign, 2027, eye, cup of chai, whirlpool, record player, sunflower, tiny planet, deep space, hearts, and round again.

## How it works

- Every world is drawn in code on one HTML canvas, so it stays sharp at any zoom. There are no image files.
- Each world has a round hole of the same size in its centre, and the next world is drawn inside it at 1/11 scale. Zooming in by 11 times lands you exactly in the next world, which is what makes the loop endless.
- The pops, whooshes and chords are made live with the Web Audio API.
- It lowers its own resolution on slow phones, and respects the "reduce motion" setting.
- Plain HTML, CSS and JavaScript. No framework and no build step.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The site, with a message box |
| `make-your-own.html` | A version where anyone can add their name and get their own link |
| `preview.jpg` | The picture above |

## Run it

Open `index.html` in a browser.

The message box uses Netlify Forms, so it only sends when the site is hosted on Netlify with form detection turned on. Messages are stored in Netlify, never in this repo.

## Credits

Idea and direction by Rishit. Built with Claude.
