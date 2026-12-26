---
name: mythology-storybook-style
description: "Directs and builds warm, hand-painted-looking 2D animated retellings of myths, legends and fables: golden-hour painted backgrounds generated procedurally (gradients plus seeded brush strokes), temple and landscape silhouettes in parallax layers, an expressive original 2D cast with outlines and cel shading, and a six-beat story structure, all rendered in code with a single world camera. Includes a mythology accuracy method: cite primary texts (Hesiod, Homer, Ovid, Apollodorus in named translations) and reference sites such as Theoi, label retellings and variants, and never invent \"ancient sources\". Use when the user asks for \"Greek mythology video\", \"myth explained animation\", \"storybook myth\", \"legend retold\", \"gods and heroes cartoon\", \"Norse / Egyptian myth short\" or a fable in a warm painted style."
---

# Mythology Storybook 2D

Retell a myth as a small, clear piece of cinema: one world, one camera, a few expressive characters, warm light, and a story the viewer understands without footnotes. The craft has two halves that matter equally: the painting (light, layers, characters, action that reads) and the scholarship (which ancient text says what, and which parts are our retelling).

## When to use

- Greek, Roman, Norse, Egyptian, Mesopotamian or other myths, legends and fables; origin stories; "what the original myth actually says" videos.
- Character-driven moral stories about power, fate, pride, curiosity.
- Shorts (30-60 s, one episode) and long videos (5-15 min, a cycle of episodes).

## When not to use

- Documentary history with maps and dates: `kings-and-generals-war-map-style` or `cinematic-documentary-playbook`.
- Comedic history with cut-out puppets and fast jokes: `oversimplified-style`.
- Paper-cut multiplane collage storybooks: `ted-ed-paper-cutout-style`.
- Photoreal or 3D reconstructions of real sites: `history-3d-reconstruction-style`.
- Model-generated painterly video: `ai-video-model-styles`.

## Inputs

Ask once, together: which myth (and which version if the user knows), audience age, length, ratio(s), narration (own voice or ElevenLabs via `voiceover-direction`), language, and whether a modern moral framing is wanted. Reuse `brief.md`.

## Workflow

1. **Source pass.** Identify the earliest and the best-known ancient versions. Fill `templates/myth-source-ledger.md`: claim, text, book/line, translation used, URL, note on variants. Use `references/myth-sources.md`. Mark every story element as `attested`, `variant` or `retelling` (our invention for clarity). **Gate:** user approves the version and the list of invented connective details.
2. **Six-beat outline.** Write `story/outline.md` using the six beats below, each with the one image that carries it. **Gate:** outline approved.
3. **Script and voice.** Hand to `retention-scriptwriting` and `voiceover-direction` with the ledger. Narration may be dramatic but must not state variants as fact. **Gate:** script, then a 20-30 s voice sample.
4. **Director's board.** For each shot: framing (wide/medium/close), what new information it adds, cast, pose and prop states, contacts (which hand, what grip), camera start/end, caption. Draw a cast board (front/three-quarter, 3 expressions each). **Gate:** board PNGs.
5. **Representative sample (10-20 s).** Copy `templates/scene.html` to `scenes/myth/scene.html`; replace world layers, cast, performance timeline, captions, events and the source tag. Render 16:9 and 9:16. **Gate:** sample clips, one question: "Is this the look, light and pace?"
6. **Full production.** Build episode by episode on the same world/camera system. Mix via `sound-design-mix`, assemble with `video-assembly-render`.
7. **Review.** Quality checklist plus accuracy re-check of every caption and narration line against the ledger; then `video-quality-review`.

## Method: the six-beat myth structure

| Beat | Purpose | Typical share | Picture |
| --- | --- | --- | --- |
| 1. World | Where and under whose rule | 10 percent | Wide golden establishing: temple, landscape, sky |
| 2. Desire or law | What someone wants or what is forbidden | 15 percent | Medium: the character with the object or the god's decree |
| 3. Transgression | The act (theft, opening, boast, disobedience) | 15 percent | Close contact shot: hand, object, first visible change |
| 4. Consequence | The world reacts | 25 percent | Effects travel from the act to the target, same screen direction |
| 5. Turn | Mercy, trick, transformation or loss | 20 percent | Reaction close-ups, a new state of light |
| 6. Echo | What it explains or what remains (a name, a constellation, a custom) | 15 percent | Return to the wide world, changed; source tag on screen |

Open with a question the picture can answer by the end (for example: "Why a jar, not a box?"). Close on the changed world, held 2-3 s.

## Style bible

### Light and palette

