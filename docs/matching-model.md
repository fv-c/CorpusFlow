# Matching Model Notes

## Baseline cost
`C_t(j) = alpha * target_distance + beta * transition_cost + repetition_cost`

## Baseline terms
- `target_distance`: descriptor distance between current target frame and candidate grain
- `transition_cost`: weighted combination of descriptor continuity, normalized seek distance, and optional source-switch penalty

## Baseline defaults
- Distance metric: squared Euclidean on normalized descriptor vectors
- Selection: greedy per frame with previous-choice context
- Transition defaults:
  - descriptor continuity term enabled
  - normalized seek-distance term enabled
  - source-switch penalty enabled

## Repetition penalty
- Off by default (`repetition_penalty = 0.0`).
- Selecting a grain marks it and every grain of the same source that shares audio with it.
- A marked grain costs `repetition_penalty * (window + 1 - age) / window` for `age <= repetition_window_steps`, then 0.
- The grain that directly follows the previous one in the same source is exempt: that is forward playback.
- The term is not scaled by `beta`, so it also works with continuity disabled (`beta = 0`).

## Extension points
- Top-k stochastic selection
- Continuity constraints
- Path search variants

Keep extensions out of the first working matcher.
