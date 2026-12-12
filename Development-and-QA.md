# Development and QA


GitHub defaults to `main`. Review current candidate work on
`release/mediaforge-0.5.0`; verify the exact branch tip and revision before
using evidence for release decisions. Run from that reviewed checkout:

```bash
python -B tools/workshop_release_gate.py --matrix
python -B tools/workshop_release_gate.py --admission-json
```

`--matrix` lists requirements and can pass while the release is held. For
automation, use `--admission-json` on its own and require exit 0 plus JSON
`admitted: true`. Exit 1 means held (the report lists open requirements);
exit 2 means invalid or unreadable input, or invalid arguments. Reject missing
or unfamiliar reports and never infer admission from successful test packaging.

This is only the local Workshop ledger. It does not run the extension, obtain
browser/manager permissions, inspect a provider or qualify an installation.
A public package still needs the [full Workshop gate](https://github.com/Herbertofury/MediaForge/issues/98),
the exact tagged hosted run and the sealed-artifact verification in
`tools/workshop_publication.py`. Required browser checks and real Opera GX
acceptance stay separate. Ordinary CI does not upload release artifacts.

[View the current release-line CLI source](https://github.com/Herbertofury/MediaForge/blob/release/mediaforge-0.5.0/tools/workshop_release_gate.py).
