# Better Motion Blur for CRYENGINE 5.7.1

A second motion blur filter for CRYENGINE 5.7.1 LTS, beside the stock one. It is off until `r_MotionBlurMethod 1` is set, and the stock filter is untouched.

What it does differently:

- **Lengths in pixels.** The stock filter measures in screen fractions and stores velocities in 8 bits, so the two axes blur differently and long trails are capped. Here everything is in pixels and 16 bit float; the only limit is `r_MotionBlurMaxLength`.
- **Tiles with two directions.** The picture is divided into 32 pixel tiles that carry a primary and a secondary velocity. Tiles that do not move are skipped, tiles that move as one take a plain average.
- **Depth aware.** A sharp background stays sharp behind a moving object, and a tracked object stays sharp in front of a moving background, with a depth tolerance that grows with the distance.
- **The trail lies behind the object.** It ends where the object is in this frame, as on film. Nothing is drawn where the object has not been yet.
- **Shutter times longer than a frame.** The stock filter stretches the movement of the last frame to the shutter time, which draws one straight line however the camera really moved. Here every frame is blurred over its own time step and the frames of the shutter time are averaged, so the trail follows the path that was taken, curved or not. Changes that are not movement, such as brightness, are averaged with it.
- **Sprite particles.** A sprite is drawn as what it swept during the frame: stretched back along its own velocity and as much more transparent as it became larger.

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

Measured at 1920x1080 on one machine, GPU time of the whole stage with a shutter time longer than a frame: about 0.17 ms while nothing moves and about 0.25 ms while the whole picture moves. About 0.06 ms of that is the frame average, which is not spent at a shutter time of a frame or less.

Memory, all render targets of the engine: about 35 MB at 1080p for the filter, about 75 MB more for the frame history while the shutter time is longer than a frame, about 30 MB more with `r_MotionBlurHalfRes 1`. Each group is released after 120 frames without use.

## Limits

- Something that moves far within one frame, such as a rotor, shows as separate copies when the shutter time is longer than a frame: each frame's trail is a short straight line. Shadows have no velocity and show the same.
- Water and other transparent surfaces have no velocity of their own. They are blurred with the surface behind them, and at long shutter times by the average of the frames only.
- Only CPU sprite particles are stretched. GPU particles, ribbons and mesh particles are not.
- When the input does not move in every frame, a long shutter time shows separate copies instead of one trail.
- `r_MotionBlurHalfRes 1` can leave a line one or two pixels wide unblurred along the edge a fast object's trail starts from.
- Developed and tested with DX11 inside the [ReC Sandbox](https://github.com/z060142/ReC-Sandbox) branch of the engine, where a camera plugin switches it on. This patch against the plain 5.7.1 source was built (`CryRenderD3D11`, `Cry3DEngine`) but not run on its own. DX12 builds in the ReC Sandbox branch and was not run.

## License

Original work © 2026 Sherefox, licensed under MIT.
Modifications to CRYENGINE remain subject to the CRYENGINE Limited License Agreement.
