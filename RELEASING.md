# Releasing the SchemaLock Zed extension

The extension versions independently of `schemalock/schemalock`. `.app-version` and the
`APP_VERSION` const in `src/lib.rs` pin which app tag the extension downloads;
they must always match.

## Bumping the pinned app version

1. Confirm the target app tag's GitHub release carries all five assets:
   ```bash
   gh release view <tag> --repo schemalock/schemalock \
     --json assets -q '.assets[].name'
   ```
   Expect `schemalock-darwin-arm64`, `-darwin-x64`, `-linux-arm64`,
   `-linux-x64`, and `-win32-x64.exe`. If the release or an asset is missing,
   cut the app release first (`app/.github/workflows/release.yml` builds and
   publishes them on an app tag push).
2. Update `.app-version` and `const APP_VERSION` in `src/lib.rs` to the new tag.
3. Bump `version` in both `extension.toml` and `Cargo.toml`.
4. `cargo build --release --target wasm32-wasip2` to confirm it still compiles
   (Zed builds extensions for `wasm32-wasip2`).
5. Branch + merge (never commit directly to the default branch) + tag the
   extension at the new version.

> Schema/protocol changes in `schemalock/schemalock` are contract-breaking. Ship the app
> bump and the extension bump in lockstep so `.app-version` always points at a
> compatible app.

## Publishing to the Zed registry

1. Push this repo to its public GitHub home (`schemalock/zed`).
2. Fork [`zed-industries/extensions`](https://github.com/zed-industries/extensions).
3. Add this repo as a git submodule under `extensions/schemalock-lsp` and add a
   `schemalock-lsp` entry to `extensions.toml` pointing at the submodule path +
   version.
4. Open a PR. The **first** merged PR reserves the extension id `schemalock-lsp`.
5. Marketplace versions are immutable — every shipped change needs a new
   `extension.toml` version bump.
