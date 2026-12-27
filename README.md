# Neon Bay

An original open-world driving game that runs in the browser, on phones and computers.

**Play it:** https://dammycute.github.io/neon-bay/

You are Remi Vance: one bag, one debt, one driving licence. Take jobs from five contacts, race rivals, sell cars, buy homes and businesses, and hide from the police across two islands, through day, night and rain.

![Neon Bay](preview.jpg)

## Controls

| | Keyboard | Phone |
| --- | --- | --- |
| Move and drive | WASD or arrows | Left stick, Gas, Brake |
| Get in or out | E | Enter / Exit |
| Run, or nitro in a car | Shift | Run / Nitro |
| Shove, or drift in a car | Space | Shove / Drift |
| Map | M | Map |
| Radio | R | Menu |

A gamepad works too. Progress is saved in your browser.

## Run it locally

There is no build step. The game loads files, so it needs a small web server:

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Files

- `index.html`: the whole game
- `people.json`, `people_lo.json`: character meshes, near and far
- `tex/`: road, pavement and wall textures

## Credits

- [three.js](https://threejs.org) 0.170 (MIT), loaded from jsDelivr
- Character meshes adapted from Quaternius (CC0), via [free-low-poly-models](https://github.com/mintdotgg/free-low-poly-models)
- Surface textures from [ambientCG](https://ambientcg.com) (CC0), via [tls-textures](https://github.com/itz019/tls-textures)
- Fonts: Big Shoulders Display and Barlow Condensed (SIL Open Font License)
