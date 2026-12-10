# Contributing

New tweaks are easy to add and easy to get wrong. The undo path is what makes a tweak acceptable.

## Adding a tweak

1. Define it in `src/Tweaks/<group>.json`: hive, path, value, type, reboot flag, side effects.
2. Add the capture descriptor so the undo point can restore the previous value — tweaks without capture are rejected.
3. Test apply → restore → apply on a VM of the target build.
4. Add a line to the README impact table if the tweak has side effects (most do).

## Code

1. Branch from `main`.
2. `dotnet build Optimizer.csproj -c Release` clean.
3. One topic per PR. Profile schema changes need a version bump and a migration note.

## Non-negotiables

* Undo point before any write, including CLI calls.
* Restore keeps keys changed after the point unless `--force`.
* Tweak metadata names side effects, even uncomfortable ones.
* No tweak that only exists for benchmarks and cannot be explained in one sentence.

## Commits

`tweak: …` · `undo: …` · `profile: …` · `telemetry: …` · `ui: …` · `build: …`

## Licence

GPL-3.0.
