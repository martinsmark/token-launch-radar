# Token Launch Radar

A static, offline token launch radar for the Make.fun bounty. The Node 22 entry reads the sealed protocol snapshot, ranks pre-token protocols by an explicit implied-value model, and produces a filterable dashboard with detail views and derived farm plans.

Run it locally:

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

The generated dashboard is available in `out/dashboard/`.
