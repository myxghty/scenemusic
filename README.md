# Scenicmusic

It's just a website that changes according to the time of the day and plays lofi created on the browser to enjoy the view and enjoy some music on the way, this is created to help people concentrate by also making them see their progress (as the view changes according to time), when I tried it out I really really liked it so I hope you feel the same 


**Live:** <!-- your GitHub Pages / Vercel link -->



## What it does

- The view outside follows your real clock
- The room changes too
- Music for every time of day, made live in the browser (no audio files)
  - Morning: A very joy music almost hip hop to welcome the morning
  - Afternoon: Chilling to concentrate
  - Evening: Calming for those extended views
  - Night: Something dreamy that helps you sleep or focus
- I've also added rain and shooting stars
- A Change time panel to scrub through the day and trigger events

## Why I made it

I wanted something that helped me focus and also helped me visualise the time passing so this website is really good for it as the lofi is less distracting and the minimalistic view is also a a very nice touch so I hope people like it the same way I liked making this

## How it works

## How it works

Everything is drawn with code on a canvas. It checks your clock and uses the time to decide the sky colour, where the sun or moon is, and how dark the room gets. The room is drawn on its own layer, so it can darken at night while the view outside stays bright.

The music isn't audio files either. It's made live in the browser with the Web Audio API (chords, melody, bass and drums) and are all generated from code. Each time of day has its own type of music.

## Controls

| Key / button | What it does |
|---|---|
| Space | Play / pause |
| ← / → | Previous / next song |
| Testing → slider | Jump to any time of day |
| Testing → Live | Back to your real time |
| Testing → Rain / Shooting star | Trigger an event |

## Run it yourself

Just open `index.html` in your browser. That's it.

```bash
git clone https://github.com/myxghty/<!-- repo name -->.git
```

## What's next

I'm planning to add more scenes, maybe more house room decors, and more music but for now this is all

## AI Disclosure

I used AI to help me with graphics, making of songs and animations

---

Made by [Shesanth](https://github.com/myxghty)