# Pitha Stall Rush 2 — শীতের পিঠার দোকান

An immersive, bilingual winter street-food stall game, inspired by Bangladeshi roadside pitha shops. This is a separate project from the original Pitha Stall Rush.

## How to play

- Open the stall and select a customer from the three dine-in benches or two parcel counter spots.
- Read their order, including whether they want tea.
- Choose the exact ingredient mixture and the cooking method from the recipe book.
- Cook, then lift the pitha from the stove before it burns.
- Choose a plate for dine-in or wrap it as a parcel; brew tea if requested.
- Serve the right customer, earn taka and tips, and buy upgrades.
- Unlock patishapta at ৳200 lifetime earnings and dudh puli at ৳400.

Ingredient amounts and cooking methods are simplified for game mechanics rather than instructions for real cooking.

## Features

- Four recipes: bhapa, chitai, patishapta and dudh puli.
- Ingredient stock, three simulated cooking surfaces, visible stove timing, burning, tea and service packaging.
- Bangla and English interface; written Bangla dialogue, original fictional shopkeeper/customer recorded cues, original instrumental background music, separate audio toggles.
- Browser-local save for earnings, upgrades, score and language preference.
- Score sharing with WhatsApp, X, Telegram, Facebook, clipboard and supported native share. Facebook shares the link; copy the score to paste it manually.
- Self-contained static files with no API keys or back end. There is no server-verified leaderboard; progression stays in the browser.

## Run locally

Open index.html in a browser. For reliable music, speech, clipboard and social link sharing, use an HTTPS static host. Music begins after opening the stall; toggle music and voice separately with the buttons at the top.

## Publish on GitHub Pages in a new repository

1. Create a new public repository (e.g. pitha-stall-evening).
2. Extract this ZIP, and upload all contents to its root. Keep the MP3 and WebP files next to index.html. The optional .nojekyll file may be hidden in your file manager.
3. Commit to main.
4. In Settings > Pages, choose Deploy from a branch, main and /(root), then Save.
5. After GitHub confirms the site is live, open the URL shown in Pages settings. Share links automatically point to the hosted address.

See https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Files

- index.html: Layout
- style.css: Responsive game styling and animated stove
- game.js: Game logic, localization, recipe and customer system, upgrades and sharing
- audio-config.js: Recorded dialogue asset list
- stall.webp: Original background illustration
- music.mp3: Original acoustic instrumental soundtrack
- vendor-*.mp3 and customer-*.mp3: Original fictional Bangla dialogue clips
- .nojekyll: Static hosting marker

Created as an original project. No existing song or third-party game assets were used.
