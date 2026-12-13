# How it fits together

- The calculator uses the weather and zone settings to suggest a run time. It doesn't open valves.
- The scheduler picks a time and caps the run length. Give each valve one scheduler so it doesn't run twice.
- Home Assistant controls the valves and checks that it's safe to run. If a required reading is missing or a stop is active, skip the run.
- The planner can suggest changes and read current status. Map zone names to actual entities in your Home Assistant setup.

Keep a manual stop and a seasonal shutoff. Cap how many valves can run at once. If a valve is unavailable, don't assume it's closed.

Before turning on the hardware, test a normal run, a duplicate request, and missing or stale sensor data. Track whether each run was queued, started, stopped, skipped, or failed.
