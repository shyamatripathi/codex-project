# Repository Guidelines

## Project Structure

This repository is currently a blank starting point: it has no source, tests, or assets yet. Keep future application code, tests, and static assets in clearly named directories (for example, `src/`, `tests/`, and `assets/`) and update this guide when the structure is established.

## Build, Test, and Development

No build system or development commands are configured yet. When adding a toolchain, document the exact setup and commands here and in the README. Run the relevant build, test, and lint checks before submitting changes.

## Style and Naming

Follow the conventions of the language and formatter adopted by the project. Use descriptive, consistent file names and keep modules focused. Add formatter or linter configuration alongside the code that introduces it.

## Testing

There is no test framework or test suite yet. Add tests with new behavior, use the framework’s conventional test naming (such as `*_test` or `*.spec.*`), and document how to run them. Do not claim coverage requirements until the project defines them.

## Commits and Pull Requests

There is no commit history from which to infer a message convention. Use short, imperative commit subjects that describe one change (for example, `Add project documentation`). Pull requests should explain the change, note relevant validation, and link related issues; include screenshots when they clarify a user-facing change.

## Configuration and Secrets

Do not commit credentials, tokens, or machine-specific configuration. Provide safe example configuration with placeholder values if the project later requires environment variables.
