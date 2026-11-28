<div align="center">

# Pet Your Animal

### A little calm, one pet at a time.

**Two animals. Two moods. One quiet corner of the internet.**

[Pet the Horse](index.html) · [Pet the Cat](cat.html) · [GitHub](https://github.com/chittranshsharma)

</div>

---

## Step into the scene

Pet Your Animal is an interactive browser experience for taking a small break. Choose a cat or horse, move your pointer or finger across the scene, and watch the animal respond. There are no scores or timers. Just a moment to slow down.

| | Cat | Horse |
| --- | --- | --- |
| **What you do** | Stroke the head, back, or tail | Pet the nose, face, mane, ears, and chin |
| **Make it yours** | Choose from 14 cats and adjust body proportions | Choose from six coat colors |
| **Set the mood** | Switch to moonlight | Visit the night stable |
| **Sound** | Toggle purring | Toggle breathing, petting, and outdoor ambience |

Both scenes support touch, mouse, and keyboard controls. The navigation at the bottom of each page lets you switch animals instantly.

## Play locally

No build step or dependencies are needed. From the repository folder, run:

```bash
python -m http.server 8765
```

Then open [http://localhost:8765/](http://localhost:8765/) for the horse or [http://localhost:8765/cat.html](http://localhost:8765/cat.html) for the cat.

## Controls

### Cat

- **Mouse or touch:** move across the head or back to pet; stroke outward from the tail to stretch it.
- **Keyboard:** `Space` pets the back; `T` pets the tail.
- Use the coat swatches, proportions control, moon, sound, and full screen buttons to shape your visit.

### Horse

- **Mouse or touch:** move across the nose, face, mane, ears, or chin to pet.
- **Keyboard:** arrow keys move the petting point; `Shift` + arrow keys reach additional areas; `Space` or `Enter` pets the nose.
- Use the coat swatches, moon, sound, and full screen buttons to change the scene.

## Project layout

```text
index.html    Horse experience and homepage
cat.html      Cat experience
cat.js        Cat interaction and rendering
assets/       Cat artwork
```

<div align="center">

Made with care by [chittranshsharma](https://github.com/chittranshsharma).

</div>
