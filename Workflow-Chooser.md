# Workflow chooser

Choose the smallest graph that matches your input. Start with **Normal**;
Studio adds editorial tools but uses the same sampler.

| Starting point | Recommended workflow |
|---|---|
| Text only | [T2V Normal](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/nightly/example_workflows/T2V%20Normal%20-%20MiniMax%20H3.json) |
| One opening image | [I2V Normal](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/nightly/example_workflows/I2V%20Normal%20-%20MiniMax%20H3.json) |
| First and last images | [FL2V Normal](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/nightly/example_workflows/FL2V%20Normal%20-%20MiniMax%20H3.json) |
| A few global Ref2VA references | [Ref2V Basic](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/nightly/example_workflows/Ref2V%20Basic%20-%20MiniMax%20H3.json) |
| Prompt-selected references | [Ref2V Tagged](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/nightly/example_workflows/Ref2V%20Tagged%20-%20MiniMax%20H3.json) |
| Prompt-selected references plus source audio | [Ref2V Studio Tagged Source Audio](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/nightly/example_workflows/Ref2V%20Studio%20Tagged%20Source%20Audio%20-%20MiniMax%20H3.json) |
| Video inpainting | [Masked Video Inpaint](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/nightly/example_workflows/Masked%20Video%20Inpaint%20-%20MiniMax%20H3.json) |
| Ref2VA-guided inpainting | [Ref2V Masked Video Inpaint](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/nightly/example_workflows/Ref2V%20Masked%20Video%20Inpaint%20-%20MiniMax%20H3.json) |
| Continue one clip | [Masked AV Extension — Single Clip](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/nightly/example_workflows/Masked%20AV%20Extension%20-%20Single%20Clip%20-%20MiniMax%20H3.json) |
| Continue a reviewed chain | [Masked AV Extension — Chain](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/nightly/example_workflows/Masked%20AV%20Extension%20-%20Chain%20%2B%20Reference%20Image%20-%20MiniMax%20H3.json) |
| Fill the gap between two clips | [Masked AV Bridge — Two Clips](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/nightly/example_workflows/Masked%20AV%20Bridge%20-%20Two%20Clips%20-%20MiniMax%20H3.json) |
| Upscale a saved run | [Deferred-upscale examples](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/tree/nightly/example_workflows#deferred-upscale) |

## Labels used in the graphs

| Label | Meaning |
|---|---|
| **Normal** | Standard Plan and Scene Prompt Editor. Start here. |
| **Studio** | Experimental Plan Studio and rich editor. Sampling is unchanged. |
| **Experimental** | Useful test graph, not a default recommendation. |
| **Muted** | Mode `2`; present but does not run. |
| **Bypassed** | Mode `4`; forwards a compatible input without applying its operation. |

Most generation examples ship with a muted **Load Manifest → Assemble later**
branch. Leave it muted during generation. See [Node guide](Node-Reference) for
the disabled-node legend.

Older examples are kept in `example_workflows/Archive/`. Use them only to
reproduce or migrate an older graph.

See the repository's [full workflow catalog](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/tree/nightly/example_workflows)
for specialized and deferred-upscale requirements.
