# Polishot

take a screenshot from polishot snipping tool , it will automatically take you to the editer and you can add frames , hide sensitive data and more!! no signup required , stays totally local

Windows and Android. Try it - **[polishot.cam](https://polishot.cam)**.

<img width="2084" height="1094" alt="image" src="https://github.com/user-attachments/assets/03a2a6de-59be-473d-961a-240875438f63" />


## Why I made it

just wanted a cool way to post on LinkedIn and X

## What it does
you have to click ctrl+shift+2 and it's shows a snapping tool , when you select the required part , it opens the image automatically in the polishot editer and from there you can add a baground from the templates or your own image as baground, control the shadow,padding . layouts etc

## editer preview 
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/dbf23db4-a24e-43ed-a514-19174961a324" />


**The Windows installer isn't code-signed yet, so SmartScreen will warn you. Click **More info**, then **Run anyway**.**

## AI USAGE 
it's made with claude code fully, the code is not read completely by a human so use on your own risk, tho i use it daily and it works well.

## Run it yourself

You need Node 24, pnpm 12 and Rust (stable).

```bash
pnpm install
pnpm dev:web        # http://localhost:3000
pnpm dev:desktop    # the Windows app (needs the MSVC build tools)
pnpm test           # unit tests
```

For Android, open `apps/android` in Android Studio. More detail on the layout, the tests and how releases work is in [docs/DEVELOPING.md](docs/DEVELOPING.md).


[docs/UNVERIFIED.md](docs/UNVERIFIED.md) lists what hasn't been tested on real hardware yet.

A paid Pro version is planned but on hold for now, so everything is free.

