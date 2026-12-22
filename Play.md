# Play

Play the current build in your browser:
**https://nordicnode.github.io/OSDF/play.html**

The web build is rebuilt automatically whenever the source repo changes. It
is single-threaded (GitHub Pages cannot serve the headers a threaded build
needs) and silent: the original game's audio is not ours and never ships.

## Run it locally

You need [Godot 4.5+](https://godotengine.org/download).

```sh
git clone https://github.com/nordicnode/OSDF.git
cd OSDF
godot --path .
```

## Controls

Classic keys, as in genuine 0.47.05:

| Key | Action |
| --- | --- |
| `b` | Building menu |
| `d` | Designations |
| `k` | Look |
| `u` | Unit list |
| `j` | Jobs list |
| `a` | Announcements |
| `r` | Reports |
| `Tab` | Cycle screen arrangement |
| `Space` | Pause / resume |
| `.` | One-step while paused |
| `<` / `>` | Change z-level |
| Mouse wheel | Zoom |
| `Esc` | Options menu |

## What to expect

This is an early, unfinished recreation. The interface, rendering and
simulation foundations are in and growing daily, but many systems are Partial
or not wired in yet (see [[Status]]). Saves are OSDF's own format; OSDF cannot
yet import a genuine 0.47.05 save, so do not expect to load an original-game
fortress.

Found something that differs from genuine 0.47.05? That is a defect, not a
feature. See [[Contributing]] for how to report it so it can be proven and
fixed.
