# Feature origins

This project distinguishes five relationships:

- **Original** — designed and implemented in this repository.
- **Adapted** — implementation work is based on identified upstream code or an
  algorithm.
- **Inspired** — an upstream idea informed a new local implementation.
- **Integrated** — this pack interoperates with an upstream API.
- **Compatibility** — retained so saved workflows or other packs keep working.

## At a glance

| Feature | Relationship and source |
|---|---|
| Motion Context foundation, last-frame support, 56-frame context, Seam Probe | Adapted from [NikoDemon80/ComfyUI-H3-Motion-Context](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context) |
| Recursive Plan, checkpoints, review, resume, assembly, Run Manager | Original to this repository |
| Native Guide placement | Integrated with [ComfyUI PR #15439](https://github.com/Comfy-Org/ComfyUI/pull/15439) |
| Per-token AV mask execution | Integrated with [ComfyUI PR #15375](https://github.com/Comfy-Org/ComfyUI/pull/15375) |
| Hard/Soft AV, exact AV timing, master audio, clip bridge | Adapted from [seitanism/ComfyUI-H3-Motion-Context-MultiRef](https://github.com/seitanism/ComfyUI-H3-Motion-Context-MultiRef) |
| General masked editing | Adapted from [ethanfel/ComfyUI-MiniMaxH3-PerRowMasking](https://github.com/ethanfel/ComfyUI-MiniMaxH3-PerRowMasking) |
| Exact causal/token mask conversion | Adapted from [drozbay/MaskVidExperiments](https://github.com/drozbay/MaskVidExperiments) |
| Detail Guide | Adapted from [MacroSony/minimax-h3-chained-character-swap](https://github.com/MacroSony/minimax-h3-chained-character-swap) |
| Detail AV | Adapted from [beijinren/ComfyUI-H3-Context-Noise](https://github.com/beijinren/ComfyUI-H3-Context-Noise) |
| Selected editor reference/dialogue interactions | Inspired by [nkxx188/ComfyUI-MiniMaxH3-Easy](https://github.com/nkxx188/ComfyUI-MiniMaxH3-Easy) |
| Legacy widget-width repair | Adapted with permission from [pekkAi-dev/ComfyUI-LegacyWidgetWidthFix](https://github.com/pekkAi-dev/ComfyUI-LegacyWidgetWidthFix) |

The repository's [feature traceability matrix](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/feature/0.5-workflow-ux/docs/FEATURE_TRACEABILITY.md)
links each feature to local implementation files, upstream revisions, pull
requests, and local commits.

[Third-party notices](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/feature/0.5-workflow-ux/THIRD_PARTY_NOTICES.md)
are the authoritative attribution and license record.
