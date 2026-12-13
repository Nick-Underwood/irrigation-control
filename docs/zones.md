# Synthetic zone inventory

These are fictional examples, not an inventory of an installation.

| Logical zone | Hardware class | Example limits |
| --- | --- | --- |
| `demo-bed-a` | Drip irrigation | One run at a time; site-specific maximum runtime |
| `demo-container-b` | Independent valve | Skip when disabled; keep a local manual stop |

For each zone, record the hardware class, logical ID, controlling scheduler, allowed window, maximum run length, and required sensors. Store private entity mappings, physical locations, and real schedules outside this public repository. Test missing or stale input as well as the normal watering cycle.
