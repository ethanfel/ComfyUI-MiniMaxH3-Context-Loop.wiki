# Node guide

Use this page to recognize the visible nodes and their normal connections.
Start from a supplied workflow instead of rebuilding the recursive loop by
hand.

## Disabled-node legend

| Representation | ComfyUI mode | Meaning |
|---|---:|---|
| **Solid card — ACTIVE** | `0` | Executes when its output is requested. |
| **Grey dashed card — MUTED** | `2` | Remains in the graph but produces no output. |
| **Dashed amber card — BYPASSED** | `4` | Skips its operation and forwards a compatible input. |

The supplied generation examples keep **Load Manifest → Assemble later** muted.
Unmute that pair only for recovery assembly. Some optional upscale attention
overrides are bypassed intentionally for compatibility.

## Main loop

| Node | Normal input → output | Use it for |
|---|---|---|
| **Generation Profile** | continuity/audio choices → `chain_policy` | Choose normal behavior with two controls. |
| **Plan** | prompts, `run_name`, size, policy → `plan` | Define the production. |
| **Preflight** | Plan → checked Plan and report | Catch errors before model loading. |
| **Loop Start** | checked Plan → flow and state | Start or resume the run. |
| **Current Shot** | state → prompt, seed, timing, size | Drive the current scene. |
| **Current Tagged Ref2VA Scene** | state, CLIP, VAEs, refs → conditioning and latent | Compile prompt-selected references in compact Ref2VA graphs. |
| **Chain Context** | state, conditioning, VAE, latent → conditioned latent | Add the selected continuity. |
| **Loop Trim** | decoded frames/audio and trim count → delivered media | Remove repeated incoming context. |
| **Segment + Checkpoint** | state, media, latent → segment | Save the take and resume data. |
| **Review Gate** | state and segment → reviewed segment | Approve, retry, reroll, or stop. |
| **Loop End** | flow, state, media, latent, segment → manifest | Advance or finish the loop. |
| **Assemble** | manifest → MP4 path | Join selected scenes and mux final audio. |

## Authoring and media

| Node | Use it for |
|---|---|
| **Scene Prompt Editor** | Stable per-scene prompt editing and history. |
| **Plan Studio (Experimental)** | Timeline placement, chapters, previews, and alternate final-cut takes. |
| **Project Asset Carousel** | One library for project media, tags, and Source track. |
| **Scene LoRA Scheduler** | Select different connected LoRA routes per scene. |
| **Tagged Picture / Video / Motion / Audio Ref** | Register prompt-selected `@tag` media. |
| **Scheduled Picture / Video / Audio Ref** | Assign media by scene number or range. |
| **Source Timeline** | Register reusable source video/audio once. |
| **Frame Gate** | Apply an opening image only to scene 1. Do not bypass it in I2V graphs. |

## Runs and recovery

| Node | Use it for |
|---|---|
| **Run Manager** | Restore a Plan, Source Timeline, and archived loader assets. |
| **Checkpoint Manager** | Inspect branches and alternates, activate a take, or remove safe leaves. |
| **Load Manifest** | Load accepted scenes without rendering. Usually muted. |
| **Export PNG Sequence** | Re-decode saved H3 latents to frames. |
| **Full-Chain Latent Video Adapter** | Build a continuous disk-backed input for SeedVR2. |

## Masked editing

| Node | Use it for |
|---|---|
| **Loop Source AV Target** | Slice and encode the current source interval. |
| **Loop Mask Slice** | Keep static or tracked masks aligned with scene timing. |
| **Grid Preview** | Inspect the exact H3 cells that will change. |
| **Apply Target Mask** | Attach spatial and audio denoise masks. |
| **Master Audio + Video Prefix** | Protect exact source audio and an incoming picture prefix. |
| **Two-Clip AV Bridge** | Protect both ends and generate the middle gap. |

The repository's [full node guide](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/nightly/docs/NODE_REFERENCE.md)
lists sockets, optional inputs, and advanced groups.
