# Contributing

Contributions should preserve the established IRTG workflow by default and keep alternate container choices configurable through pipeline parameters. Before changing behavior, describe the affected workflow stages, container/runtime assumptions, and any site-specific paths.

## Before opening a pull request

- Keep study data, credentials, licenses, and private site paths out of the repository. Use synthetic or public fixtures for examples.
- Update the README or the relevant page in `docs/` when command-line behavior, parameters, outputs, or deployment requirements change. Keep container versions and tested status explicit.
- Run the applicable formatting and lint checks from the repository root, and report any check that could not be run.
- For workflow changes, include the exact Nextflow command and execution environment used for validation. Clearly identify untested branches and required external resources.

## Pull requests

Open a pull request against `dev`. Summarize the user-visible change, list affected modules and configuration parameters, describe validation performed, and note limitations. Do not include patient identifiers or input images in commits, logs, screenshots, or examples.
