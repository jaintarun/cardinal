# Repository Guidelines

## Layout and toolchain
- Desktop app lives in `cardinal/` (React UI in `src/`, Tauri/native glue in `src-tauri/`).
- The Cargo workspace excludes `cardinal/`, so `--workspace` commands skip `cardinal/src-tauri`; run cargo there separately.
- Toolchain is pinned in `rust-toolchain.toml`.
- Generated outputs (`target/`, `cardinal/dist/`, vendor bundles) stay out of commits.

## Build, Test, and Development Commands
- CI runs `cargo clippy ... -- -D warnings` (workspace and `cardinal/src-tauri`); fix or explain warnings.
- Frontend (in `cardinal/`): `npm ci`, `npm run tauri dev -- --release --features dev` (desktop shell), `npm run tauri build` (release binaries). CI also runs `format:check`, `typecheck`, `test` and `build`.

## Coding Style & Naming Conventions
- Rust: prefer explicit modules, return `anyhow::Result` from fallible APIs, and use `tracing` for structured logs.
- React: components in `cardinal/src/components` use `PascalCase.tsx`; hooks/utilities export camelCase. Keep Vite and `tsconfig*.json` settings intact.

## Testing Guidelines
- Co-locate unit tests; add crate-level integration tests for cross-cutting behaviors (cross-crate cases go in each crate's `tests/` directory).
- Run `cargo test --workspace` after shared-crate changes. Name tests for the behavior under test and include edge cases (search latency, indexing throughput, icon extraction).
- UI/performance: `npm run build`, then profile in Chrome DevTools/Safari and monitor FPS/memory regressions.

## Commit & Pull Request Guidelines
- Use Conventional Commits (`feat:`, `fix:`, `chore:`) with scopes when helpful (e.g., `feat(fs-icon): cache lookups`); squash WIP commits.
- PRs should list cargo/npm commands run, link issues, include UI screenshots when relevant, and call out risks (indexing throughput, search latency, icon extraction).
- Avoid committing generated or vendor outputs; note any intentional lint allowlists or config deviations in the PR.
