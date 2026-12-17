# Eight Tiny Rules: an explorable explanation

**Can eight tiny rules make something wild?**

An explorable about elementary cellular automata, made for
[Hack Club Explorables](https://explorables.hackclub.com).

A row of black and white cells follows 8 simple rules about its neighbors.
You flip the rules, and the picture changes right away.

## What you can do

- **Watch the page draw itself.** The hero background is a live automaton. Move your mouse or finger across it to disturb it.
- **See one step up close.** Hover over a cell to see which three cells it looked at and which rule it used.
- **Press play** and change the rules while the world is running. Drag across the picture to drop new black cells into it.
- **Pick colors:** Neon, Sunset, Ocean, Ember (colored by cell age) and Mono.
- **Turn on sound.** Each part of the row plays a note when it is mostly black.
- **Try famous rules:** 90 (triangles), 30 (looks random), 110 (can compute), 184 (traffic).
- **Change one rule at a time**, mirror a rule, or swap black and white.
- **Browse all 256 rules** in one gallery.
- **Save your picture as an image** or **copy a link** to the exact rule and colors you picked.

## The four parts (from the tutorial)

- **Question:** can 8 tiny rules make something wild?
- **Input:** the 8 rule boxes, the rule number, play/speed, and painting on the picture
- **Math:** each rule number is a binary number; a cell's next color is one bit of it
- **Picture:** glowing rows of cells, drawn downward through time

## Run it

No build step. Open `index.html` in a browser.

## Files

- `index.html`, `style.css`, `app.js`

## Deploy (free)

GitHub Pages, Netlify or Vercel. It is a static site.

## Submission checklist

- [ ] Live link works on desktop and phone
- [ ] Public GitHub repo with this README
- [ ] Add a screenshot or a short screen recording to the repo
- [ ] Submit before **Mon, 28 Dec**
