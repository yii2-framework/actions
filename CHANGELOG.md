# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## v2.0.12 Under development

## v2.0.11 December 23, 2026

- fix(actions): harden the `phpbench` and `tally` comparisons against stale results, failed base runs and mismatched variants.
- feat(workflows): install Composer Require Checker as a tool in `composer-require-checker.yml`, so packages need not require it.

## v2.0.10 December 09, 2026

- feat(actions): write base and head tables of the `phpbench` and `tally` results to the job summary of their composite actions.

## v2.0.9 December 09, 2026

- ci(actions): add the reusable `phpbench.yml` and `tally.yml` workflows and composite actions that compare base and head benchmarks.

## v2.0.8 November 23, 2026

- fix(workflows)!: move lint defaults to files, extend Codespell exclusions, and remove `use-shared-config` and tool version inputs from `quality.yml`.

## v2.0.7 November 23, 2026

- feat(workflows)!: use bundled lint configuration by default in the quality workflow; set `use-shared-config: false` to opt out.

## v2.0.6 November 22, 2026

- feat(workflows): add Composer platform requirement options to the assets, ECS and Playwright workflows.

## v2.0.5 November 21, 2026

- ci(actions): add the reusable `assets.yml` and `playwright.yml` workflows and the `node-setup` and `playwright` composite actions.

## v2.0.4 November 21, 2026

- feat(workflows): add `ignore-platform-reqs-php-version` input to add `--ignore-platform-reqs` only for the listed PHP versions.

## v2.0.3 November 19, 2026

- ci(workflows): update PHP version descriptions and defaults to include `8.6`.
- chore: update .gitattributes and .gitignore for improved file handling and exclusions.

## v2.0.2 November 11, 2026

- ci(actions): add the reusable `testo.yml` workflow and the `testo` composite action to run Testo suites with coverage and Codecov uploads.
- ci(actions): add the reusable `scorecard.yml` workflow to run OpenSSF Scorecard in git file mode with SARIF upload and result publishing.

## v2.0.1 October 20, 2026

- ci(actions): add configurable quality and security reusable workflows backed by valid composite quality actions with default noise reduction and clearer check names.
- ci(actions): remove runtime GitHub token permission monitor steps from reusable workflows now that permissions are explicit.
- build(deps): update actions/checkout to v7.0.1 across reusable workflows and composite actions.
- ci(actions): use `$/` self-repository syntax, restore pinned action version comments, apply Dependabot updates and clarify codespell `skip`.

## v2.0.0 June 20, 2026

- ci(actions)!: replace Super-Linter with reusable quality and security workflows.

## v1.0.8 June 01, 2026

- feat: add `multi_status` input to super-linter workflow for GitHub Actions status reporting.

## v1.0.7 March 28, 2026

- fix!: remove `ecs.php` and `rector.php` files; update default for `download-config` in `ecs.yml`.

## v1.0.6 March 18, 2026

- ci(actions): enable `opcache.enable_cli=1` when `coverage-driver=none` and migrate PHPUnit test results uploads to `codecov/codecov-action@v5`.

## v1.0.5 February 28, 2026

- fix(codeception): update test output path to match actual output directory.

## v1.0.4 February 02, 2026

- fix(Codecov): correct parameter name from `file` to `files`.

## v1.0.3 January 20, 2026

- fix(ecs): add `PhpdocTypesOrderFixer` configuration and update method order in `ECS` configuration.
- feat(ecs): add `OrderedTypesFixer` configuration to enhance class type ordering in `ECS` configuration.
- feat(ci): add `PHP 8.5` support in GitHub workflows.

## v1.0.2 January 03, 2026

- chore(repository): remove outdated community guidelines and templates.
- feat(ecs): add `ECS` configuration file and update workflow to download it.
- feat(rector): add initial configuration with `PHP 8.1` support.

## v1.0.1 October 08, 2025

- fix(codeception): remove unnecessary action permissions monitoring step in `codeception.yml`.

## v1.0.0 October 06, 2025

- feat: initial release
