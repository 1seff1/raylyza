# AGENTS.md

Instructions for AI coding agents (Claude Code, Codex, Copilot, Cursor and others) working in this repo. Humans: see `README.md`.

## What this is

A small learning project: a raytracer in plain JavaScript that follows [Ray Tracing in One Weekend](https://raytracing.github.io/books/RayTracingInOneWeekend.html). It covers the book up to fuzzy metal, plus the positionable camera. The repo is public.

```
index.html        canvas and script tags, in load order
raytracer.js      the scene: materials, spheres, camera, render call
js/camera.js      viewport, render loop, ray colour, gamma, pixel output
js/sphere.js      ray-sphere intersection
js/material.js    Lambertian and Metal, each with scatter()
js/hit-record.js  hit point, normal, material
js/ray.js         origin and direction
js/vec3.js        3D vector math
js/vec2.js        2D vector, not used yet
js/color.js       RGB colour math
js/utils.js       random numbers and vectors, degrees to radians
docs/             README image, camera animation and sample comparison
```

## How it works

- Classic scripts that share global scope. There are no modules, so it runs from `file://`. A new file needs a `<script>` tag in `index.html`, before `raytracer.js`.
- `Vec3` and `Color` methods return new objects. The exception is `Color.clamp()`, which changes the object.
- `Camera.render` is synchronous and blocks the page until the image is complete.
- The camera is set through `lookFrom`, `lookAt`, `vUp` and `fieldOfView` before `render`. `lookFrom` and `lookAt` must differ, and `vUp` must not be parallel to the view direction.
- `scatter()` returns `{ scatter, scattered, attenuation }`. The book uses C++ output parameters. The `attenuation` and `scattered` arguments are leftovers and have no effect on the caller.
- `Sphere.hit` fills the `HitRecord` that is passed in.

## Check a change

There are no tests and no build. Check the syntax, then open `index.html` and compare the image with `docs/raylyza.webp`:

```sh
for f in raytracer.js js/*.js; do node --check "$f"; done
```

A change that affects the image needs a new `docs/raylyza.webp`, rendered with the committed scene and settings.

For quick checks, lower `samplesPerPixel` for the moment and set it back afterwards.

## Rules

- No libraries, bundler, npm or CDN links.
- Look at `git status` first. The owner may have uncommitted experiments. Don't overwrite them, and don't commit them with your own changes.
- Keep names close to the book, so the code can be read next to it.
- Update `README.md` when features change.
- Plain English, short sentences, no marketing words.

## Commits

- Imperative subject line, 72 characters or less, no prefix.
- Commit or push only when asked.
