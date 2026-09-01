# MiniMax H3 Contex Loop

Build a multi-scene MiniMax H3 video with one reusable ComfyUI graph. Review
each scene, retry mistakes, resume interrupted runs, and assemble accepted
takes from disk.

> **Contex** is the intentional repository spelling. This wiki follows the
> current `nightly` branch. Models are not included.

## Start here

1. [Install and make a first video](Getting-Started)
2. [Choose the smallest workflow for your input](Workflow-Chooser)
3. [Recognize the nodes and disabled branches](Node-Reference)

## Find your task

| I want to… | Read this |
|---|---|
| Write, reorder, or retry scenes | [Plan and scene authoring](Plan-and-Scene-Authoring) |
| Manage pictures, video, audio, and Source-track assets | [Project Asset Carousel](Project-Assets) |
| Choose visual continuity or audio behavior | [Continuity and audio](Continuity-and-Audio) |
| Use prompt-selected or scheduled references | [References and source media](References-and-Source-Media) |
| Inpaint, outpaint, extend, or bridge video | [Masked editing](Masked-Editing) |
| Resume, restore, branch, or assemble a run | [Review, resume, and recovery](Review-Resume-and-Recovery) |
| Fix a missing-node or runtime problem | [Troubleshooting](Troubleshooting) |
| Move an older graph forward | [Compatibility and migration](Compatibility-and-Migration) |

## What the pack adds

- One scene Plan drives one recursive sampler body.
- Each take is checkpointed before review.
- A simple Generation Profile controls visual and audio continuity.
- Tagged references activate only when their `@tag` appears in the scene.
- Accepted scenes can be resumed, branched, assembled, or upscaled later.

Start with a **Normal** workflow. Studio is an optional editorial interface; it
does not improve the sampler.
