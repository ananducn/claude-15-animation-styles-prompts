# 15 animation styles, one walk

The prompts from my reel "Claude animated me in 15 styles". You give Claude (or ChatGPT) one base prompt and one style line. It writes the animation as code, so there are no images, no video AI and no editing app.

This is a cleaned-up version of how I made mine. The reel itself took many rounds, so expect a simpler first result and improve it step by step.

## 1. Paste the base prompt

Change the parts in [brackets].

```text
Make a looping walk animation as one HTML file that fills a phone screen (9:16).

Character: [a man with curly black hair, dark sunglasses and a thick moustache, in an orange hoodie and a white mundu with a gold border, carrying a glass of chaya].
He stays in the middle of the screen and walks to the right while the world scrolls past him: [a quiet Kerala lane with coconut palms and a tiled house].

The walk:
- Build it from a skeleton: hips, knees, ankles, shoulders, elbows, head.
- One step every 0.6 seconds. Heel first, then flat, then push off from the toes.
- A foot on the ground must not slide. The world moves exactly as fast as that foot.
- Hips bob up and down, the free arm swings, and the glass stays almost level.

Draw everything with code (canvas or WebGL). No images and no libraries. It must loop without a jump after two steps.

Style: [PASTE ONE STYLE LINE HERE]

Before you finish, look at still frames and fix sliding feet, parts that come apart, and anything that covers his face.
```

## 2. Pick a style line

**1. Claymation**
```text
Claymation: real 3D shapes in soft plasticine, ray marched, with small dents and fingerprints that change slightly every frame. Soft studio light, soft shadows, a blurred background like a miniature set, 15 new poses a second.
```

**2. Pixel art**
```text
Pixel art: draw on a tiny 135x240 canvas and enlarge it without smoothing. A small fixed palette, three tones per material, a dark one-pixel outline, a dithered sunset sky, brick ground, hearts and a score at the top. 10 poses a second.
```

**3. Comic book**
```text
Printed comic book: thick black ink outlines that get heavier on the shadow side, halftone dots for shading, solid black shadows, a sunburst sky, a yellow caption box, and a "TAK!" burst on every footstep. 10 poses a second.
```

**4. Toy bricks**
```text
Toy bricks: everything is built from glossy plastic bricks with round studs and visible seams, even the hair, the palms and the sky. Hinged arms and legs, bright studio light, soft shadows, 15 poses a second like a home stop-motion film. No brand names or logos.
```

**5. Storybook**
```text
Children's storybook in watercolour: soft washes that get darker at the edges, loose pencil lines that do not match the paint exactly, rough paper, pale colours, three ducklings following him, and one line of story text under the picture. 10 poses a second.
```

**6. Anime**
```text
Anime: flat colours with one hard-edged shadow tone, thin dark outlines, towering white summer clouds, a deep blue sky, power lines, petals in the wind, lens flare, and a rim of light on his back. Add a very serious subtitle. 15 poses a second.
```

**7. 3D movie**
```text
Big-screen 3D animation: a warm key light, cool moonlight on his edges, paper lanterns, fireflies, wet stone, a blurred background and real motion blur. Smooth 30 frames a second.
```

**8. Paper cut-out**
```text
Paper cut-out: layered sheets of coloured card with real drop shadows, slightly uneven scissor edges and paper fibre. His arms and legs are separate pieces joined with brass pins. The clouds hang from threads. 15 poses a second.
```

**9. 1930s cartoon**
```text
1930s black-and-white cartoon: bendy rubber-hose arms and legs, white gloves, big round shoes, and trees, flowers and a sun with faces that all bounce to the beat. Film grain, dust, scratches and a dark vignette. 15 poses a second.
```

**10. 90s video game**
```text
90s console game: a few hundred flat triangles, a 270x480 picture enlarged without smoothing, corners that snap to the pixel grid, textures that wobble, 15-bit colour with dithering, fog, a round mini-map and a mission text. 15 frames a second.
```

**11. Notebook doodle**
```text
School notebook doodle: blue ballpoint on ruled paper with a red margin. Wobbly double lines, scribbled shading, everything redrawn slightly differently 8 times a second, unfinished sums around him, and a red note from the teacher.
```

**12. Neon sign**
```text
Neon sign: he is made of bent glowing glass tubes on a dark brick wall. Bright white cores, coloured glow that lights the bricks, and a rippling reflection on the wet street. Tubes behind him are hidden, not see-through.
```

**13. Kerala mural**
```text
Kerala temple-mural style: only ochre red, ochre yellow, green, black and white. Every shape is darker at its rim, with flowing dark outlines, rows of beads, lotus borders, creepers, a parrot and gold jewellery. Keep him an ordinary man, not a god. 10 poses a second.
```

**14. Shadow puppet**
```text
Kerala shadow puppet (Tholpavakoothu): flat dark leather figures with moving joints and rows of small punched holes, on warm cloth lit from behind by a row of flickering oil lamps. Show the puppeteer's rods and a soft, fainter layer of scenery behind.
```

**15. Code**
```text
Living code: a dark code editor showing this animation's own source, scrolling slowly. Wherever he is, the characters light up in his colours, so he is made completely of code.
```

## 3. Make it better, one thing at a time

- "Show me 6 still frames of the walk side by side."
- "The left foot slides. Fix only that."
- "Make the shadows softer. Change nothing else."
- "Now keep the same walk and change only the style to: [another style line]."

## 4. Save it as a video

Open the HTML file full screen and record your screen, or ask: "Export this as 30 frames a second, 1080x1920, one PNG per frame."

---

Made something with this? Tag [@codewithanandu](https://www.instagram.com/codewithanandu/) so I can see it.
