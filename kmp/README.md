# KMP CI + Coverage Gate

A reusable CI pipeline for **Kotlin Multiplatform** (KMP) pull requests. It
builds the Android and desktop/JVM targets, runs the shared `commonTest` suite,
static analysis and architecture checks, and enforces an **aggregated Kover
coverage gate** (90% by default). Anything below the threshold fails the PR; the
coverage result is written to the GitHub Step Summary and posted as a PR comment.

The iOS targets need a macOS runner, so they live in a **separate, optional**
workflow ([`kmp-ios.yml`](#optional-ios-workflow)) meant to run on a schedule or
on demand rather than on every PR.

---

## Table of contents

- [Why a new workflow instead of reusing the Android gate](#why-a-new-workflow-instead-of-reusing-the-android-gate)
- [What the pipeline does](#what-the-pipeline-does)
- [Consuming `kmp-ci.yml`](#consuming-kmp-ciyml)
- [Optional iOS workflow](#optional-ios-workflow)
- [What the consumer project must have](#what-the-consumer-project-must-have)
- [Default Kover exclusions](#default-kover-exclusions)
- [Docs-only pull requests](#docs-only-pull-requests)

---

## Why a new workflow instead of reusing the Android gate

**Decision: create a new `kmp-ci.yml` rather than reuse `android-pr-gate.yml`.**

The Android PR gate measures coverage with **JaCoCo** and feeds the XML into an
Android-specific **Python quality gate** (`python -m quality_gate`) that also
enforces single-module layering and comment rules. That pipeline is tied to a
single Android variant (`assembleDebug` / `testDebugUnitTest` / `jacocoTestReport`)
and to the JaCoCo report layout.

A KMP project is multi-target by nature: the same `commonMain` is compiled for
Android, JVM/desktop and iOS. JaCoCo only sees the JVM/Android side, so it cannot
express whole-project coverage. **Kover** is the KMP-native tool — it aggregates
every measurable target into one report and ships its own `koverVerify` gate.
KMP also needs steps the Android gate does not run (desktop build, **Konsist**
architecture tests, a macOS iOS job). Reusing the Android workflow would mean
bending it far out of shape, so a purpose-built KMP workflow is cleaner and
honest about what it measures.

---

## What the pipeline does

`kmp-ci.yml` runs one job on **ubuntu-latest** (`timeout-minutes: 20`), as a pipeline
from the cheapest step to the most expensive:

| # | Step | Command | Fails the PR when… |
|---|------|---------|--------------------|
| 1 | Checkout (full history) | `actions/checkout` | — |
| 2 | Secrets scan | gitleaks on the PR commits (push: `before..HEAD`; new branch: full history) | a secret is found |
| 3 | Detect code changes | in-job git diff | — (decides docs-only skip) |
| 4 | Gradle gate (`mode: full`) | one `./gradlew --continue` call: `detekt ktlintCheck lintDebug`, `jvmTest testDebugUnitTest konsistTest`, `assembleDebug :desktopApp:assemble`, `koverXmlReport koverHtmlReport koverVerify` | lint, tests, architecture rule, build or coverage < minimum fails |
| 4 | Android build (`mode: deploy`) | `./gradlew assembleDebug` | compilation fails |
| 5 | Summary + PR comment | Step Summary + `gh pr comment` | — |
| 6 | Kover HTML artifact | `actions/upload-artifact` | — |
| 7 | Roborazzi diff artifact (only on failure) | `actions/upload-artifact` | — |

The single Gradle call pays the project configuration once; `--continue` reports every
failure instead of stopping at the first one. `commonTest` runs as part of the
JVM/desktop and Android unit test tasks. The Gradle cache is written by pushes to
`main` and `release/**`; PRs only read it.

When the job fails, the `roborazzi-diff` artifact is uploaded with everything
under `**/build/outputs/roborazzi/**` (the `*_actual.png` and `*_compare.png`
images of a screenshot verify diff). To download it, open the failed run in the
repository's **Actions** tab and use the **Artifacts** section at the bottom of
the run summary. It is kept for 7 days; projects without Roborazzi produce no
files and no artifact.

---

## Consuming `kmp-ci.yml`

Add a caller workflow to your project at `.github/workflows/pr-ci.yml`:

```yaml
name: PR CI
on:
  pull_request:
permissions:
  contents: read
  pull-requests: write
jobs:
  ci:
    uses: matheusbrum11/actions-workflows/.github/workflows/kmp-ci.yml@v1
    with:
      java-version: "21"
      coverage-min: 90
      working-directory: "."
```

### Inputs

| Input | Meaning | Default |
|-------|---------|---------|
| `java-version` | JDK version for setup-java | `"21"` |
| `coverage-min` | Minimum aggregated coverage percentage | `90` |
| `working-directory` | Directory that holds the Gradle build | `"."` |
| `mode` | `full` (PR gate) or `deploy` (push to `main`/`release/**`: only `assembleDebug`, no lint/tests/coverage) | `"full"` |
| `configuration-cache` | Adds `--configuration-cache` to the `full` Gradle call. Enable only after testing that the project supports it | `false` |
| `timeout-minutes` | Job timeout. Raise it only when the `full` gate of the project no longer fits (VanB app: 35, screenshot tests) | `20` |

Ao contrário do Ktor, o KMP não tem passo de migrations. O gitleaks (`8.30.1`, só os
commits do PR, saída `--redact`, `.gitleaks.toml` opcional na raiz) é um passo do job
`kmp-ci` e roda sempre. Desde a v1.3.0 o job `secrets` não existe mais: o check
obrigatório `<job do consumidor> / secrets` deve ser trocado por
`<job do consumidor> / kmp-ci`. Veja a seção "Jobs de segurança" em [`../ktor-api/README.md`](../ktor-api/README.md#jobs-de-segurança-e-migrations-v120)
para allowlist. Triggers recomendados:

```yaml
on:
  pull_request:
  push:
    branches: [main, "release/**"]
jobs:
  ci:
    uses: matheusbrum11/actions-workflows/.github/workflows/kmp-ci.yml@v1.2.0
    with:
      mode: ${{ github.event_name == 'pull_request' && 'full' || 'deploy' }}
```

The gate uses the built-in `GITHUB_TOKEN` (the caller grants
`pull-requests: write`) to post the coverage comment. No other secrets are
required.

> **Pinning:** `@v1` tracks the first stable major. Pin to a specific tag for
> fully reproducible CI.

---

## Optional iOS workflow

`kmp-ios.yml` builds and tests the iOS targets on **macOS**. macOS runners cost
roughly **10x** a Linux runner, so it runs **only by manual dispatch** — no
schedule, not on PRs. Dispatch it before each release (GitHub: **Actions → iOS →
Run workflow**, or `gh workflow run ios.yml --ref release/x.y.z`). The job
carries an `if: github.event_name == 'workflow_dispatch'` guard, so if a consumer
wires it to `schedule`, `push` or `pull_request` by mistake, it is skipped.

```yaml
name: iOS
on:
  workflow_dispatch:
permissions:
  contents: read
jobs:
  ios:
    uses: matheusbrum11/actions-workflows/.github/workflows/kmp-ios.yml@v1
    with:
      java-version: "21"
      working-directory: "."
```

It runs `compileKotlinIosSimulatorArm64` and `iosSimulatorArm64Test`. There is no
coverage gate here (see below).

---

## What the consumer project must have

1. **A Gradle wrapper** (`./gradlew`) and the tasks the workflows call:
   `assembleDebug`, `lintDebug`, `detekt`, `ktlintCheck`, `desktopTest`,
   `testDebugUnitTest`, `konsistTest`, `desktopJar`, the Kover tasks
   (`koverXmlReport`, `koverHtmlReport`, `koverVerify`) and, for iOS,
   `compileKotlinIosSimulatorArm64` / `iosSimulatorArm64Test`.
2. **The Kover Gradle plugin** applied (referenced by its standard plugin id;
   **the version is pinned by the consumer project**). Configure the aggregated
   report and a `koverVerify` rule. The rule should read the minimum from the
   `kover.coverageThreshold` Gradle property so the workflow's `coverage-min`
   input drives the gate:

   ```kotlin
   // build.gradle.kts
   kover {
       reports {
           verify {
               rule {
                   minBound(
                       (project.findProperty("kover.coverageThreshold") as String?)
                           ?.toInt() ?: 90
                   )
               }
           }
       }
   }
   ```

3. A **Konsist** test source set exposing a `konsistTest` task.
4. **Full git history in CI** (`fetch-depth: 0`) so the docs-only detection can
   diff against the PR base ref. The reusable workflow sets this for you.

---

## Default Kover exclusions

Kover measures only code that is meaningful to test. Exclude the following from
the aggregated report so the percentage reflects real logic, not scaffolding or
generated code:

- **Application entry-point modules** — `androidApp`, `desktopApp`, `iosApp`.
- **Generated code** — Room-generated classes, the `Res` / resource accessors,
  and `BuildConfig`.
- **Koin modules** — DI wiring (`*Module` / `di` packages).
- **Compose UI** — `@Composable` functions and `@Preview` previews.

A matching Kover configuration in the consumer project:

```kotlin
kover {
    currentProject {
        sources {
            excludedSourceSets.addAll("androidApp", "desktopApp", "iosApp")
        }
    }
    reports {
        filters {
            excludes {
                classes(
                    "*.BuildConfig",
                    "*.Res", "*.Res\$*",          // generated resources
                    "*_Impl",                      // Room-generated
                    "*.di.*", "*Module",           // Koin modules
                )
                annotatedBy(
                    "androidx.compose.runtime.Composable",
                    "androidx.compose.ui.tooling.preview.Preview",
                )
            }
        }
    }
}
```

> **iosMain is not measured.** Kover instruments the JVM/Android bytecode; it
> cannot measure Kotlin/Native output, so `iosMain` coverage never appears in the
> aggregated report. iOS code is exercised by the optional `kmp-ios.yml` tests
> instead.

---

## Docs-only pull requests

Instead of `paths-ignore` (which would make the required check never report on a
docs-only PR), the workflow detects docs-only changes **inside the job**: it
diffs the PR against its base ref and, when every changed file matches `*.md`,
`docs/**` or `.claude/**`, it **skips the Gradle steps and still succeeds**. Any
non-docs file in the diff runs the full pipeline.
