# Getting Sushi-Notfall to Sarah 🍣

The whole game is one file: `sushi-notfall/index.html`. No build step, no server stuff. Anything that can host a web page can host it.

Pick whichever option you like. Option 1 is the fastest since this repo is already on GitHub.

---

## Option 1: GitHub Pages (about 2 minutes)

This repo already publishes to GitHub Pages, so you just push:

```powershell
git add sushi-notfall
git commit -m "Add Sushi-Notfall"
git push
```

Give it a minute or two and the game is live here:

**https://savancaleb.github.io/heroes-of-light/sushi-notfall/**

Send Sarah that link and you're done. If you get a 404, wait a couple of minutes and refresh. You can watch it build in the **Actions** tab on GitHub.

## Option 2: Netlify Drop (about 1 minute, no account needed to try)

1. Go to https://app.netlify.com/drop
2. Drag the whole `sushi-notfall` folder onto the page.
3. You get a link like `https://something-cute.netlify.app`. Send it to Sarah.

Heads up: sites made without an account get deleted after about an hour. Sign up (it's free) and "claim" the site to keep it. You can rename it too, like `sushi-fuer-sarah.netlify.app`.

## Option 3: itch.io (if you want a proper game page)

1. Zip up `index.html` (right-click, *Send to*, *Compressed (zipped) folder*).
2. On itch.io click **Upload new project**, set *Kind of project* to **HTML**, upload the zip and tick **This file will be played in the browser**.
3. Set the viewport to **960 × 720** and turn on **Mobile friendly** and **Fullscreen button**.
4. Set visibility to **Restricted** (only people with the link) or **Public**, save, and send Sarah the link.

## Option 4: just send her the file

`index.html` works if you just double-click it, even offline (only the pixel font needs internet, otherwise it uses a backup font). Email it, WhatsApp it, whatever. On a phone, opening a loose HTML file is a pain though, so for phones a link from options 1 to 3 is way better.

---

## Little tips for Sarah

- **Turn the sound on!** There's music, sound effects, and the guests and Maki actually talk (in German). The three buttons in the top right switch voices 💬, music ♪ and sound effects on or off.
- **Playing on the phone:** hold it sideways. If she holds it upright, a little "Dreh dein Handy!" screen pops up and the game pauses until she turns it. Sideways, the restaurant stretches to fill the whole screen, and on Android it also goes full screen.
- **Make it feel like an app:** in Safari tap *Share* then *Add to Home Screen*, or in Chrome tap *⋮* then *Add to Home screen*.
- **Voice sounds English?** The talking uses the device's built-in voices. Chrome, Edge and Safari usually have German ones. If not, add a German voice in the settings (Windows: *Settings, Time & language, Speech*; iPhone: *Settings, Accessibility, Spoken Content, Voices, German*).
- **Keyboard (on a computer):** `1` to `7` grab ingredients, `Q W E R` serve guests 1 to 4, `X` dumps the plate, `P` pauses, `M` toggles music, and `Space` or `Enter` hits the highlighted button.
- **Progress** (unlocked days and best scores) is saved in the browser on that device.

## Want to tweak something?

It's all in `index.html`:

- Level settings (how many guests, patience, speed, which sushi) live in `LEVELS`.
- Recipes are in `DISH`. What the guests say is in `SAY_ORDER`, `SAY_HAPPY`, `SAY_WRONG` and `SAY_ANGRY`.
- The messages for Sarah are in `drawTitle()` and `drawVictory()`.

Save, refresh the page, and you'll see the change. Then just do your deploy step again.
