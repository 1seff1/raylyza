# raylyza

A small raytracer in plain JavaScript that draws to a canvas. No libraries, no build step.

![A matte blue sphere between a fuzzy silver and a copper metal sphere, on olive ground under a pale blue sky](docs/raylyza.webp)

## Why

I wanted a compute-heavy JavaScript workload to try out on embedded NXP i.MX6 hardware. A raytracer fits well: it is little code and a lot of floating-point math.

I built it in December 2024 by following [*Ray Tracing in One Weekend*](https://raytracing.github.io/books/RayTracingInOneWeekend.html) by Peter Shirley, Trevor David Black and Steve Hollasch. The book uses C++. This is my JavaScript version.

## Run it

Clone the repo and open `index.html` in a browser. You don't need a server.

The page stays blank until the image is done, because everything runs in one go on the main thread. With the default settings, expect a few seconds on a PC and longer on slow hardware. For a cleaner image, set `samplesPerPixel` to 100 in `js/camera.js`. That takes about ten times as long.

## What it does

- Spheres, with the closest hit per ray
- Matte (Lambertian) and metal materials, with adjustable fuzziness for metal
- Reflections with a limited number of bounces
- A camera you can place anywhere, with an adjustable field of view
- Anti-aliasing with several random samples per pixel
- Gamma correction

From the book, glass and depth of field are missing.

## Change the scene

The spheres and materials are in `raytracer.js`:

```js
new Sphere(new Vec3(0.0, 0.0, -1.5), 0.5, new Metal(new Color(0.8, 0.8, 0.8), 0.3))
```

The camera is set in the same file. For example, this looks at the scene from the upper left:

```js
camera.lookFrom = new Vec3(-2, 2, 1);
camera.lookAt = new Vec3(0, 0, -1);
camera.fieldOfView = 50.0;
```

`lookFrom` is the position, `lookAt` the point it looks at, and `fieldOfView` the vertical angle in degrees. A smaller angle zooms in.

![The camera rises, moves back and circles the three spheres](docs/camera.gif)

Image quality is set in the constructor in `js/camera.js`: `samplesPerPixel` for noise and `maxDepth` for the number of bounces. Higher values take longer.

## License

[MIT](LICENSE)
