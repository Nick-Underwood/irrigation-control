# Architecture

1. A demand calculator combines weather observations with zone characteristics to recommend a run duration. Treat the recommendation as data, not as a command.
2. A scheduler assigns eligible zones to permissible windows and applies runtime limits. Keep only one scheduling authority per valve to prevent duplicate runs.
3. Home Assistant owns actuation, status, and local safety checks. It should reject a request when an explicit inhibit is active or when an input required for safe operation is missing.
4. A planning application may propose zone configuration and read back status. Use stable logical zone IDs and map them to actual entities only in private deployment configuration. Keep runtime status separate from desired configuration, and reconcile mismatches rather than echoing updates back indefinitely.

## Operating safeguards

- Keep manual stop and seasonal disable available independently of the planner.
- Enforce maximum duration and account for hardware limits on simultaneous zones.
- Handle stale weather data and unavailable devices explicitly; do not assume an unavailable device is off.
- Preserve enough status to distinguish queued, started, stopped, skipped, and failed runs.
- Validate with simulated demands, stale inputs, and duplicate requests before enabling hardware. Review the scheduler and controller independently so their schedules cannot overlap unintentionally.
