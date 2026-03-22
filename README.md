# renovatebot/renovate#42046

## Current behavior

When Renovate updates a Rust dependency in `Cargo.toml` (e.g. bumping `anyhow` from `1.0.90` to a newer version), it regenerates `Cargo.lock` but does **not** update `MODULE.bazel.lock`.

This causes the Bazel build to fail with:

```
MODULE.bazel.lock is no longer up-to-date because an input to the extension
'@@rules_rust+//crate_universe:extensions.bzl%crate' changed: file info or
contents of @@//Cargo.lock changed.
Please run `bazel mod deps --lockfile_mode=update` to update your lockfile.
```

## Expected behavior

Renovate should run `bazel mod deps --lockfile_mode=update` (or equivalent) after updating Rust dependencies so that `MODULE.bazel.lock` stays in sync and the Bazel build continues to work.

## Link to the Renovate issue or Discussion

https://github.com/renovatebot/renovate/discussions/42046
