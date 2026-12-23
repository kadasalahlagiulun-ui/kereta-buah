# Kereta Buah (Fruit Train)

![Kereta Buah](images/cover.jpg)

**A cheerful 3D arcade game for the browser.** Drive a smiling toy train down three tracks. Switch lanes to collect apples, look out for the rare golden one, and dodge the rocks. The train keeps speeding up, and one crash ends the run.

Made for the **Meshy Z-Axis Awards 2026**, Gaming track.

---

## How to play

| Action | Keyboard | Mouse / Touch |
|---|---|---|
| Switch lane | ← → or A D | Tap the left / right side of the screen, swipe, or use the arrow buttons |
| Pause | P or Esc | Pause button |
| Sound on/off | M | Speaker button |
| Start / play again | Space or Enter | START / PLAY AGAIN button |

- Red apple = **+1 point**.
- Golden apple = **+5 points**. Only about 1 in 10 apple rows hides one.
- Hitting a rock ends the game.
- There is always at least one open lane, so every row of rocks can be dodged.

Runs on desktop, tablet and phone browsers. Available in **Bahasa Indonesia** and **English** (INDO / ENG switch on the dashboard).

## Screenshots

| | | | |
|---|---|---|---|
| ![Dashboard](images/screenshot-1.jpg) | ![Golden apple](images/screenshot-2.jpg) | ![Dodging rocks](images/screenshot-3.jpg) | ![Game over](images/screenshot-4.jpg) |

## How it was made

**3D models: Meshy.** The train and the apple were made from concept images with Meshy AI and exported as GLB.

| Concept: train | Concept: apple |
|---|---|
| ![Train concept](images/kereta-konsep-meshy.png) | ![Apple concept](images/apel-konsep-meshy.png) |

**Code: Three.js.** The game is a single HTML file with both Meshy models embedded inside it. Every sound effect is generated live with the Web Audio API, so there are no audio files.

**Problems solved along the way**

- **White models.** Textures loaded through `blob:` URLs can fail inside a sandboxed iframe, which leaves the models white. The game reads the texture bytes straight from the GLB, decodes them, and puts them back on the material.
- **Heavy models.** The two original GLB files are about 20 MB together. The versions in the game are about 1.8 MB: the train went from 220,294 to 39,652 triangles, and textures from 2048 to 1024 pixels.
- **Sideways train.** The original model faces left. The game measures it on load and turns it 90° when it is much wider than it is long.
- **One model, two apples.** The golden apple is a copy of the red one with a different material, so it adds nothing to the download.

## Files

```
index.html     The whole game, with both Meshy models embedded.
models/        The original Meshy models as GLB files, for reference.
images/        Cover, screenshots and concept images.
```

To run it locally, open `index.html` in a browser. Only the fonts load from the internet.

## Credits

- 3D models: [Meshy](https://www.meshy.ai)
- 3D engine: [Three.js](https://threejs.org)
- Fonts: Baloo 2 and Nunito (Google Fonts)
