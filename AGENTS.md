# Repository Guidelines

## Project Structure & Module Organization

This repository is currently a blank workspace: no source, tests, assets, package manifest, or Git metadata are present. As the project takes shape, keep application code in a clearly named source directory (such as `src/`), tests in `tests/` or beside their modules, and static assets in `assets/`. Add a README with the purpose and setup steps when the first runnable component lands. Keep generated output and local environment files out of source control.

## Build, Test, and Development Commands

There are no build or development commands defined yet. Do not assume a particular language or toolchain. When adding the first application component, define reproducible install, run, build, and test commands in the project’s manifest or build file, and document them in the README. Verify the relevant commands from a clean checkout before describing them as supported.

## Coding Style & Naming Conventions

Follow the formatter and lint rules selected for the project’s language; add configuration rather than relying on undocumented local defaults. Use consistent indentation within each language, descriptive names, and small modules with focused responsibilities. Match existing naming patterns once established, and avoid committing generated files unless they are required deliverables.

## Testing Guidelines

No test framework or coverage target is configured. Introduce tests alongside the first behavior that needs verification, choose a framework appropriate to the selected stack, and document how to run it. Name test files consistently (for example, `*_test` or `*.spec`) and cover expected behavior plus important edge cases. Run the documented checks before submitting changes.

## Commit & Pull Request Guidelines

No Git history is available here, so no existing commit style can be inferred. Use short, imperative commit subjects (for example, `Add input validation`) until the project adopts a convention. Pull requests should explain the change and its motivation, list verification performed, link related work when applicable, and include screenshots for visible UI changes.

## Security & Configuration

Keep credentials, tokens, and machine-specific settings out of tracked files. Provide safe example configuration with placeholders and document required environment variables without exposing secret values.
