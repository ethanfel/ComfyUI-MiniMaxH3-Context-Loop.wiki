# Review, resume, and recovery

## Review a take

Every scene is checkpointed before Review Gate waits. You can approve, retry,
reroll the seed, or approve and stop with a valid partial run.

Set `candidate_count` above 1 to collect several takes. The selected take—not
simply the last generated one—becomes the exact context for the next scene.
Checked alternatives remain in checkpoint history.

## Resume a run

Keep the original `run_name` and generation dependencies, then set `start_clip`
to the scene you want. `scene_range` accepts one scene (`3`) or one continuous
range (`3:8`).

Preflight compares the saved and current dependencies. Editing the scene being
resumed or a later scene is safe; changing an accepted predecessor can require
regeneration.

`verify_resume_history = false` is an expert override. It skips Plan/history
matching, but never skips missing files, hashes, tensor shapes, or checkpoint
integrity checks.

## Restore or branch

- **Run Manager** restores a saved Plan, Source Timeline, and archived loader
  assets.
- **Checkpoint Manager** previews immutable revisions, branches, and nested
  final-cut alternates. It can activate a take or delete a safe inactive leaf.
- **Load Manifest** verifies the longest contiguous accepted prefix for later
  assembly. It does not run the sampler.

Checkpoint Manager outputs `selected_manifest`; it is not a Plan pass-through.
Connect Plan only when you want run preselection or saved Plan restoration.

## Alternate final-cut takes

Use an alternate when one accepted scene needs a picture-only correction but
later scenes already depend on the original checkpoint.

1. Open the scene in Plan Studio.
2. Expand **Alternate final-cut take**.
3. Edit its prompt and seed, enable it, and queue.
4. Approve it in Review Gate.

The alternate replaces that scene's picture in preview and final assembly. It
does not change downstream ancestry or audio. Plan Studio marks it `ALT`, and
Checkpoint Manager nests it under the original take.

Keep the same scene identity and duration. If a later scene exists, set its
incoming blend to `0`; its saved overlap still shows the original picture.

## Assemble later

Unmute **Load Manifest → Assemble later** and queue only Assemble. Complete and
partial manifests can be joined without sampling again.

```text
ComfyUI/output/h3_chains/<run_name>/
```

This folder contains segments, checkpoints, revisions, generated-audio
sidecars, final output, and recovery metadata. Writes are atomic, so an
interrupted retry does not replace the last valid checkpoint.

## Upscale a selected run

Checkpoint Manager can feed a verified lineage to either:

- **Full-Chain Latent Video Adapter → SeedVR2** for one continuous disk-backed
  video; or
- the supplied **H3 LBH 3D** child-loop workflows for per-scene latent upscale.

Upscale outputs live below `upscaled/<profile>/` and do not overwrite source
checkpoints.

The repository's [full recovery guide](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop/blob/nightly/docs/RUNS_AND_RECOVERY.md)
covers branch deletion, memory cleanup, blend schedules, and finishing options.
