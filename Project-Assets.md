# Project Asset Carousel

Use Project Asset Carousel when separate image, video, audio, and tag nodes make
the workflow difficult to manage. It keeps one run's media in one project
library.

## Connect it

```text
Project Asset Carousel.project_assets  ──>  Plan.project_assets
Project Asset Carousel.references      ──>  Tagged Ref2VA.references
```

A **Source track** assigned in the Carousel is stored in Plan for Loop Start,
Plan Studio, recovery, and Assemble. A second Source Timeline wire is normally
unnecessary.

## Add and assign media

Drop files onto the node, upload them, import them from `ComfyUI/input/`, or
copy an asset from another Carousel project. Then assign a role:

| Role | Effect |
|---|---|
| Native tagged reference | Makes media available through an `@tag`. |
| Semantic picture | Makes a still available as a `#tag` presentation anchor. |
| Source track | Supplies recoverable source video/audio. |
| Unassigned | Keeps the card without using a reference slot. |

Only references used by the current scene are decoded during sampling.

## Organize and edit

- Create folders and reorder cards.
- Duplicate a card or the complete project.
- Create nondestructive image crop, resize, or upscale variants.
- Keep audio lyrics as project notes.

Image editing creates a new PNG; it never overwrites the source. Model upscale
queues only the Carousel and its lazy model dependency, not the H3 loop.

## Storage and recovery

```text
ComfyUI/input/h3_projects/<run_name>/
ComfyUI/output/h3_chains/<run_name>/project_assets/
```

The first path owns project media. The second keeps recovery copies and catalog
metadata with the run. Deleting a generated run through Checkpoint Manager does
not delete the project-owned input assets.

Next: [prompt-selected references](References-and-Source-Media) or
[run recovery](Review-Resume-and-Recovery).
