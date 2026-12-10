# Context Gauge counts against the full window, not stdin `used_percentage`

Since Claude Code 2.1.336 stdin `context_window.used_percentage` counts against the auto-compact window (e.g. 400K), while `context_window_size` stays the model's full window (1M). Passing it through showed 69% for 276K tokens of 1M. The ctx Gauge therefore computes `used / context_window_size` itself, same as for subagents.

Auto-compaction still fires at the smaller window, so the context can drop while the Gauge is low. When `used_percentage` is at least 2 points ahead, it is shown as a dim `(compact N%)` hint. The auto-compact window size itself is not in stdin (ADR-0003), so only the percentage is shown.
