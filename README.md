# trace explorer demo

Static demo of xtrace, a GUI for analysing gem5 simulations down to instructions and source lines.

- Data: mcf (SPEC CPU2006) slice 2518, 2M instructions (1M warmup), two gem5 configurations: `fp_base` and `fp_icp`.
- Source text is left out for licence reasons; line numbers, counts and disassembly remain.
- Everything runs in the browser from `data.json`; there is no server.

Built with `scripts/export_static.py --public` and `scripts/build_artifact.py --standalone`.
Third-party: uPlot 1.6.30 (MIT), loaded from jsDelivr.
