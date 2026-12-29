# Atlantis

A submarine graphic adventure in Rust and [WebAssembly](https://webassembly.org/).
You have the *Nautilus*: positioning jets, ballast, two articulated arms with a
claw on each, four cargo bays, a searchlight and a sonar. Out east are nine
oceans, and most of them want something from you before they'll let you
through to the next — all the way to a lost city on the sea floor.

**Play it:** <https://jecooke.github.io/atlantis-demo/>

This repository holds **only the compiled web build** — no source code.
Click the page once so the canvas takes keyboard focus, then:

| Action | Keys |
| --- | --- |
| Jets | Arrow keys, or `W` `A` `S` `D` |
| Full ahead | `Shift` |
| Sonar ping | `Space` |
| Searchlight | `L` |
| Grab | `E` |
| Release | `Q` |
| Eject | `F` |
| Stow | `R` |
| Switch cargo bay | `1`-`4`, or `Tab` |
| Confirm a menu | `Enter` |

On a touchscreen, a jet joystick and five buttons (grab, release, cycle
bays, lamp, ping) appear on screen automatically — no keyboard or mouse
needed, and the keyboard legend above disappears. How far the stick is
pushed sets both direction and speed, and pushing it to the ring's own
edge also engages full ahead. Atlantis plays in landscape only: a phone
or tablet held in portrait gets a prompt to turn it sideways.

A ⛶ button in the top-right corner (touchscreens only) toggles
fullscreen, so the browser's own address and tab bar get out of the way.
iPhone Safari has no Fullscreen API for an ordinary page at all (only
iPad and desktop Safari do), so there the same button instead explains
the one way around it: add the page to your Home Screen and open it
from that icon, which runs with no browser chrome at all.

The game runs entirely in your browser. There is no backend, no account, and
nothing you do is sent anywhere.

## Files

- `index.html` — page shell, canvas scaling, and the miniquad loader call
- `leagues.wasm` — the compiled game
- `js/gl.js` — miniquad's WebGL and audio loader, vendored from the miniquad
  0.3.16 crate source
- `js/audio.js` — the quad-snd audio plugin, vendored from quad-snd 0.2.8

Both JS files are vendored rather than pulled from a CDN: the CDN copies are
unpinned and have drifted ahead of the versions this build was compiled
against, which fails at startup with a version-mismatch error.

## Running it locally

Fetching a `.wasm` needs a real origin, so opening `index.html` from the
filesystem (`file://`) will not work. Serve the folder over HTTP instead:

```
python -m http.server 8000
```

then open <http://localhost:8000/>.
