# Configuration Reference

## CLI surface
- `cargo run -- show-config`: print the canonical default config as pretty JSON.
- `cargo run -- run [--config PATH] --output PATH`: load JSON config, run the offline pipeline, redraw a stage progress bar on `stderr` when attached to a terminal, fall back to line-based progress when redirected, and write the rendered WAV output.
- `cargo run -- validate-config PATH`: load JSON config and print the validated summary without running synthesis.

## Canonical default config
```json
{
  "corpus": {
    "root": "",
    "grain_size_ms": 100,
    "grain_hop_ms": 50,
    "mono_only": true
  },
  "target": {
    "path": "",
    "frame_size_ms": 100,
    "hop_size_ms": 50
  },
  "matching": {
    "alpha": 1.0,
    "beta": 0.25,
    "transition_descriptor_weight": 1.0,
    "transition_seek_weight": 0.5,
    "source_switch_penalty": 0.25,
    "repetition_penalty": 0.0,
    "repetition_window_steps": 0
  },
  "micro_adaptation": {
    "gain": "off",
    "envelope": "off"
  },
  "synthesis": {
    "window": "hann",
    "output_hop_ms": 50,
    "overlap_schedule": "fixed",
    "irregularity_ms": 0,
    "grain_length_variation": {
      "enabled": false,
      "min_ms": 160,
      "max_ms": 360,
      "seed": 0
    },
    "normalize_overlap": false
  },
  "rendering": {
    "output_sample_rate": 48000,
    "mode": "mono",
    "stereo_routing": "duplicate-mono",
    "post_convolution": {
      "enabled": false,
      "source": "target",
      "audio_path": "",
      "dry_mix": 1.0,
      "wet_mix": 1.0,
      "normalize_output": true
    },
    "ambisonics": {
      "order": 1,
      "channel_ordering": "acn",
      "normalization": "sn3d",
      "positioning_json_path": ""
    }
  }
}
```

## Section notes
- `corpus`: fixed-grid grain planning for corpus ingestion. `root` is the WAV file or directory root. `mono_only=true` keeps the mono corpus baseline explicit by downmixing stereo corpus WAVs before segmentation.
- `target`: target analysis input and frame grid. `path` is the target WAV path.
- `matching`: baseline target and transition cost weights. All values must be finite. `repetition_penalty` adds a cost to audio used within the last `repetition_window_steps` target frames (see `matching-model.md`); `0.0` disables it. Both fields may be omitted.
- `micro_adaptation`: deterministic post-selection gain and carrier-envelope modes. Allowed values are `off`, `match-target-rms`, and `inherit-carrier-rms`. Carrier-envelope transfer follows the scheduled synthesis timeline, so it stays aligned even when `target.hop_size_ms` and `synthesis.output_hop_ms` differ.
- `synthesis`: overlap-add windowing and scheduling. Current `window` baseline is `hann`.
  - `grain_length_variation`: when enabled, each scheduled grain gets a pseudo-random length in `min_ms..=max_ms`, reproducible from `seed`. It starts where the matched grain starts and is cut short at the end of its source. Matching and descriptors still use `corpus.grain_size_ms`, so longer grains include audio that was not analyzed.
  - `normalize_overlap`: divides the output by the square root of the summed squared windows, which keeps the level steady for unrelated grains however much they overlap. Identical or contiguous grains can come out louder. A floor preserves the fades at the edges.
  - Both fields may be omitted.
- `rendering`: output sample rate, output routing, and optional post-convolution. Corpus and target inputs are resampled to `output_sample_rate` before segmentation, analysis, and synthesis. When post-convolution is enabled, the convolution audio comes either from the original target file (`source = "target"`) or from an explicit WAV path (`source = "audio-file"` with `audio_path`). Ambisonics currently renders a first-order FOA WAV baseline behind the existing `ambisonics-reserved` mode name for compatibility.

## Ambisonics positioning JSON
`rendering.ambisonics` carries the intended HOA output convention plus a separate JSON file owned by the rendering stage. The baseline keeps the deterministic center trajectory separate from the cloud jitter around that trajectory.

- `order`: ambisonics order. Current runtime supports only `1`.
- `channel_ordering`: current baseline accepts `acn`.
- `normalization`: current baseline accepts `sn3d` and `n3d`. The default is `sn3d`.
- `positioning_json_path`: external trajectory+jitter JSON consumed by the rendering stage.

