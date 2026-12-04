# Arup Maity — Portfolio

Gen AI Artist & Video Editor portfolio.

**Live site:** https://arup-maity-portfolio.vercel.app

## What is in here
- `index.html` — the whole website (design, text, animations, list of work)
- `assets/work/` — thumbnails for each piece of work
- `assets/prev/` — short silent preview clips that play in the grid
- `assets/vid/` — full videos with sound (open when a card is clicked)
- `assets/` other folders — logos, icons, portrait, QR code

## Add new work
Open `index.html`, find `const WORK=[`, and add a line like the others.
Put the thumbnail in `assets/work/`, the 4-second preview in `assets/prev/`
and the full video in `assets/vid/`, all with the same name.

## Put changes live
Hosted on Vercel (account: Team Arup, project `arup-maity`).
From this folder run:

    npx vercel@latest deploy --prod --yes --scope team-arup --archive=tgz

Or connect this GitHub repo to the Vercel project once
(Vercel → project → Settings → Git) and every push goes live automatically.
