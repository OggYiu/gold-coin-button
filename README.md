# The gold coin button

Press the button, get a gold coin. Hold it down and bury the desk.

**[▶ Play it in your browser](https://oggyiu.github.io/gold-coin-button/)**

[![A coin machine with a red dome button next to a heap of gold coins](preview.jpg)](https://oggyiu.github.io/gold-coin-button/)

## Controls

| To | Do this |
|---|---|
| Press | click, tap, Space or Enter |
| Hammer out coins | hold it down |
| Look around | drag, or use the arrow keys |
| Zoom | scroll or pinch |
| Jump to a view | Close-up, Machine, Side, Room |
| Mute, or clear the coins | Sound, Sweep the desk |

## Credit

An unofficial fan recreation of the machine in a short animated film. I haven't been able to trace who made it; I saw it in [this post](https://x.com/m10_sh10/status/2134194837683359775), which shares the film. The idea and the look of the machine are the film maker's. The code, drawing and sound here were made from scratch for this page, with no footage or audio from the film.

If you made the film, or know who did, please [open an issue](https://github.com/OggYiu/gold-coin-button/issues) so it can be credited, or taken down if you prefer.

## Run it yourself

The whole game is `index.html`. Serve the folder and open http://localhost:8000:

```sh
python3 -m http.server 8000
```

It uses [three.js](https://threejs.org) and [Rapier](https://rapier.rs), loaded from jsDelivr, and a Google font, so it needs an internet connection.
