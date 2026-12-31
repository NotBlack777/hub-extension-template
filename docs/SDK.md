# Consuming the Hub SDK (`hub-sdk`)

An extension needs one dependency at compile time:

```kotlin
compileOnly("com.github.NotBlack777.Icy-Companion-App:hub-sdk:v1.6.0")
```

`compileOnly` is required: the classes already exist inside Hub's process and plugins resolve them
from Hub's class loader at runtime. Packaging them into the plugin creates duplicate classes.

The same applies to the Kotlin runtime: Hub already ships it, and `kotlin.*` resolves through Hub's
class loader. A plugin does not need it packaged, and this repository's two sample extensions
exclude it from their runtime classpath — that alone takes a debug APK from ~900 KB to ~30 KB. If
your plugin is built from the templates here, you get the exclusion for free; with your own build
script add:

```kotlin
configurations.matching { it.name.endsWith("RuntimeClasspath") }.configureEach {
    exclude(group = "org.jetbrains.kotlin", module = "kotlin-stdlib")
}
```

The coordinate is `com.github.<owner>:<repo>:<tag>` with the module after the repository name
(`hub-sdk`). The last segment is the **git tag as written**, `v1.0.0` in this repository. JitPack
also tolerates `1.0.0` for a `v1.0.0` tag, but matching the tag exactly is the value that always
resolves.

## The local SDK copy (default in this template)

This template includes `hub-sdk/` (SDK 1.1.0, API level 1) and `settings.gradle.kts` includes
`:hub-sdk`, so the build works without JitPack and without any token. To refresh it from a Hub
checkout, run `python3 scripts/sync-sdk.py /path/to/Icy-Companion-App`.

## Using JitPack instead

If you remove `include(":hub-sdk")` from `settings.gradle.kts`, the plugin falls back to the
coordinate in `gradle.properties`:

```properties
hubSdk=com.github.NotBlack777.Icy-Companion-App:hub-sdk:v1.6.0
```

JitPack fetches the repository anonymously from GitHub. For a private repository it gets a 401 and
the build fails. If the Hub repository is private, use the local `hub-sdk/` copy (the default)
or authorize JitPack with a token in `$HOME/.gradle/gradle.properties` (never commit it):

```properties
authToken=AUTHENTICATION_TOKEN
```

```kotlin
maven {
    url = uri("https://jitpack.io")
    credentials { username = providers.gradleProperty("authToken").get() }
}
```

JitPack builds a tag the first time somebody requests it, so the very first CI run of a new
extension can fail while JitPack is still compiling. Re-run it. Match the tag name exactly
(`v1.6.0` is SDK 1.1.0).

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| `401` from `jitpack.io/...` | Hub repository is private and JitPack is not authorized; use the local `hub-sdk/` copy. |
| `Could not find com.github.…:hub-sdk:v1.6.0` | Tag missing, tag name differs, or JitPack's first build is still running. |
| `Unsupported class file major version` / AGP/SDK errors | Toolchain or `jitpack.yml` not on the tagged commit; retag after fixing. |
| `Duplicate class dev.hub.sdk.…` in a plugin | The SDK was declared with `implementation` instead of `compileOnly`. |

## Author kit (SDK 1.1.0)

- **SDK version:** 1.1.0, API level 1. `HubSdk.VERSION` is compared with a plugin's
  `minHubVersion`, so a plugin that needs `ctx.theme` can set `"minHubVersion": "1.1.0"`.
  Extensions built against API level 1 keep loading unchanged.
- **Start from the template:** this repository is a GitHub template. Tap **Use this template**
  on https://github.com/NotBlack777/hub-extension-template to make your own repository.
- **Check before tagging:** `scripts/check-extension.py` repeats Hub's manifest rules and verifies
  `extension.sig` when you pass the APK and signature.
- **One SDK source:** `hub-sdk/` is the local SDK copy. `scripts/sync-sdk.py` copies the SDK from a
  Hub checkout into `hub-sdk/`, so the build needs no JitPack and no token.
- **Shared release pipeline:** extension repositories can also call
  `NotBlack777/Icy-Companion-App/.github/workflows/extension-release.yml@v1.6.0` with
  `extension: <folder>` and `hub_ref: v1.6.0`.
