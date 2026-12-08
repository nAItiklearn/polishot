# Polishot

**Polished screenshots, private by default.** Take a screenshot and Polishot frames it. It also hides anything sensitive, and gets it ready to share in about two seconds.EVERYTHING OFFLINE!! no signup thingy.

Windows and Android. Try it at **[polishot.cam](https://polishot.cam)**.

![A raw screenshot next to the same screenshot after Polishot: framed, padded, with a soft background](apps/web/public/shots/hero-after.webp)

## Why I made it

Every time I shared a screenshot, I did the same things by hand: crop it, add some padding so it doesn't look cramped, and blur my email or an API key before posting. The tools that do this well are Mac-only, or upload your screenshots to a server. I wanted one that's fast, works on Windows and Android, and never sends my screenshots anywhere.

## What it does
you have to click ctrl+shift+2 and it's shows a snapping tool , when you select the required part , it opens the image automatically in the polishot editer and from there you can add a baground from the templates or your own image as baground, control the shadow,padding . layouts etc

## Get it

Download for Windows or Android from **[polishot.cam/download](https://polishot.cam/download)**. It's free with every feature.

The Windows installer isn't code-signed yet, so SmartScreen will warn you. Click **More info**, then **Run anyway**.

## AI USAGE 
it's made with claude code fully, the code is not read completely by a human so use on your own risk, tho i use it daily and it works well.

## Run it yourself

You need Node 24, pnpm 12 and Rust (stable).

```bash
pnpm install
pnpm dev:web         http://localhost:3000
pnpm dev:desktop    # the Windows app (needs the MSVC build tools)
pnpm test           # unit tests
```

For Android, open `apps/android` in Android Studio. More detail on the layout, the tests and how releases work is in [docs/DEVELOPING.md](docs/DEVELOPING.md).


[docs/UNVERIFIED.md](docs/UNVERIFIED.md) lists what hasn't been tested on real hardware yet.

A paid Pro version is planned but on hold for now, so everything is free.

