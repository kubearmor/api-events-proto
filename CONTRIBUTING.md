# Contributing to api-events-proto

Thank you for your interest in contributing to `api-events-proto`!

## Code of Conduct

All contributors are expected to abide by the [Code of Conduct](./CODE_OF_CONDUCT.md).

## Developer Certificate of Origin (DCO)

All commits must be signed off to certify that you have the right to submit the contribution under the project's license:

```bash
git commit -s -m "feat(proto): add new field to APIEvent"
```

This adds a `Signed-off-by: Your Name <your.email@example.com>` trailer to your commit message. Pull requests without valid DCO sign-offs will fail CI.

## Making Changes to Protobufs

1. Edit the relevant `.proto` file (`api_events.proto` or `api_events_metrics.proto`).
   - Preserve wire compatibility: never reuse or change field numbers of existing fields. Use `reserved` or `[deprecated = true]` when retiring fields.
   - Include the Apache-2.0 SPDX header at the top of any new `.proto` file.
2. Regenerate language bindings:
   ```bash
   make all
   ```
3. Verify the generated Go and Python code:
   ```bash
   make verify
   ```
4. Commit both the `.proto` changes and the regenerated files in `golang/` and `python/`.

## Pull Request Conventions

- Use Conventional Commit formatting for PR titles: `<type>(<scope>): <subject>` (e.g., `feat(proto): add TLS metadata fields`, `chore(ci): update codespell workflow`).
- Keep PRs focused and fill out the pull request template.
- Ensure all CI checks (DCO, spell check, license header check, and protobuf/Go verification) pass before requesting review.
