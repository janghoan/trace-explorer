# trace explorer demo

Static demo of xtrace, a GUI for analysing gem5 simulations down to instructions and source lines.
Everything runs in the browser from `data.json`; there is no server.

Two slices:

| slice | workload | runs | source text |
|---|---|---|---|
| demo | an open MIT-licensed program with four phases (stream, list chase, hash probe, unpredictable branch), run twice; 20.5M instructions, 7.8M warmup | `default` (all kmhv3 prefetchers) vs `stride_only` (SMS, BOP and CDP off) | included (`demo.c`) |
| mcf 2518 | SPEC CPU2006 mcf, slice 2518, 2M instructions, 1M warmup | `fp_base` vs `fp_icp` | not included (licence); a viewer who has the files can load them into the page, read locally and never uploaded |

Simulator: XiangShan gem5, kmhv3 configuration. Built with `scripts/export_static.py --public --keep-source demo:<demo/src>` and `scripts/build_artifact.py --standalone`.
Third-party: uPlot 1.6.30 (MIT), loaded from jsDelivr.
