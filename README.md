# ktc-dokka

A local plugin for **Kotlin Toolchain 0.14.1 and 0.15.0** that generates JVM, Android and Kotlin Multiplatform API documentation and Javadoc archives with
[Dokka 2.3.1](https://github.com/Kotlin/dokka/releases/tag/v2.3.1).
It runs the standalone Dokka CLI and symbol analysis engine in an isolated JVM.

```sh
./kotlin do dokkaHtml -m example
```

Open `build/tasks/_example_dokkaHtml@dokka/html/index.html`. The command prints the full path.
It also leaves `dokka.json` beside the `html/` directory for inspecting the engine configuration.
Documentation is an explicit command and is not generated during an ordinary build or check.

## Build a Javadoc archive

```sh
./kotlin do dokkaJar -m example
```

This command first generates HTML through `dokkaHtml`, then packages the complete site,
including styles, scripts and other assets, into
`build/tasks/_example_dokkaJar@dokka/example-javadoc.jar`. It works for JVM and KMP modules;
the archive contains Dokka's Kotlin HTML format, with KMP source-set selectors where applicable.
The name `javadoc` is the Maven documentation classifier; it does not require Java-style output.

Entries have sorted relative paths and fixed timestamps. Identical HTML produces identical
archives regardless of file modification times and the machine's timezone. Regeneration replaces
the archive, removing deleted pages. A failed HTML task fails `dokkaJar` as well. Missing
`index.html` and symbolic links in the input site are rejected.

### Maven publication integration

**The archive is not automatically attached to `kotlin publish` or `kotlin package`.**
Kotlin Toolchain 0.15.0 has no public plugin hook for publication artifacts and still generates
its own empty javadoc JAR. Running `dokkaJar` before `publish` does not replace that placeholder.
This plugin generates documentation artifacts; it does not sign, upload or modify Maven bundles.

A separate publication integration must attach this archive with classifier `javadoc` before
signing and checksum generation. If a release process replaces the placeholder in a staged
bundle, it must also regenerate the affected signatures and checksums before uploading.
See [KTC's publication documentation](https://github.com/JetBrains/kotlin-toolchain/blob/v0.15.0/docs/src/user-guide/publishing.md)
and [plugin API limitations](https://github.com/JetBrains/kotlin-toolchain/blob/v0.15.0/docs/src/user-guide/plugins/overview.md).

## Install in another project

Use `ktc-plugins` 0.4.0 or later to read the tested toolchain versions.

From your consumer project, use the [ktc-plugins installer](https://github.com/Heapy/ktc-plugins):

```sh
./ktc-plugins add Heapy/ktc-dokka --tag v0.7.0 --enable-in library
```

Replace `library` with your consumer module path. The root [`ktc-plugin.yaml`](ktc-plugin.yaml)
declares selector `dokka`, module `plugins/dokka`, and `LICENSE`; the installer registers
and enables the plugin automatically. Commit the generated manifest, lockfile, and vendored
sources. The lockfile pins the resolved commit. Use `--branch main` for development snapshots
or `--commit <full-40-character-SHA>` for a specific revision. Templates are copied separately.

For manual installation:

Copy `plugins/dokka/` into your project's `plugins/dokka/`, preserving this repository's `LICENSE`.
The plugin contains its own literal dependency pins and needs no local helper module or version catalog.

```yaml
# project.yaml
modules:
  - library
  - plugins/dokka
plugins:
  - //plugins/dokka
```

```yaml
# library/module.yaml
product: jvm/lib
plugins:
  dokka: enabled
```

The root `ktc-plugin.yaml` exposes selector `dokka` for compatible local-plugin installers.
The optional `templates/dokka.module-template.yaml` can be copied separately to enable the plugin
from a shared template. Registration still belongs in `project.yaml`.

## Configuration

```yaml
plugins:
  dokka:
    enabled: true
    jdkVersion: 17
    documentedVisibilities: [public, protected]
    reportUndocumented: true
    failOnWarning: true
    skipDeprecated: false
    suppressInheritedMembers: false
    suppressAnnotatedWith: [com.example.InternalApi]
    offlineMode: true
    includes: [./Module.md]
```

`jdkVersion` selects the version of Java API documentation used for links; it does not change
the build JDK. It defaults to 17. Visibility defaults to `[public]`; supported values are `public`,
`protected`, `internal`, `private`, and `package`. Boolean settings default to `false` except
`offlineMode`, which defaults to `true`. Includes default to an empty list and accept Markdown
module/package descriptions in [Dokka's include format](https://kotlinlang.org/docs/dokka-module-and-package-docs.html).

`suppressAnnotatedWith` defaults to an empty list. Supply fully qualified annotation names to
exclude annotated declarations from documentation in every source set, including shared KMP
and platform-specific API. For example, `com.example.InternalApi` hides declarations marked
with that annotation even when they are public. Suppressed declarations do not contribute
undocumented-API warnings. This only changes documentation; it does not change compiled API.

Offline mode prevents Dokka from downloading external documentation package lists, so links to
external APIs may be unavailable. Dependency resolution still needs a populated cache or network.
Use `offlineMode: false` when generating published documentation with external links.

The plugin invokes the consumer's pinned wrapper in `<outer-build>/dokka-model-build/`, separate from outer task state.
For JVM it uses the completed compiler task's source roots and full compile classpath,
including local module outputs and compile-only dependencies. For KMP it compiles shared
metadata and reads Kotlin's project-structure descriptor, retaining common, shared/alias
and leaf source sets and their `dependsOn` relationships. Common analysis receives KLib
metadata; JVM analysis receives class directories/JARs. The consumer selects the Kotlin
compiler version through its normal settings.
Wasm JS and Wasm WASI leaf source sets use their respective Dokka analysis platforms;
sources shared between both use common analysis.
Metadata-compiled common and shared source sets retain generated source directories from
compiler inputs, including plugin outputs outside `src` / `src@...`. Those roots remain
owned by their metadata source set when platform-specific sources are also compiled.

KMP consumers need `settings.publishing.group`, `version`, and `enabled: true` so KTC
provides its metadata assembly task. Documentation only assembles metadata; it does not
sign, upload or publish artifacts. Platform-specific source directories are compiled when
present, so their SDK and host requirements apply. Empty leaf source sets inherit shared
metadata without requiring foreign-platform compilation. Current discovery supports the
KTC default KMP `src` / `src@...` layout, including aliases represented in publication metadata.

Android uses `compileAndroidRelease` and JVM analysis with the actual Android compilation
classpath, including the SDK's `android.jar` and local Android dependency outputs. Install
the SDK required by the consumer when documenting Android-specific sources. Shared aliases
such as `jvmAndAndroid` remain separate source sets; they are not renamed to JVM or removed.
The adapter uses leaf compilation inputs for fragments where KTC deliberately skips KLib
metadata compilation, including projects targeting only JVM and Android. Android-only
libraries are also supported. The consumer project and its sources are never rewritten.

Each invocation refreshes the model through KTC's own incremental compilation and rebuilds
HTML. Local dependency/source changes therefore invalidate documentation. Old HTML is
removed before regeneration. `ERROR CLASS` or `Symbol not found for` in generated HTML
fails the task independently of `failOnWarning`; broken signatures cannot count as success.
`timeoutSeconds` defaults to 900 for each nested KTC command and the Dokka process.

## Supported scope and versions

- One HTML site and an optional Javadoc archive per main module, with common/shared/platform selectors for KMP. Kotlin KDoc and Java Javadoc are handled by Dokka.
- Tested with a Kotlin `jvm/lib` consumer, Kotlin 2.5.0, and JVM release 17 on Toolchain 0.15.0.
- Dokka CLI, base, and **analysis-kotlin-symbols 2.3.1**, with the upstream CLI's HTML dependencies
  (`kotlinx-html-jvm 0.9.1`, `freemarker 2.3.35`). Analysis uses K2; Dokka 2.3 removes the K1 engine.
- No aggregated multi-module site, cross-site navigation, custom Dokka plugins,
  or publication/deployment command. Native SDK/cinterop documentation is not covered by the maintained tests.
- On both supported KTC versions, the public plugin model exposes only JVM sources, and its compile-scope classpath
  omits local compilation outputs. This adapter reads versioned compiler input state and the
  publication source-set descriptor after successful KTC tasks. It checks the output layout and
  project structure format. The tested versions in `ktc-plugin.yaml` are advisory. Incremental state is located
  using KTC's exact truncated-prefix/full-key-hash filename format, including long module names.
- [Dokkatoo](https://github.com/adamko-dev/dokkatoo) is a Gradle integration. This repository uses
  Dokka directly so consumers need only the Kotlin Toolchain.

Local plugins are source modules in this Toolchain release; there is no Maven plugin publication.
The Toolchain wrapper is pinned independently from Dokka's engine version.

## Verify and maintain

```sh
./kotlin build
./kotlin check
kotlinr scripts/integration.main.kts
```

Integration installs the plugin into temporary consumers, generates actual HTML and Javadoc archives,
checks the class and KDoc content and default visibility, then adds undocumented API and verifies
that `reportUndocumented` plus `failOnWarning` fails the command. A KMP regression uses two
local modules, common KLib dependencies, JVM/JS/Wasm/host-Native `expect`/`actual`, a shared
alias source set, and a dependency change followed by regeneration. It rejects unresolved
type markers and checks platform selectors. Archive checks compare every packaged file with
the HTML site and exercise inferred task dependencies and generation failures. Unit tests
verify reproducibility across timestamps/timezones and removal of stale pages.
A generated-source fixture checks common and shared metadata API without handwritten sources,
then adds JVM sources and verifies that generated roots retain exactly one source-set owner.
CI runs it on Linux and macOS.
Android regressions cover mixed JVM/Android/JS, JVM/Android-only and Android-only libraries,
shared Java APIs, `android.content.Context`, local Android dependency types and long module
names. The mixed fixture is narrowed in place to verify that stale metadata state is not reused.
Keep all Dokka artifacts at the same version and run integration after engine updates.

A Wasm JS/WASI fixture checks separate analysis platforms, shared API, resolved KDoc links,
and annotation filtering in every source set. It generates unfiltered documentation first,
then enables filtering with strict undocumented-API checks and verifies the complete archive
contains the updated site without stale excluded declarations.

Dokka 2.3 enables the revised KDoc link resolution rules and improves unresolved-link diagnostics.
When upgrading a consumer that uses `failOnWarning`, review any new diagnostics from its KDoc.
The engine also brings Java Markdown doc comments and `@snippet` support, plus fixes for
nested typealiases, KLib links, `reified` signatures and inherited accessor documentation.

Upstream references: [Dokka CLI configuration and artifact list](https://kotlinlang.org/docs/dokka-cli.html),
[Toolchain's upstream Dokka integration](https://github.com/JetBrains/kotlin-toolchain/tree/v0.15.0/build-sources/dokka).
The incremental-state filename adapter follows
[KTC's Apache-2.0 IncrementalCache implementation](https://github.com/JetBrains/kotlin-toolchain/blob/v0.15.0/sources/libraries/incremental-cache/src/org/jetbrains/amper/incrementalcache/IncrementalCache.kt).

Licensed under [Apache-2.0](LICENSE).

## Real-project validation: Kotgent

On 2026-10-05 this plugin was copied into a detached Kotgent worktree at
`ac1f35a21af210c0579b3536f326da96dace0ebb`, registered in `project.yaml`, and enabled on its
existing `build-info` and `sqldelight-gen` modules. Both consumers are real
`jvm/amper-plugin` modules, using their existing sources, dependencies, and Kotlin 2.4.20
settings. The run used Toolchain 0.13.0 and Dokka 2.2.0 on macOS ARM64.

The recorded invocation was:

```sh
kotgent mutex run kotlin-build --session <session-id> -- \
  ./kotlin do dokkaHtml -m build-info -m sqldelight-gen
```

Use the current Kotgent session ID when repeating it.
Every invocation held the shared `kotlin-build` mutex and released it before the next probe.

- Generated 15 HTML pages for `build-info` and 23 for `sqldelight-gen`, under
  `build/tasks/_build-info_dokkaHtml@dokka/html/index.html` and
  `build/tasks/_sqldelight-gen_dokkaHtml@dokka/html/index.html`.
- Verified real declarations including `kotlinStringLiteral`, `generatedBuildInfoSource`,
  `SqlDelightEnvironment`, and `generateSqlDelightFiles`; existing KDoc rendered and the
  internal `writeBuildInfo` function was excluded by default.
- Checked 92 and 176 local navigation links respectively, with no missing target files.
- Repeating generation left every HTML hash unchanged. Temporarily making the real
  `kotlinStringLiteral` function internal removed its page, and an edit to existing KDoc
  appeared in regenerated HTML. Another repeat kept that removed page absent. Restoring
  the source brought the public API page back.
- Enabling `reportUndocumented` and `failOnWarning` on `build-info` produced eight warnings
  for its existing public functions and failed with exit code 1. Restoring defaults returned
  to successful generation. All temporary source and strict-setting edits were restored.

No plugin implementation changes were needed. The worktree retains the installed plugin,
consumer configuration, generated sites, and `trial-evidence/` containing command logs,
`validate.py`, HTML hashes, and `result.json`. The local trial lives at
`ktc-plugin-trials/2026-10-05/kotgent-dokka`; these maintainer-local artifacts are not
part of this repository.

The initial sandboxed run failed before Dokka during Toolchain plugin schema setup because
macOS `sysctl` was unavailable; the authorized run outside the sandbox passed. Toolchain's
Zulu JRE 25.0.2 also emitted upstream `sun.misc.Unsafe` deprecation notices from Dokka's
analysis engine. Normal generation reported no unresolved-reference or Dokka error diagnostics.
This validates JVM documentation; Kotgent's Native application modules remain outside this
adapter's supported scope. External documentation links were not validated in offline mode.

## Running verification scripts

The `.main.kts` scripts require JDK 25 and Kotlin 2.4.21+ (`kotlinr` on `PATH`).
Run them with `kotlinr scripts/<name>.main.kts` from the repository root.
The Kotlin Toolchain `./kotlin` command is a separate executable. CI installs the script runner
through [Heapy/setup-main-kts](https://github.com/Heapy/setup-main-kts), pinned to v1.0.1's
commit SHA. The action caches the compiler, Maven dependencies, and compiled scripts between
eligible CI runs. The first script run compiles the script and resolves any pinned Maven
dependencies; later runs reuse the script cache.

## KMP validation: kotaml

The KMP adapter was verified on kotaml and kotaml-json with 17 leaf targets and nine
shared source sets per module. It generates 280 and 15 HTML pages, resolves the local
`YamlNode` extension receiver, and preserves JVM-only API separately from common API.
Both generated sites are checked for unresolved type placeholders. The previous JVM-only
adapter's local-dependency failure is covered by the maintained integration fixture.

### Shared compilation in CI

Nested compiler builds share one workspace per outer Toolchain build directory.
Unchanged dependency compilations are reused across modules; every request still runs
KTC's incremental checks so changed sources and dependencies are rebuilt. Separate outer
build directories (including `--build-dir`) remain isolated. Concurrent compiler requests
use KTC 0.15.0's per-task file locks, separate from outer Dokka task locks.
For large module families, run documentation modules serially within each CI shard to
bound compiler/Dokka memory, and use separate checkouts/build directories across shards.
The cache is local build output, not a portable cache to share across projects.
