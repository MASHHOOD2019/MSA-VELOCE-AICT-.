# MSA VELOCE

Luxury and hypercar rental website for MSA VELOCE, built with React and Vite.

Author: Mashhood Ali

MSA VELOCE is a dark, video-led showroom site. The home page opens with a
full-screen hero video and the line "Velocity Luxury Legacy at Your Command",
then shows a fleet of 14 cars, each with a photo, a daily price, a top speed
and a power figure. There is no booking system and no payment step. Picking a
car builds a pre-written WhatsApp message for that car, with its name, price,
top speed and power filled in, and opens it in WhatsApp. That is the whole
booking flow: the site shows the cars and hands the conversation to WhatsApp.
A third section, "The Founders", shows three people: Mashhood Ali (CEO &
Owner), Shayan (CEO & Deal Maker) and Aryan (Operations Partner).

Live site: https://msa-veloce-aict-4pll.vercel.app

## Screenshots

Real renders of the live site, captured 11 Dec 2026 in headless Chromium
on this VM. The live site returned HTTP 200, all 14 fleet photos loaded,
and the page showed no console errors.

![Home page, desktop 1280px](../screenshots/msa-veloce-aict/homepage-1280.png)

![Home page, phone 390px](../screenshots/msa-veloce-aict/homepage-390.png)

![Fleet grid, desktop 1280px](../screenshots/msa-veloce-aict/fleet-1280.png)

The fleet photos themselves are real files in this repo, under
`public/assets/` - for example `public/assets/koenigsegg.jpg`,
`public/assets/rolls_ghost.jpg` and `public/assets/mclaren.jpg`. They are
the photos the fleet cards show.

## What is real, and what is not

Real: the 14-car fleet, with the exact names, prices, top speeds and power
figures listed in `src/constants/cars.js` (see the table below). The photos
for all 14 cars are local files in `public/assets/`. The hero background is
a real video file, `public/assets/hero.mp4`, with a remote copy as the first
choice (see "How it works"). The WhatsApp reserve link is real: it opens
`wa.me` with a message already filled in for the car you picked.

Not real: there is no booking, no availability check and no payment anywhere
in this code. The prices, top speeds and power figures are text written in
`cars.js`; nothing checks them against a real rental business, a real car,
or a live price list. The page description names Ferrari and Bugatti, but
there is no Ferrari and no Bugatti in the 14-car fleet. The "Reserve via
WhatsApp" button only appears when you hover over a car card, so on a phone
or any touch screen it is not visible until you tap the card. The two tiny
files `public/assets/brand_mark.jpg` (495 bytes) and
`public/assets/hero-bg.jpg` (607 bytes) are not usable photos, and neither
is used by the components. No performance claim is made here: the site
was run and screenshotted (see Screenshots), but load time was not
measured.

## The fleet

All 14 cars, exactly as listed in `src/constants/cars.js`. Prices are the
daily prices shown on the site.

| Car | Price per day | Top speed | Power |
|---|---|---|---|
| Lexus LX600 | PKR 75,000/day | 210 km/h | 409 hp |
| Mercedes E63 | PKR 150,000/day | 300 km/h | 603 hp |
| Audi R8 | PKR 220,000/day | 330 km/h | 562 hp |
| Porsche 911 | PKR 190,000/day | 308 km/h | 443 hp |
| Huracan STO | PKR 240,000/day | 325 km/h | 640 hp |
| McLaren 720S | PKR 420,000/day | 341 km/h | 710 hp |
| Mercedes G63 | PKR 160,000/day | 220 km/h | 577 hp |
| Bentley Flying Spur | PKR 350,000/day | 333 km/h | 626 hp |
| Rolls Ghost | PKR 450,000/day | 250 km/h | 563 hp |
| Koenigsegg Regera | PKR 2,500,000/day | 402+ km/h | 1500 hp |
| Mercedes C63 | PKR 110,000/day | 250 km/h | 469 hp |
| Aston Martin DB11 | PKR 200,000/day | 300 km/h | 503 hp |
| Nissan GTR | PKR 95,000/day | 315 km/h | 600 hp |
| BMW M5 | PKR 120,000/day | 305 km/h | 600 hp |