- Golden hour by default: sky gradient `#3c3a6b` (top) -> `#8b5a7a` -> `#d9805f` -> `#f2b25c` -> `#fbe3a6` (horizon). Sun disc `#fff1c9` with a 520-unit radial glow.
- Land: ochre `#c99a5a`, sienna `#a8743f`, olive `#8c7a45`, cypress `#3f4a2a`, far ridges violet `#8a6a8c` and rose `#a77a78`.
- Stone: lit `#e8cf9a`, mid `#c9a06a`, shade `#9a6f4a`. Backlit temples show mostly shade with a lit rim on the sun side.
- Cast: outline `#3b2416` (4-5 px at 1080), flat fills plus one shade tone on the side away from the sun; gold accents `#d9a441`.
- Finishing: screen-blended warm glow from the sun position (0.22), overlay grain 0.10, vignette 0.55 to `#1e0e06`.

### Painted backgrounds (procedural)

- Paint each layer once into an offscreen canvas at half resolution: base gradient or silhouette, then 300-1100 seeded brush strokes (quadratic curves, round caps, alpha 0.12-0.35, width 6-26 units, colour picked from 3-4 neighbouring tones). Layers: sky (parallax 0.15), far ridges (0.4), hill and temple (0.75), terrace/ground (1.0), foreground (1.2).
- Keep strokes horizontal in sky and land, vertical in columns and trees. Never use photographs or a single blurred image pushed in and out.

### Cast design (original characters)

