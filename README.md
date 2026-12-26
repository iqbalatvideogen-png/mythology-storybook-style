# Mythology Storybook 2D

> Warm hand-painted mythic sets with expressive 2D cast for myths, legends and fables.

Part of the **[AI Video Production Skills](https://github.com/iqbalatvideogen-png/AI-Video-Production-Skills)** library (Stickman and character styles). Version 1.3.1.

Directs and builds warm, hand-painted-looking 2D animated retellings of myths, legends and fables: golden-hour painted backgrounds generated procedurally (gradients plus seeded brush strokes), temple and landscape silhouettes in parallax layers, an expressive original 2D cast with outlines and cel shading, and a six-beat story structure, all rendered in code with a single world camera. Includes a mythology accuracy method: cite primary texts (Hesiod, Homer, Ovid, Apollodorus in named translations) and reference sites such as Theoi, label retellings and variants, and never invent "ancient sources". Use when the user asks for "Greek mythology video", "myth explained animation", "storybook myth", "legend retold", "gods and heroes cartoon", "Norse / Egyptian myth short" or a fable in a warm painted style.

## Demo film

[![Arachne: the weaver who challenged a goddess](examples/demo/preview.gif)](examples/demo/demo-16x9.mp4)

**Arachne: the weaver who challenged a goddess**: A painted golden-hour retelling of Arachne after Ovid's Metamorphoses 6: the boast, the disguised goddess, the weaving contest, the torn cloth and the spider.
43 s · 16:9 · no narration, the script is shown as captions (CC) · [watch the full film](examples/demo/demo-16x9.mp4) · [captions file](examples/demo/cc.srt) · [poster](examples/demo/poster.jpg)

The film is rendered entirely from code by this skill ([`demo.html`](examples/demo/demo.html)). Rebuild it from the
central repository with `python3 tools/make_demo.py mythology-storybook-style`.

## Install

Claude Code (personal skills folder):

```bash
git clone https://github.com/iqbalatvideogen-png/mythology-storybook-style.git ~/.claude/skills/mythology-storybook-style
```

Project-only install: clone into `<your-project>/.claude/skills/mythology-storybook-style` instead.

Claude.ai / Claude Desktop: download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

Check: start Claude Code and ask *"What skills do you have for video?"*. `mythology-storybook-style` should be listed.

## Use

Just describe what you want; Claude loads the skill when the request matches. You can also name it:

```text
Use the mythology-storybook-style skill to ...
```

For the full idea-to-video pipeline, also install `video-explainer`, which routes between all skills in the library.

## What's inside

```text
SKILL.md
VERSION
examples/
  persephone-seasons.md
  demo/
    cc.srt
    demo-16x9.mp4
    demo.html
    demo.json
    poster.jpg
    preview.gif
    readcheck.json
references/
  myth-sources.md
  painting-and-cast.md
templates/
  myth-source-ledger.md
  scene.html
```

## Requirements

See the *Inputs* and *Workflow* sections of [SKILL.md](SKILL.md). Typical tools: Python 3.10+, Node 18+, FFmpeg, Playwright (Chromium) for code-rendered styles. Narration uses your own recorded voice or ElevenLabs (API key in the `ELEVENLABS_API_KEY` environment variable, never in chat).

## Credits

Original skill. Technique research drew on the MIT-licensed [DoorlessAI explainer-video](https://github.com/doorlessai/explainer-video) and [stickman-video-director](https://github.com/doorlessai/stickman-video-director) projects; no code or text was copied from them.

## License

MIT. See [LICENSE](LICENSE).
