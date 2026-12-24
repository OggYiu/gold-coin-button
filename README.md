# The gold coin button

Hold the big red button, let go, and shoot gold coins into the coin pusher. Push them over the edge to win.

**[▶ Play it in your browser](https://oggyiu.github.io/gold-coin-button/)**

[![A finger winding down a big red button, with a coin pusher full of gold coins beyond it](preview.jpg)](https://oggyiu.github.io/gold-coin-button/)

## How to play

- **Hold** to wind up the spring and **let go** to fire. The longer you hold, the further the coin flies. A tap falls short, and too long sends it over the back.
- **Aim** left or right by pointing.
- Land coins on the sliding shelf. The scraper knocks them off in front of it, and they push the pile.
- Coins that drop off the front edge are yours. **Star coins are worth 10.**

## Controls

| To | Mouse | Touch | Keyboard |
|---|---|---|---|
| Shoot | hold the button, let go | hold, let go | hold Space or Enter, let go |
| Aim | point | slide | ← → or A D |
| Look around | right-drag, or drag the wall | drag the wall | Q E and ↑ ↓ |
| Zoom | scroll | pinch | |

Along the bottom are the camera views (Play, Pusher, Side, Close-up, Room), Sound, and Start over.

## Credit

The button machine is an unofficial fan recreation of the one in a short animated film. I haven't been able to trace who made it; I saw it in [this post](https://x.com/m10_sh10/status/2134194837683359775), which shares the film. The idea and the look of that machine are the film maker's. The coin pusher and the game are new. All the code, drawing and sound here were made from scratch for this page, with no footage or audio from the film.

If you made the film, or know who did, please [open an issue](https://github.com/OggYiu/gold-coin-button/issues) so it can be credited, or taken down if you prefer.

## Run it yourself

The whole game is `index.html`. Serve the folder and open http://localhost:8000:

```sh
python3 -m http.server 8000
```

It uses [three.js](https://threejs.org) and [Rapier](https://rapier.rs), loaded from jsDelivr, and a Google font, so it needs an internet connection.
