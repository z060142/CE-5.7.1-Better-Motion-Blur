# Better Motion Blur for CRYENGINE 5.7.1

A second motion blur filter for CRYENGINE 5.7.1 LTS, beside the stock one. It is off until `r_MotionBlurMethod 1` is set, and the stock filter is untouched.

What it does differently:

- Works in pixels, so both axes blur alike and long trails are not capped.
- 32 pixel tiles with two directions; tiles that do not move are skipped.
- Depth aware: a sharp background stays sharp behind a moving object, and the other way round.
- The trail lies behind the object, not half in front of it.
- A shutter time longer than a frame averages the frames, so the trail follows the real path.
- Sprite particles are stretched along their own motion.

## Contents

- `src\`: the finished versions of the 6 files, in the same paths as in the engine.
- `better-motion-blur-5.7.1.patch`: the same change as a patch against the 5.7.1 source.

Development and testing happen in the engine's own repository. This one only holds the result.

## Install

Apply the patch in the engine root. Keep `-c core.autocrlf=false`, or the line endings are rewritten:

```powershell
git -c core.autocrlf=false apply --whitespace=nowarn better-motion-blur-5.7.1.patch
```

No file is new, so the build solution does not have to be generated again. Rebuild `CryRenderD3D11` (and the other renderers you use) and `Cry3DEngine`. `MotionBlur.cfx` is a shader source: copy it to `Engine\Shaders\HWScripts\CryFX\` of the engine you run if that is not the source tree.

## Use

```
r_MotionBlur 2
r_MotionBlurMethod 1
r_MotionBlurShutterSpeed 50
```

| Console variable | Default | Effect |
|---|---|---|
| `r_MotionBlurMethod` | 0 | 0 stock filter, 1 this one |
| `r_MotionBlurShutterSpeed` | 250 | Stock variable: the shutter time is 1 / value seconds. The stock default is short; 50 gives a visible trail |
| `r_MotionBlurMaxLength` | 0.05 | Longest trail of one frame, as a fraction of the picture width |
| `r_MotionBlurQuality` | 1 | 0 / 1 / 2: 6 / 8 / 12 sample pairs per direction |
| `r_MotionBlurPostFilter` | 1 | Small filter that removes the checkerboard of the two sample phases |
| `r_MotionBlurHalfRes` | 0 | Tiles with a long trail are filtered at half resolution |
| `r_MotionBlurDebug` | 0 | 1 tile classes, 2 tile velocities, 3 foreground opacity; 10 / 20 / 30 / 40 test patterns (pan, roll, near part moves, far part moves) |

`r_MotionBlurCameraMotionScale` does not apply to this filter.

## Cost

At 1920x1080, GPU time of the whole stage: about 0.2 ms, plus about 0.06 ms when the shutter time is longer than a frame. Memory: about 35 MB, plus about 75 MB for the frame history; released after 120 frames without use.

## Limits

- Something that moves far within one frame, such as a rotor, shows as separate copies at long shutter times. So do shadows.
- Water and other transparent surfaces have no velocity of their own.
- Only CPU sprite particles are stretched.
- Developed and tested with DX11 inside [ReC Sandbox](https://github.com/z060142/ReC-Sandbox). This patch against the plain 5.7.1 source was built but not run on its own.

## License

Original work © 2026 Sherefox, licensed under MIT.
Modifications to CRYENGINE remain subject to the CRYENGINE Limited License Agreement.
