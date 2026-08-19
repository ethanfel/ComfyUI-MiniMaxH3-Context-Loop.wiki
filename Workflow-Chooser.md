# Workflow chooser

Start from a maintained example. Building the recursive loop by hand is an
advanced task.

| I want to… | Open this workflow |
|---|---|
| Generate from text | [T2V Normal](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/feature/0.5-workflow-ux/example_workflows/MiniMax%20H3%20T2V%20-%20Normal.json) |
| Animate an opening image | [I2V Normal](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/feature/0.5-workflow-ux/example_workflows/MiniMax%20H3%20I2V%20-%20Normal.json) |
| Move between indexed first/last images | [FL2V Normal](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/feature/0.5-workflow-ux/example_workflows/MiniMax%20H3%20FL2V%20-%20Normal.json) |
| Use pictures only when named in a scene prompt | [Ref2V Tagged](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/feature/0.5-workflow-ux/example_workflows/MiniMax%20H3%20Ref2V%20-%20Tagged.json) |
| Use the experimental Studio timeline | [T2V Studio](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/feature/0.5-workflow-ux/example_workflows/MiniMax%20H3%20T2V%20-%20Studio.json), [I2V Studio](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/feature/0.5-workflow-ux/example_workflows/MiniMax%20H3%20I2V%20-%20Studio.json), or [Ref2V Studio Tagged](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/feature/0.5-workflow-ux/example_workflows/MiniMax%20H3%20Ref2V%20-%20Studio%20Tagged.json) |
| Guide scenes with a source soundtrack | [Ref2V Studio Tagged Source Audio](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/feature/0.5-workflow-ux/example_workflows/MiniMax%20H3%20Ref2V%20-%20Studio%20Tagged%20Source%20Audio.json) |
| Inpaint a fixed or tracked region | [Masked Video Inpaint](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/feature/0.5-workflow-ux/example_workflows/MiniMax%20H3%20-%20Masked%20Video%20Inpaint.json) |
| Continue one existing clip | [Masked AV Extension — Single Clip](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/feature/0.5-workflow-ux/example_workflows/MiniMax%20H3%20-%20Masked%20AV%20Extension%20-%20Single%20Clip.json) |
| Build a reviewed multi-scene extension | [Masked AV Extension — Chain + Reference Image](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/feature/0.5-workflow-ux/example_workflows/MiniMax%20H3%20-%20Masked%20AV%20Extension%20-%20Chain%20%2B%20Reference%20Image.json) |
| Generate the gap between two clips | [Two-Clip Masked AV Bridge](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/feature/0.5-workflow-ux/example_workflows/MiniMax%20H3%20-%20Masked%20AV%20Bridge%20-%20Two%20Clips.json) |

## Normal or Studio?

- **Normal** uses the standard Plan and Scene Prompt Editor. Choose this first.
- **Studio** adds the experimental timeline-oriented Plan Studio and Rich Scene
  Prompt Editor. It does not improve or otherwise change the sampling graph.

## Active or archived?

Maintained v0.5 workflows live directly in `example_workflows/`. Older numeric
schedule, v2, and research graphs live in `example_workflows/Archive/`. They
remain useful for migration and compatibility, but are not recommended starting
points.

## What each family demonstrates

- **T2V:** two generated scenes, one sampling body, generated audio, and a
  standard 22-frame Guide transition.
- **I2V:** the opening image passes only to scene 1; later scenes continue from
  Motion Context instead of reapplying the image.
- **FL2V:** Frame Index Switch alternates explicit last-frame destinations by
  scene index.
- **Ref2V:** Basic uses global native references; Tagged activates readable
  `@tags`; Studio adds experimental timeline authoring and run restoration.
- **Source Audio Ref2V:** Source Timeline registers one full track, and Current
  Shot provides exact scene-local reference slices.
- **Masked inpaint:** source AV, mask slicing, exact H3 mask cells, checkpoints,
  review, and assembly remain in the normal loop.
- **Masked extension:** a protected 39-frame picture/audio prefix continues
  existing footage; the chained version adds review and a tagged image ref.
- **Bridge:** protects both endpoints and generates only the missing middle in
  one non-recursive target.

See [Example assets](Example-Assets) before opening I2V, FL2V, Ref2V, or masked
examples. See [Node reference](Node-Reference) when identifying graph stages.
