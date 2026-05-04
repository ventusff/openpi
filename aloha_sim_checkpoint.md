# aloha_sim — checkpoint contract

Just enough to reload the `pi0_aloha_sim` checkpoint later, without the rest of
the benchmark wiring. Scoped strictly to **aloha_sim** — the real-robot ALOHA
flow lives separately in `examples/aloha_real/` and is unaffected.

## Identity

- Train config name: `pi0_aloha_sim`
- Checkpoint path: `gs://openpi-assets/checkpoints/pi0_aloha_sim`
- Initialised from: `gs://openpi-assets/checkpoints/pi0_base/params`
- Trained for: 20,000 steps
- Default text prompt: `"Transfer cube"`

## Simulator

- Engine: `gym_aloha` (Hugging Face gym), invoked via `gymnasium.make`.
- Default task id: `gym_aloha/AlohaTransferCube-v0`.
- Gym `obs_type`: `"pixels_agent_pos"` — episode supplies one image stream
  plus a joint-state vector.
- Renderer: MuJoCo (EGL backend; `MUJOCO_GL=egl`).
- Wall-clock pacing: max 50 Hz at the runtime layer.

## Dataset (training source)

- LeRobot repo id: `lerobot/aloha_sim_transfer_cube_human`.
- DataConfig flavour: the standard ALOHA LeRobot DataConfig with
  `use_delta_joint_actions=False` (absolute joint targets, **not** deltas).
- `adapt_to_pi=True`: the standard openpi ALOHA adaptation is applied — gripper
  channels are rescaled into the pi-style normalised range and the per-arm
  joint sign convention is flipped to match the pi0 frame. Anything reloading
  this checkpoint must reproduce that adaptation, or the action distribution
  will be off.
- Repack mapping (LeRobot → policy): `observation.images.top → cam_high`,
  `observation.state → state`, `action → actions`.

## Observation contract (what the policy expects per step)

- `state`: shape `(14,)`, float — 14-DoF ALOHA joint positions from the gym
  `agent_pos` channel. Order matches the upstream gym_aloha convention
  (per-arm 6 joints + 1 gripper, two arms).
- `images.cam_high`: shape `(3, 224, 224)`, dtype `uint8`, RGB.
  - **Channel-first** `[C, H, W]` (gym returns `[H, W, C]`; the example
    transposes before sending — anything else feeding this checkpoint must do
    the same transpose).
  - Resize is the openpi `resize_with_pad` style (224×224, letterboxed pad,
    not a stretch). Source frame is the `pixels.top` view of the gym obs.
  - Only `cam_high` is supplied; the wrist / low / left / right camera slots
    that aloha_real uses are **absent** in sim.
- `prompt`: optional free-text string. The training default is
  `"Transfer cube"`; at inference the broker forwards whatever the client
  passes.

## Action contract (what the policy returns)

- Shape: `(action_horizon, 14)`, float. The 14 channels are absolute joint
  targets in the same per-arm/per-gripper order as `state`, **not** deltas.
- `action_horizon` is whatever the loaded model config declares (the
  pi0-class default is 50 at training time). The aloha_sim runtime example
  brokers chunks of 10 to the env at a time.
- Step delivery: the runtime hands each step's `action["actions"]` (a single
  14-vector, sliced from the chunk) to the gym env's `.step()`.

## Recording / playback hook (only relevant if you replay rollouts)

- Saved video frames are taken from `observation["images"]["cam_high"]`,
  transposed back to `[H, W, C]`, and written at 50 fps.

## Things this contract deliberately does *not* cover

- Anything aloha_real-specific (extra cameras, hardware bring-up,
  realsense_publisher.py, the `pi0_aloha_towel/tupperware/pen_uncap`
  checkpoints). Those still live in the repo; this file is only for
  reloading the *sim* checkpoint after the sim wiring has been removed.
