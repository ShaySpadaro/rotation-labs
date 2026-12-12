# Rotation Lab By Shay Spadaro

An interactive 3D volleyball rotation and play visualizer. Pick a rotation, see where everyone stands in serve receive, run a full play (serve, pass, set, attack), call different attack routes, and walk through defense against 13 different opponent attacks.

I built it during my season playing professional volleyball in Slovenia. I  serve receive every day, and the hardest thing to explain to younger players is rotations. People learn them from static diagrams or by watching film. I wanted something you can move around and play with.

**Live demo:** https://shayspadaro.github.io/rotation-labs/

![Serve receive in rotation 1, with player names and numbers on their backs](docs/screenshots/serve-receive.png)


## What it does

**Offense**
- 5-1 and 6-2 systems, all six rotations, numbered the American way (1 = setter in zone 1, 2 = setter in 6, and so on)
- Serve receive formations that are checked live against the overlap rule. If you drag a player into an illegal spot, it tells you exactly which pair is overlapping.
- Base positions for when your team is serving
- Full play animation: opponent serve, pass, setter release, set, attack, with every hitter running a real approach and arm swing
- Play calls for each hitter: high ball, go, shoot, 31, 1, back 1, slide, pop, back 2, pipe, bic, 30, D, plus one-tap presets
- An offense editor: drag where each hitter starts the approach, where they take off, how the route bends, where non-hitters cover and where the setter target is

![Slide play: the middle runs behind the setter while every hitter runs their route](docs/screenshots/offense-slide.png)

<img src="docs/screenshots/edit-offense-map.png" alt="Offense editor on the court map: drag approach starts, takeoffs and the setter target" width="360">


**Defense**
- Perimeter and rotational defense
- 13 opponent attacks: outside high/go/shoot, middle 1/31/back 1/slide, opposite high/shoot, pipe, bic, D and setter dump
- Auto, single, double or triple block
- 8 shot outcomes: line, cross, sharp angle, tip, roll shot, deep corner, off the block and stuff block. Whoever is closest to the shot digs it.
- A defense editor: drag where each player digs against each attack

![Double block on their outside, with the back row in perimeter defense](docs/screenshots/defense-block.png)

![Side view of the block and dig](docs/screenshots/defense-side.png)


**Team**
- Paste a roster straight from a spreadsheet (number, last name, position)
- Pick a starting lineup. Anyone can play any spot.
- Names and numbers show up on the players' backs
- Team codes: pack your whole setup into one code and load it on any device, no account needed

![Team tab: paste a roster, pick a lineup, share a team code](docs/screenshots/team.png)

<img src="docs/screenshots/mobile.png" alt="Rotation Lab on a phone" width="300">


## How to run it

It's a single HTML file with no build step. Open `index.html` in a browser, or host the folder anywhere that serves static files.

To publish with GitHub Pages: push this repo, go to **Settings → Pages**, set the source to the `main` branch root, and it goes live at `https://<your-username>.github.io/<repo-name>/`. When it's hosted, the **Copy team code** button copies a link instead, so you can send someone a link that opens with your whole setup loaded.

## Tech

- Plain JavaScript, HTML and CSS in one file
- [three.js](https://threejs.org/) r128 for the 3D court, loaded from a CDN
- An SVG court map for the top-down view and drag editing
- `localStorage` for saving, and `CompressionStream` with base64url for team codes

There's a deeper write-up of how it works and why in [docs/DESIGN.md](docs/DESIGN.md).

## How it was built

I designed the volleyball side: the systems, the formations, which rotations switch and which don't, the route names my teams have used, and how the defense should react. I built it with Claude (an AI model) as my coding partner, iterating in plain language and testing every change against how the game actually works on the court. The design doc covers the decisions and trade-offs.

## Known limitations

- The formations and routes are a reasonable starting point, not gospel. Every team runs things a little differently, which is why the editors exist.
- The opponent is just a setter and one hitter. There are no opposing blockers on offense and no decoys on defense.
- Shots always go to the nearest defender, so you'll never see a ball drop in a seam.
- Team codes are snapshots, not live sync. Change something and you share a new code.

## What's next

- Plug in real match data so you can see actual passing or attack patterns on the court, not just the ideal version
- Live-synced team accounts, so a coaching staff shares one playbook
- Export a play as a short video clip