```json
{
  "space": "cartesian",
  "loop": false,
  "default_curve": "linear",
  "trajectory": [
    {
      "time_ms": 0,
      "position": { "x": 0.0, "y": 1.0, "z": 0.0 },
      "to_next": { "curve": "linear" }
    },
    {
      "time_ms": 1200,
      "position": { "x": 0.6, "y": 0.2, "z": 0.1 },
      "to_next": { "curve": "catmull-rom", "tension": 0.5 }
    },
    {
      "time_ms": 2600,
      "position": { "x": -0.3, "y": 0.4, "z": 0.2 }
    }
  ],
  "jitter": {
    "mode": "gaussian",
    "per_grain": true,
    "seed": 42,
    "spread": { "x": 0.08, "y": 0.08, "z": 0.04 },
    "smoothing_ms": 80
  }
}
```

- `space`: current baseline accepts only `cartesian`.
- `loop`: when `true`, the trajectory is intended to wrap after the last waypoint; rendering is still reserved, so this is validated and carried forward only.
- `default_curve`: fallback segment curve when a waypoint omits `to_next`.
- `trajectory[*].to_next.curve`: allowed values are `hold`, `linear`, `catmull-rom`.
- `trajectory[*].to_next.tension`: optional and only valid with `curve = "catmull-rom"`.
- `jitter.spread`: non-negative cloud radius per axis around the deterministic path center.
- `jitter.seed`: explicit deterministic seed for future spatial jitter generation.

## Validation rules
- Unknown JSON fields are rejected at every config level.
- `corpus.grain_size_ms > 0`
- `corpus.grain_hop_ms > 0`
- `target.frame_size_ms > 0`
- `target.hop_size_ms > 0`
- matching weights must all be finite
- `matching.repetition_penalty >= 0.0`, and a positive penalty requires `repetition_window_steps > 0`
- `synthesis.output_hop_ms > 0`
- enabled `grain_length_variation` requires `min_ms >= 2 * output_hop_ms` and `max_ms >= min_ms`
- `rendering.output_sample_rate > 0`
- `overlap_schedule = "fixed"` requires `irregularity_ms = 0`
- `overlap_schedule = "alternating"` requires `irregularity_ms > 0` and `< output_hop_ms`
- `post_convolution.dry_mix` and `wet_mix` must stay within `0.0..=1.0`
- enabled `post_convolution` with `source = "audio-file"` requires a non-empty `audio_path`
- `ambisonics.order >= 1`
- `rendering.mode = "ambisonics-reserved"` requires `ambisonics.order = 1`
- `rendering.mode = "ambisonics-reserved"` requires a readable positioning JSON with a non-empty strictly increasing trajectory starting at `time_ms = 0`
- ambisonics waypoint positions must contain finite `x`, `y`, `z` values
- ambisonics `default_curve` and `to_next.curve` must deserialize to known enum values
- ambisonics `to_next.tension` must be finite, within `0.0..=1.0`, and only appear with `curve = "catmull-rom"`
- ambisonics jitter spread values must be finite and `>= 0.0`

## Run-time requirements
- `run` requires a non-empty `corpus.root`.
- `run` requires a non-empty `target.path`.
- `run` requires an explicit `--output PATH`.
- `run` creates the parent directory for the output WAV when it does not already exist.
- enabled `post_convolution` with `source = "target"` reuses the original target WAV as convolution audio and resamples it to `output_sample_rate`
- enabled `post_convolution` with `source = "audio-file"` requires a readable WAV at `audio_path`; mono and stereo files are accepted, wider channel layouts are averaged to mono before convolution

## Enum values
- `micro_adaptation.gain`: `off`, `match-target-rms`
- `micro_adaptation.envelope`: `off`, `inherit-carrier-rms`
- `synthesis.window`: `hann`
- `synthesis.overlap_schedule`: `fixed`, `alternating`
- `rendering.mode`: `mono`, `stereo`, `ambisonics-reserved`
- `rendering.stereo_routing`: `duplicate-mono`
- `rendering.post_convolution.source`: `target`, `audio-file`
- `rendering.ambisonics.channel_ordering`: `acn`
- `rendering.ambisonics.normalization`: `sn3d`, `n3d`

## Current ambisonics output
- `rendering.mode = "ambisonics-reserved"` currently emits a 4-channel FOA WAV in ACN channel order.
- Supported conventions: `order = 1`, `channel_ordering = "acn"`, `normalization = "sn3d"` or `"n3d"`.
- Higher ambisonics orders remain unimplemented and are rejected at config validation time.
