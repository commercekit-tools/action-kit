# Contributing

Use Node 26.13.1 and pnpm 12.6.0 for development. Install Corepack with `npm install --global corepack@0.36.0`, enable it, then run `pnpm install --frozen-lockfile`.

```sh
pnpm format
pnpm format:check
pnpm lint
pnpm typecheck
pnpm test
pnpm test:coverage
pnpm build
pnpm pack:check
pnpm scan:public
pnpm audit
pnpm quality
```

Quality is the complete pre-push gate and never publishes, creates tags/releases, contacts GitHub Packages/SAP/Sandbox, or modifies consumers. Tarball tests use temporary installed ESM consumers, compile declarations and remove temporary directories. Keep every package above 95% statements, branches, functions and lines. Review error, credential, URL and mutation safety branches carefully.

Keep all CodeQL sub-actions pinned to the same commit. The dedicated Dependabot group updates them together; preserve this grouping when editing automation dependencies.

Changes to public exports require compatibility/type tests and selected-package changelog notes. Preserve schema v1 semantics and additive compatibility. If changing the canonical schema JSON, regenerate the embedded schema module and verify parity; document a deliberate compatibility decision before any expansion. Update synthetic fixtures and baseline provenance when consumers advance. Never copy a full Action into a harness.

Use synthetic values only: no real secrets, subscriptions, customer names or live SAP calls. Keep generated dist, coverage, tarballs, local auth and IDE files out of commits. Inspect staged files and run `git diff --check` before each commit. Publication is a separate manual owner workflow; no automatic publishing or consumer migration belongs in foundation changes.

Development and package builds use Node 26. The published libraries retain their Node 24 minimum; existing cross-platform tests install and execute the packed libraries on Node 24. Do not introduce Node 26-only runtime APIs in shared packages.
