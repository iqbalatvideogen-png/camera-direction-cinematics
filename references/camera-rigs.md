# Camera rigs (deterministic code)

All rigs are pure functions of time `t`. Use them inside `renderAt(t)`.

## Shared helpers

```js
const clamp = (v, a, b) => Math.max(a, Math.min(b, v));
const lerp = (a, b, k) => a + (b - a) * k;
const inOutCubic = k => k < 0.5 ? 4*k*k*k : 1 - Math.pow(-2*k + 2, 3) / 2;
const outQuart = k => 1 - Math.pow(1 - k, 4);
const local = (t, t0, t1) => clamp((t - t0) / (t1 - t0), 0, 1);
// equal ratios per unit time: correct for zooms and long dollies
const logLerp = (d0, d1, e) => d0 * Math.pow(d1 / d0, e);
const fovFromMM = mm => 2 * Math.atan(12 / mm) * 180 / Math.PI;   // vertical, full-frame
```

## 1. Dolly with look-at target (Three.js)

```js
function dollyRig(t, { t0, t1, from, to, targetFrom, targetTo, lead = 0.12 }) {
  const k = local(t, t0, t1);
  const e = inOutCubic(k);
  const eT = inOutCubic(clamp(k + lead, 0, 1));          // target leads: the eye moves first
  const dir = from.clone().sub(targetTo).normalize();
  const d = logLerp(from.distanceTo(targetTo), to.distanceTo(targetTo), e);
  const pos = targetTo.clone().add(dir.lerp(to.clone().sub(targetTo).normalize(), e).normalize().multiplyScalar(d));
  return { pos, target: targetFrom.clone().lerp(targetTo, eT) };
}
// camera.position.copy(r.pos); camera.lookAt(r.target);
```

## 2. Orbit

```js
function orbit(t, { t0, t1, center, radius, height, a0, a1 }) {
  const e = -(Math.cos(Math.PI * local(t, t0, t1)) - 1) / 2;   // inOutSine
  const a = lerp(a0, a1, e);
  return { pos: new THREE.Vector3(center.x + Math.cos(a) * radius, height, center.z + Math.sin(a) * radius), target: center };
}
```

## 3. Crane (pedestal + tilt)

Raise position height and target height together, target slower (about 60 % of the rise) so the frame tilts down onto the revealed subject at the end.

## 4. Dolly zoom

```js
const base = d0 * Math.tan(fovFromMM(mm0) * Math.PI / 360);   // keep constant
const d = lerp(d0, d1, inOutCubic(k));
camera.fov = 2 * Math.atan(base / d) * 180 / Math.PI;
```

## 5. Track (subject-locked)

Position = subject position + fixed offset; target = subject + lead offset in the direction of travel (one third of frame width ahead). Linear in time because the subject's speed is already the motion.

## 6. Follow-cam with lag (closed-form, deterministic)

A critically damped follow of a moving target can be precomputed: integrate once at setup with a fixed step (1/240 s) into a table, then sample by t. Never integrate frame-to-frame at render time (renders must allow random access to t).

## 7. 2D multiplane camera (Canvas2D)

```js
// layers: [{z, draw(ctx)}], camera: {x, y, zoom}
function drawMultiplane(ctx, layers, cam, W, H) {
  for (const L of layers.sort((a, b) => b.z - a.z)) {        // far to near
    const s = cam.zoom / L.z;
    ctx.save();
    ctx.translate(W / 2, H / 2);
    ctx.scale(s, s);
    ctx.translate(-cam.x, -cam.y);
    L.draw(ctx);
    ctx.restore();
  }
}
```

Depths: foreground 0.6, subject 1.0, mid 2.0, background 6.0; sky drawn without the camera transform.

## 8. Seeded handheld shake

```js
function shake(t, amp, seed = 1) {
  // sum of sines with seeded phases: smooth, deterministic
  const r = mulberry32(seed), p = [r(), r(), r(), r()].map(v => v * 6.283);
  return {
    x: amp * (Math.sin(t * 7.1 + p[0]) * 0.6 + Math.sin(t * 13.3 + p[1]) * 0.4),
    y: amp * (Math.sin(t * 6.3 + p[2]) * 0.6 + Math.sin(t * 11.7 + p[3]) * 0.4)
  };
}
```

## 9. Aspect adaptation

- Keep the same move; adapt framing. In 9:16, widen vertical FOV by about 2.2x on `tan(fov/2)` or move the camera back 30-40 %.
- Re-aim the target so the subject sits at 40-45 % of frame height in 9:16 (titles take the top band, captions the bottom).
- Check both aspects at start, middle and end of each move.

## 10. Manim equivalents

`self.camera.frame.animate.scale(0.5).move_to(obj)` for push-in (use `rate_func=smooth`); for log-distance feel, chain two half-scale steps rather than one large scale. `ThreeDScene.move_camera(phi=..., theta=...)` for orbits; `begin_ambient_camera_rotation(rate=0.05)` only for short holds.