## Usage

| Action | What it does |
|---|---|
| Open the site | Hero video plays behind the headline |
| Start Reservation / Book Now | Buttons are shown; neither opens a booking form (see "What is real") |
| Explore Fleet | Scrolls smoothly to the fleet grid (`#fleet`) |
| Hover a car card | Card lifts, photo zooms, "Reserve via WhatsApp" appears |
| Reserve via WhatsApp | Opens WhatsApp with a pre-written message for that car |
| Owners in the nav | Scrolls to the founders section (`#owners`) |
| Home / Contact in the nav | Shown in the nav; neither goes anywhere (no link is set on them) |

## How it works

The app is plain React 18 with Vite 6. `src/main.jsx` renders `App`
(`src/App.jsx`), which stacks four parts on a black page: a fixed video
background, a fixed nav bar, the hero, the fleet grid and the founders
section, then a footer.

- `src/components/PersistentBackground.jsx` - the full-screen video behind
  everything. It first tries a remote CloudFront video URL, then checks
  with a `HEAD` request whether the local `/assets/hero.mp4` exists and
  switches to it if it does. The video is muted, looped and played at
  0.65x speed, with a dark radial overlay, a moving sheen and a film-grain
  layer on top.
- `src/components/FadingVideo.jsx` - plays the video and fades it in over
  500 ms with `requestAnimationFrame` once it has loaded.
- `src/components/Hero.jsx` - the headline "Velocity Luxury Legacy at Your
  Command", shown word by word with a blur-in effect (`BlurText.jsx`,
  driven by `IntersectionObserver` and Framer Motion), plus the two buttons.
- `src/components/Fleet.jsx` - reads the 14 cars from `cars.js`, renders
  one glass card per car in a grid (1 column on mobile, up to 4 on wide
  screens), and builds the WhatsApp link for each car. If a car photo
  fails to load it falls back to `/assets/placeholder.svg`.
- `src/components/Navbar.jsx` and `LogoWithParticles.jsx` - the fixed top
  bar. The logo is the `logo.mp4` video in a circle, with 18 small white
  particles drawn on a canvas around it. The particles orbit the logo and
  are pushed away from the mouse pointer.
- `src/components/Owners.jsx` / `OwnerCard.jsx` - three founder cards,
  with a small icon, a title, a role and one line of text each.
- `src/index.css` - Tailwind plus the hand-written "liquid glass" styles:
  near-transparent white backgrounds, `backdrop-filter: blur`, a thin
  gradient border drawn with a masked `::before`, and the slow 24-second
  zoom on the hero video. Fonts are Instrument Serif for headings and
  Barlow for body text, loaded from Google Fonts.

There is no server code, no database and no API. Everything the page shows
comes from the files in this repo plus the Google Fonts and CloudFront links.

## Build and run

Verified on this VM on 11 Dec 2026: `npm install` added 133 packages,
and `npm run build` finished in 8.70 seconds (393 modules transformed)
with `dist/` built. The production build was then served locally and
returned HTTP 200. `npm run dev` and `npm run preview` were not run here;
the commands below are the repo's own instructions.

```bash
npm install
npm run dev      # Vite dev server, port 3000 (see vite.config.js)
npm run build    # production build into dist/
npm run preview  # serve the production build locally, port 4173 by default
```

The deployed site is on Vercel: https://msa-veloce-aict-4pll.vercel.app

## Requirements

- Node.js and npm (the repo lists Vite 6.0.5, React 18.3.1,
  Framer Motion 11.11.17 and Tailwind CSS 3.4.17 in `package.json`)
- A modern browser with JavaScript on. Without JavaScript the page shows
  only the "This application requires JavaScript" message.
- Internet access for Google Fonts and for the remote hero video on first
  load; the local `hero.mp4` is used when it is present on the server.