- Proportions: head about 1/6 of height for adults; compact rounded hands; simplified tapered limbs; clothing with one border colour.
- Faces carry acting: eyes with highlight, brows (worried/raised), mouth shapes (flat, soft, smile, O). Blink every 3-5 s. Each character has its own skin tone, hair, garments and attribute (a god's attribute must match the sources: thunderbolt, trident, owl, caduceus...).
- Design gods and heroes as original characters. Do not imitate a film studio's or game's version.
- One figure rig, many characters: recolour the template `heroine()` per character by swapping palette entries for one draw call (`withPal({border, skin, ...}, fn)`), mirror it with `ctx.scale(-1, 1)` around the character's x for a left-facing figure (mirror hand targets too: `2x - tx`), then add the attribute on top (helmet and crest, spear, aegis). A disguise is a separate silhouette (cloak, staff) that cross-fades under a gold flash.

### Camera

- One world, one camera with centre and visible width. Shot sizes: wide (1800-1950 world units visible), medium (800-860), close (480-560); portrait about 60-70 percent of those widths.
- Moves: slow push of 6-10 percent per shot, motivated by the action; cuts on action between sizes. No orbit around flat characters, no endless drift after the line ends.
- Cut accent: 2-frame warm dip (`rgba(40,20,10,0.5)`), never a whip pan.

### Performance and contact

- Hands reach world-space targets with two-bone IK; props attach to the hand that holds them from contact to release (lid, cup, spindle). Contact frame, first visible change and reaction appear in the same shot.
- Expressions change at story beats: curiosity -> resolve -> shock -> regret/relief. Reactions follow the cause by 0.2-0.4 s.
- Transformations: scale the figure toward one point over about 1.2 s while a soft glow peaks, and let the new form appear at that exact point (Arachne shrinks; the spider hangs on its thread where her chest was). Show what the text says happened, not gore; violence and self-harm in a source are narrated, not staged.
- Wind and cloth sway are secondary motion; principal motion never stops longer than 2.5 s.

### Captions and source tag

- Serif bold (e.g. DejaVu Serif / Georgia) 50 px (16:9) / 58 px (9:16), cream `#fff4dc` with a 9 px dark-brown stroke, one keyword in gold `#f2c063`, max two lines, rise 16 px over 0.35 s.
- Source tag on screen in small italic: "Retelling after Hesiod, Works and Days". Put it top-right (16:9) or top-left (9:16), away from faces.

### Sound

Warm wind and cicadas (-26 dB), a lyre/harp or string motif (-20 dB, ducked 9 dB under voice), Foley for clay, stone, cloth, metal on contact frames, low swells for divine events. No anachronistic choirs singing words; no epic trailer hits on every cut. Scene `events` use library names (`swell`, `chime`, `paper`, `thud`, `whoosh`, `click`, `tick`, `riser`, `sub-drop`, `pop`) with `gain_db`; ambience and music belong to the bed.

## Variations

1. **Golden Hour Hellas (default):** palette above.
2. **Moonlit Underworld:** sky `#0d1024` -> `#2a2350`, asphodel greys, cold rim light `#9fb4ff`, ember accents; for Hades, Orpheus, Persephone.
3. **Northern Saga:** slate seas `#2c3e50`, birch whites, aurora greens `#6fdc9a`, wood and iron; for Norse myths. Use the Poetic and Prose Edda.
4. **Nile Dawn:** turquoise `#3aa6a0`, lapis `#2b4c9b`, sand `#e3c58f`, gold; flat profile-friendly staging; Egyptian myths (cite translated sources, not modern films).
5. **Red-Figure Vase:** terracotta field `#c8643a`, black figures, cream details, no gradients; a stylised "painted pottery" frame for short fables.

## Quality checklist

- [ ] Every narrated claim and caption traces to a ledger row; variants named; retelling details labelled.
- [ ] Source tag visible at least in the opening and ending; credits list texts and translations.
- [ ] Six beats present; the opening question is answered on screen.
- [ ] Each shot adds new information; contacts visible; props stay attached until release.
- [ ] Light direction consistent with the sun across shots; shade side consistent on characters.
- [ ] Captions max two lines, inside safe areas, not over faces or contact points.
- [ ] 16:9 and 9:16 composed natively; full-body shots keep head and feet in frame.
- [ ] Deterministic render; same frame at the same t.

## Common mistakes

- Stating one late variant as "the" myth (for example a box instead of a jar, or a romance invented by a modern adaptation).
- Quoting a modern translation verbatim at length (copyright): paraphrase, cite.
- Gods drawn as copies of a famous film's designs.
- Pushing and pulling one flat painting instead of layered parallax and new framing.
- Changing a character's colours or hand size between shots.

## Troubleshooting

- **Wisps or smoke look beaded:** draw the effect opaque into its own layer and composite once with alpha (template `troubles()`).
- **Painted layers blurry in close-ups:** raise layer resolution (`LR`) to 0.75 for close shots or add foreground detail drawn as vectors.
- **Portrait caption wraps to three lines:** shorten the sentence; never shrink below 58 px.
- **Character looks pasted on:** add a contact shadow ellipse and apply the shade side away from the sun.
- **SFX silent in the mix:** `gain: -14` is read as a linear gain; use `gain_db` and a library name.
- **Captions twice or under the burned-in band:** load with `?captions=0` when captions come from `cc.srt`; keep the source tag and any label above y 900 (16:9) / 1480 (9:16) and return it from `texts()`.
- **Two characters overlap in a medium shot:** stage the second character beside the prop, not in front of it, and let a goddess glide (dress hides the feet) between beats rather than cut.

## Works with

- Research and accuracy: `deep-topic-research`, `source-verification`, `story-architecture`.
- Words and voice: `retention-scriptwriting`, `voiceover-direction`.
- Picture: `deterministic-canvas-engine`, `character-design-consistency`, `camera-direction-cinematics`, `storyboard-shot-planning`.
- Finish: `sound-design-mix`, `video-assembly-render`, `video-quality-review`, `youtube-publishing-kit`.
- Related looks: `ted-ed-paper-cutout-style`, `oversimplified-style`, `ai-video-model-styles`.

### Demo

`examples/demo/` holds a 43 s, 16:9 film, *Arachne: the weaver who challenged a goddess*, retold after Ovid, *Metamorphoses* 6.1-145. It opens on the ending (a spider's web in the corner of a loom), then plays the six beats: Arachne's boast at a warp-weighted loom, the old woman with a staff, the reveal of Minerva with a gold flash and Arachne's blush, the contest (Minerva's olive and trident cloth against Arachne's Europa and the bull, each with Ovid's border), the torn cloth and raised boxwood shuttle, "live, but hang" and Hecate's herb, and the spider weaving as the world opens up. The source tag sits top-right at the opening and the ending; the noose in Ovid is narrated, not shown. Files: `demo.html`, `cc.srt`, `demo.json`, `demo-16x9.mp4`, `preview.gif`, `poster.jpg`. Rebuild from the library root:

```bash
python3 tools/make_demo.py mythology-storybook-style --workers 2
```

The default encode (CRF 23) leaves this demo over the 12 MB budget, so the shipped mp4 was re-encoded at CRF 27 after `make_demo`:

```bash
ffmpeg -i examples/demo/demo-16x9.mp4 -c:v libx264 -preset slow -crf 27 -pix_fmt yuv420p -c:a copy -movflags +faststart /tmp/o.mp4 && mv /tmp/o.mp4 examples/demo/demo-16x9.mp4
```

References: `references/myth-sources.md`, `references/painting-and-cast.md`. Templates: `templates/scene.html`, `templates/myth-source-ledger.md`. Example: `examples/persephone-seasons.md`.
