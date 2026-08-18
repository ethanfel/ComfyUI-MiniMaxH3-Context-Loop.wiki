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

The [complete repository catalog](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/feature/0.5-workflow-ux/example_workflows/README.md)
contains exact timing, required assets, topology, experimental status, and
prompt/media credits for every maintained example.
