# libero — pretrained checkpoint preprocessing contract

The LIBERO runtime code has been removed from this repo. To later reload the
pretrained `libero` checkpoints (`pi0_libero`, `pi0_fast_libero`, `pi05_libero`,
and the low-mem-finetune variants) into a fresh harness, the following
policy-side conventions must be reproduced. These are the non-obvious bits — the
benchmark's own docs cover everything else.

## Observations

- Two cameras are consumed: a third-person view (`agentview_image` in the sim)
  routed to the model slot `base_0_rgb`, and a wrist view
  (`robot0_eye_in_hand_image`) routed to `left_wrist_0_rgb`. The model also has
  a `right_wrist_0_rgb` slot — for LIBERO it is always filled with a zero image
  of the same shape as the third-person view.
- Both camera images are **rotated 180°** (vertical flip + horizontal flip,
  i.e. `[::-1, ::-1]`) before being passed to the policy. The training data was
  rendered upside-down relative to the sim's native output, so the runtime must
  un-rotate to match. Skipping this gives plausible-looking but useless images.
- Sim renders at **256×256**; the model expects **224×224**. Resize is
  letterbox-style (pad to preserve aspect ratio), not center-crop.
- Pixel format passed to the model: uint8 in `[0, 255]`, channel-last (H, W, C),
  RGB.
- Image-mask handling differs by model family: for **pi0**, the
  `right_wrist_0_rgb` mask is `False` (the zero pad is masked out). For
  **pi0-FAST**, the same mask is `True` (FAST does not mask padded image slots).
  The other two slots are always `True`. Loading a pi0 checkpoint with a
  pi0-FAST mask convention (or vice versa) will silently degrade performance.

## State

- 8-dim vector, in this exact order: 3-dim EE position, 3-dim EE rotation as
  axis-angle, 2-dim gripper qpos.
- Quaternion convention used to derive the axis-angle: scalar-last
  `[x, y, z, w]` (robosuite's convention). The conversion clips the scalar
  component to `[-1, 1]` before `acos` and returns zeros when the rotation is
  near-identity.
- EE pose is in robosuite's default world/base frame (no extra canonicalization
  is applied).

## Initialization

- Reset must replay the **per-episode initial states shipped with the LIBERO
  task suite** (one per episode index, fetched from the task suite's
  init-state list). Resetting to the env's default home pose puts the policy
  out-of-distribution — every reported success number assumes the saved init
  states are used.
- After reset, a settle period of **10 zero-delta steps** is required before
  the first policy step, to let objects dropped at init fall and stabilize.
  Each settle action is `[0, 0, 0, 0, 0, 0, -1.0]` (6 zero deltas + the
  "gripper open" command — see Actions).
- The env's seed measurably affects object positions even when the saved init
  state is used; pin the seed for reproducibility.

## Actions

- 7-dim: 3 translation deltas, then 3 rotation deltas, then 1 gripper command.
  The model emits a higher-dimensional action chunk; only the **first 7 dims**
  are used per timestep.
- Translation and rotation are **deltas**, not absolute targets. The rotation
  delta uses the same axis-angle parameterization as the state's rotation
  field.
- Gripper convention: **`-1.0` = open, `+1.0` = closed**. (The settle-period
  idle action uses `-1.0`, i.e. "hold open"; verify against demo data if
  reusing this checkpoint with a different harness, since some downstream
  tools flip this sign.)
- Actions are emitted in chunks; the runtime executes 5 actions per server
  query before requesting the next chunk (i.e. `replan_steps=5`). Different
  replan cadences are valid but change the closed-loop behavior — the
  reported numbers were measured at 5.
- No additional clip/rescale is applied on the runtime side beyond the
  truncation to 7 dims; whatever range the model emits is sent to the env
  as-is.
