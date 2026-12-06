# effects-immersive — Unicorn Viz effect pack

**Version 0.10.3**


Enveloping, hypnotic depth visuals for
[unicorn-viz](https://github.com/iDoMeteor/unicorn-viz).

## Effects
- **Tunnel** — classic infinite tunnel
- **Wormhole** — an audio-reactive crystal lattice spinning a refractive core,
  painted with prism facets, laser arcs and electric haze
- **Cathedral of Bass** — layered, room-shaking flight down an infinite nave:
  a fly-through corridor with bass-flexing arch pillars, a pulsing core light,
  treble godrays, and beat-fired shockwave rings — the whole frame recoils on the
  low end (beat/bass camera shake + zoom punch + chromatic aberration). Tweakable:
  `speed`, `intensity`, `shake_gain`, `fog`, `shockwave`, `bloom`.

Each effect subclasses `unicornviz.effects.base.BaseEffect` and is auto-discovered.

## Changelog

- **0.10.3** — Cathedral of Bass: the god rays, twist and shake no longer
  step when the speed changes.  They run on a clock integrated in `update()`
  that core's speed rescale leaves alone; at a constant speed the picture is
  byte-identical (audit 2026-11-26 P2-1).
- **0.10.2** — Cathedral of Bass: the flight down the nave stays continuous
  when the speed changes (it declares its `iTime * (1.2 + iSpeed)` phase for
  core's `apply_speed`).  The god rays, twist and shake run on plain `iTime`
  and still step (audit 2026-11-26 P2-1).
- **0.10.1** — Tunnel no longer crashes every frame it is on screen. It wrote
  a `iMid` uniform that the shader stopped using when the hue phase moved to
  CPU integration, so GLSL optimised the declaration away and moderngl never
  exposed it — `KeyError: 'iMid'` on the first frame, caught by the core's
  crash containment, which quarantined the effect for the session after the
  second occurrence. The dead uniform and its write are removed; `self._mid`
  still drives the hue on the CPU, so the look is unchanged.

- **0.10.0** — Tunnel: the mid-band hue rotation is now a CPU-integrated phase (audit 2026-08-03 §8 Class A) — the palette rotates faster with the music instead of strobing to a random color every frame at large time phases.
- **0.9.0** — initial versioned release.
