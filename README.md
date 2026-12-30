# [str]dltn Live[code] template

A music project for [str]dltn Live[code], the VS Code extension that turns the editor into a Strudel IDE
(https://github.com/alienmind/strdltn). The songs are the `.strudel` files; they are standard Strudel and also play on
https://strudel.cc.

## Start

- **In a Codespace:** "Use this template", then "Open in a codespace". The devcontainer installs the extension.
- **On your computer:** "Use this template" (or clone it), open the folder in VS Code, install [str]dltn Live[code]
  (`alienmind.strdltn`) and open `demo-on-my-way-to-hell.strudel`.

## What is in it

| Path | What |
|---|---|
| `demo-on-my-way-to-hell.strudel` | A whole song, every sound moved by code: pitch and filter envelopes, LFOs, a drawn filter curve |
| `demo-on-my-way-to-hell-session.strudel` | The same sounds as a grid of 12 scenes, to launch by hand in the Session or from a pad controller |
| `demo-on-my-way-to-hell-live.strudel` | The same song played live from the code, with eight MIDI knobs |
| `demo-sea-of-souls.strudel` | The older demo, a whole song in parts and clips |
| `demo-sea-of-souls-vanilla.strudel` | The same without the OBERVAVE firmware, for strudel.cc |
| `examples/` | Shorter songs, each showing one feature |
| `lib/` | Snippets known to play: drums, bass, chords, melodies, effects, functions |
| `samples/` | Local samples, played by name with `s()` |
| `reference/` | Every Strudel function and the tutorial, as text, for you and for an AI assistant |
| `AGENTS.md`, `.agents/skills/` | Rules and skills for an AI assistant that writes music here |
| `strdltn.code-profile` | A VS Code profile for music work |
