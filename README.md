<div align="center">

# Pet Your Animal

### A small place to slow down.

Pet a cat. Befriend a horse. Stay a little longer.

![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=222222)
![No build step](https://img.shields.io/badge/build-none-52765B?style=flat-square)

**[Pet the Horse](https://pet-your-animal.vercel.app/) · [Pet the Cat](https://pet-your-animal.vercel.app/cat.html) · [Run locally](#make-yourself-at-home)**

</div>

---

## Meet your company

**Pet Your Animal** is a quiet, interactive corner of the web. Stroke a cat's back, follow the curve of its tail, or reach out to a horse's nose and watch it respond to your touch.

Choose your favorite coat, switch from daylight to moonlight, turn on the sound, and settle into the scene. There are no scores, deadlines, or accounts to create.

<table>
<tr><th>For the cat people</th><th>For the horse people</th></tr>
<tr><td>

- 14 cats to choose from
- Head, back, and tail interactions
- Adjustable size and body width
- Soft purring and a moonlit room

</td><td>

- Six horse coat colors
- Nose, face, mane, ear, and chin interactions
- Responsive touch and movement
- A sunny pasture or a night stable

</td></tr>
</table>

Both scenes work with a mouse, touch, or keyboard. Full screen lets the scene fill your display, and the links beneath it let you switch animals.

## A gentle touch

| | Mouse or touch | Keyboard |
| --- | --- | --- |
| **Cat** | Stroke the head or back. Trace outward along the tail to stretch it. | `Space` pets the back. `T` pets the tail. |
| **Horse** | Click once to begin on desktop, then move your hand over the horse. On touch screens, press and slide. | Arrow keys select petting areas. `Shift` + arrow keys reach additional areas. `Space` or `Enter` pets the nose. |

Use the coat swatches to change animals, the moon button to change the lighting, and the speaker button to toggle sound. The cat's adjustment button opens its proportions controls.

## Make yourself at home

The project uses HTML, CSS, JavaScript, and browser rendering. There is no package installation or build step.

```bash
git clone https://github.com/chittranshsharma/pet-your-animal.git
cd pet-your-animal
python -m http.server 8766 --bind 127.0.0.1
```

Open **[the horse](http://127.0.0.1:8766/)** or **[the cat](http://127.0.0.1:8766/cat.html)** in your browser. Keep the terminal running while you visit.

## Under the hood

```text
pet-your-animal/
├── index.html    Horse scene, styling, and interactions
├── cat.html      Cat scene and styling
├── cat.js        Cat rendering and interactions
└── assets/       Cat and hand artwork
```

The two scenes share the same site and link directly to each other. The horse page includes its artwork and audio inside the HTML; the cat page loads its artwork from `assets/`.

## Hosting

Live on **[pet-your-animal.vercel.app](https://pet-your-animal.vercel.app/)**, hosted on Vercel and connected to this repository. Changes pushed to `main` deploy automatically.

To host your own copy, serve the repository root as a static website. For Vercel, select **Other** as the framework, leave the build command empty, and use the repository root as the output directory.

---

<div align="center">

A project by **[chittranshsharma](https://github.com/chittranshsharma)**.

*Take a breath. Give a pet. Come back whenever you like.*

</div>
