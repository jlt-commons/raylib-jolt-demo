# doom

a textured raycaster: one ray per screen column

Category: 3d

Ported from [babashka/ffi](https://github.com/babashka/ffi/blob/main/examples/doom.clj), MIT licensed. See NOTICE.

![doom](../demos/doom.gif)

## Run it

```sh
cd doom && bb run   # from this demo (or jolt run, jolt -M:run)
bb doom             # from the repo root (or jolt -M:doom)
```

## Change it while it runs

The game can be edited from a REPL with its window open. Start a server in
this directory, connect your editor or agent to the port in `.nrepl-port`,
and evaluate the forms in the `(comment ...)` block at the end of the source
one at a time.

```sh
cd doom && bb nrepl   # or jolt nrepl-server 0
```

```clojure
;; open the window, with mouse look off so the pointer stays yours
(rl/run! (fn [] (-main "--no-mouse")))

;; read the running game
(select-keys @live [:health :kills :fps])
;; => {:health 100, :kills 0, :fps 59.2}

;; change what it draws: re-evaluate anything the frame loop calls
(def CEILING (rl/rgba 60 110 190 255))
(defn shade [_dist _side] 255)

;; change its state, applied by the loop between frames
(poke! #(assoc % :health 100))
(poke! #(rotate % 0.5))

;; close the window
(poke! #(assoc % :quit? true))
```

Three things make this work, and they carry to any example here.

- **The window opens on the main thread.** `rl/run!` moves `-main` there. A
  bare `(-main)` from a REPL kills the process on macOS, because the eval
  runs on a worker thread and AppKit refuses it.
- **The loop calls its functions by name, every frame.** So when you
  re-evaluate `shade`, the next frame uses the new one.
- **The loop owns the state and the window.** The REPL reads the last
  frame's state from the `live` atom, and `poke!` queues a function for the
  loop to apply between frames. Don't call raylib's drawing or window
  functions from the REPL yourself.

`--no-mouse` matters here. Without it the game hides the pointer and pulls it
back to the window's centre every frame, which is right for playing and
wrong when you're typing in another window.

## About

A textured raycaster (`jolt -M:doom`).

WASD or the arrow keys move, the mouse or LEFT/RIGHT turn, left click or SPACE
shoots, ESC quits.

The 2.5D rendering technique Wolfenstein and Doom made famous, and the reason
it is worth having next to `first-person-maze`: that example walks a grid of
real 3D cubes under a Camera3D, while this one casts ONE RAY PER SCREEN COLUMN
and draws each hit as a single textured vertical strip. No 3D geometry, no
camera matrix, no depth buffer — just a DDA walk over a grid of characters.

`cast-column` is the whole renderer: step cell by cell along the ray until a
solid one, and the distance you stepped decides the strip's height (closer
means taller) while the fraction of the wall you hit decides its texture u
coordinate. That distance is also kept per column in `zbuf`, which is what the
sprite pass depth-tests against: each imp is cut into vertical strips, and a
strip is drawn only where it is nearer than the wall column behind it. That is
how a sprite gets occluded by geometry without a per-pixel depth buffer.

Everything visible goes through the shared layer. The texture atlas — four
wall styles and one sprite, 64x64 each, stacked vertically — is
`rl/texture-from-fn`, generated procedurally so the example ships no assets,
and the strips are rlgl quads wound the way `rl/texture!` winds its own.
