# 🦋 Floating flower garden

*"POV: you said you wanted flowers. He turned a whole garden into you."*

A heart-shaped flower garden under a night sky, made in code. The border is white flowers, the inside is every colour, and every flower blinks on and off like a fairy light. Butterflies fly above the flowers, the camera spirals down from the sky with the moon behind it, and when you pick a photo, the flowers lift off the ground and float together into that photo, rippling like a wave.

Made by **[@arpita_techai](https://instagram.com/arpita_techai)**.

## Run it
You need **Node.js** (https://nodejs.org).

```bash
cd heart-shaped-floating-flower-garden-photo-reveal
npm start
```

Open **http://localhost:5173** in Chrome. Press **📷 Your photo** to turn any photo into flowers, **🌸 Play again** to watch it again, drag to look around and scroll to zoom.

No Node.js? In VS Code, install the **Live Server** extension, right-click `index.html` and choose *Open with Live Server*.

## Phone shake

After the photo and bloom message appear, touch-screen phones show a small
**“Shake your phone for a little flower shower”** toast. Shake twice for 42 softly
falling flowers. A cooldown prevents accidental repeats, and shake is ignored while
the letter is open. iPhone asks for motion access after the **Show** tap; motion
sensors need HTTPS on a deployed site (or localhost). Desktop and reduced-motion
users do not get the prompt.

## Make it yours
- Flower colours: edit `FLOWER_COLOURS`; the heart's border colour is `RIM_COLOUR`.
- More flowers: raise `FLOWERS` (inside the heart) or `MEADOW` (around it).
- Faster or slower blinking: change `BLINK_SPEED`.
- More butterflies: raise `BUTTERFLIES`.
- A bigger heart: change `HEART_SIZE`.
- A longer camera spiral: change `SPIRAL_TIME`.
- A sharper photo: raise `PHOTO_PETALS`. Photos with a dark background look best.

Step-by-step guide: [Floating_Flower_Garden_Code.pdf](./Floating_Flower_Garden_Code.pdf)

---

Want this video made with your own photo, or for someone special? Custom reels on request: DM [@arpita_techai](https://instagram.com/arpita_techai) or use the collab email in my bio.
