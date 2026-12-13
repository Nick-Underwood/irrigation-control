# Example zones

| Zone | Hardware | Rule |
| --- | --- | --- |
| `demo-bed-a` | Drip line | Run by itself and cap the run time. |
| `demo-container-b` | Standalone valve | Skip it when disabled. Keep a manual stop. |

For each zone, write down what controls it, when it can run, how long it can run, and what sensor readings it needs. Keep the actual entity IDs in your Home Assistant config. Test what happens when a sensor goes offline.
