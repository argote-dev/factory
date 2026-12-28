# Contributing

Thank you for considering a contribution to Factory.

## Before opening a change

- Search existing issues and pull requests to avoid duplicate work.
- Open an issue before making a substantial API or architecture change.
- Keep changes focused and include tests for behavior changes.
- Write all repository contributions in English, including documentation, code
  comments, test descriptions, and commit messages, even when discussing work
  in another language.
- Do not include generated build output, local configuration, credentials, or
  editor files.

## Workflow

Factory follows [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow):

- `main` is always releasable. Every change starts from an up-to-date `main`
  in a short-lived branch, covers one concern, and returns through a pull
  request.
- There are no `develop`, `release/*`, or long-lived candidate branches. A
  release is a commit on `main` plus the package tags described in the
  [publishing guide](docs/publishing.md).
- Delete the branch once its pull request is merged.

### Issues

Every change starts from an issue. Open one, or pick an existing one, before
creating a branch. Describe the problem, the proposed change, and its
acceptance criteria. Label the issue by the kind of change:

| Change | Label |
| --- | --- |
| Bug fix (`fix`) | `bug` |
| Feature, performance, refactor, or maintenance (`feat`, `perf`, `refactor`, `chore`, `ci`, `test`) | `enhancement` |
| Documentation (`docs`) | `documentation` |
| Dependency update | `dependencies` |

Add `ready-for-agent` once the issue is fully specified. The pull request must
link its issue with `Closes #<issue>`. Dependabot pull requests are the only
exception.

### Branch names

Name branches `<type>/<issue>-<short-description>`:

- `type` is the Conventional Commits type of the change: `feat`, `fix`,
  `docs`, `chore`, `refactor`, `test`, `ci`, or `perf`.
- `issue` is the number of the issue the branch resolves.
- `short-description` is two to five English words in kebab-case.

Examples: `feat/49-observed-graph-diagnostics`, `fix/62-scope-dispose-order`,
`docs/79-branch-naming`. Branches created by Dependabot keep their
generated `dependabot/*` names.

## Development setup

Factory is a small monorepo containing the Flutter adapter, a standalone Dart
core, an optional generator, and a Flutter example.

```sh
flutter pub get
(cd packages/factory_core && dart pub get)
(cd packages/factory_generator && dart pub get)
(cd example && flutter pub get)
```

Use an SDK version supported by [the compatibility matrix](docs/support.md).

## Validation

Run the checks relevant to your change. Before opening a pull request, the full
suite should pass:

```sh
(cd packages/factory_core && dart test && dart analyze)
(cd packages/factory_generator && dart test && dart analyze)
flutter test
flutter analyze lib test
(cd example && dart run build_runner build)
git diff --exit-code -- example/lib/composition/registry.factory.dart
(cd example && flutter test && flutter analyze)
./tool/verify_consumers.sh
```

Run `dart format .` for changed Dart files. Generated files must be committed
and must match the generator output.

Maintainers should follow the [pub.dev publishing guide](docs/publishing.md)
for release order, tag conventions, and GitHub OIDC configuration.

## Documentation

Keep documentation focused on using, contributing to, and maintaining Factory.
Update existing guides with behavior changes. Keep proposals, specifications,
research notes, review transcripts, and generated verification or profiling
artifacts out of the repository; use issues, pull requests, or CI artifacts.

## Pull requests

In the pull request description, explain the problem, the chosen approach, and
how the change was verified. Link the issue with `Closes #<issue>`. Write the
title in English using the Conventional Commits format, for example
`docs: define branch naming convention`. By submitting a contribution, you
agree that it may be distributed under the project's license.
