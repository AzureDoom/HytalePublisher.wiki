# Configuration

Add a `hytalePublisher` block to your `build.gradle` file.

```groovy
hytalePublisher {
    // Optional global release metadata
    version       = project.version

    releaseType   = "release"       // "release" | "beta" | "alpha"

    // Defaults to project.hytale_version if present.
    // Accepts dynamic selectors like "2026.+" — see Game Version below.
    // gameVersion = project.hytale_version

  changelogFile = "changelog.md"  // Relative to the root project directory
  // Created automatically if missing
  // Existing files are matched case-insensitively, e.g. CHANGELOG.md

    modtale {
        enabled   = true
        projectId = "your-modtale-project-id"

        // Hytale patchline used to resolve dynamic gameVersion selectors.
        // Has no effect when gameVersion is set to a concrete version.
        // patchline = "release"   // or "pre-release"

        // Optional credential key overrides
        // apiKeyProp = "modTaleKey"
        // apiKeyEnv  = "MODTALE_KEY"

        // Dependencies: required(modId, minVersion) / optional(modId, minVersion)
        required "5e9bbea3-0d7f-4365-93df-5e7acfadf0e7", "1.0.4"
        optional "2ebf130e-2189-4e90-9323-803a374d05ce", "1.5.2"
    }

    curseforge {
        enabled   = true
        projectId = "123456" // Your CurseForge numeric project ID

        // Optional game version ID override, only for advanced users
        // gameVersionIds = [14284]

        // Dependencies: required / optional / embeddedLibrary / incompatible / tool
        required "levelingcore"
        optional "dynamictooltipslib"
        embeddedLibrary "bundled-helper"
        incompatible "broken-addon"
        tool "dev-tooling-helper"
    }

    modifold {
        enabled   = true
        projectId = "your-modifold-project-slug"

        // Must exactly match the game version names shown by Hytale / Modifold.
        // Can contain one or many supported versions.
        gameVersions = [
                "0.5.0-pre.9.1",
                "0.5.0-pre.9",
                "0.5.0-pre.8",
                "2026.05.07-5efa15f6d"
        ]
  
        // Must be a list; automatically JSON-encoded for the API.
        loaders = ["Vanilla"]

        // Dependencies: required / optional / incompatible / embedded
        // Second argument is an optional Modifold version_id; omit for "any version"
        required     "mermaids", "oCK3bg"
        optional     "prettier-than-before"
        incompatible "broken-mod"
        embedded     "bundled-helper", "abc123"
    }

    thunderstore {
      enabled    = true
  
      // Required: the Thunderstore team (namespace) you upload under
      namespace  = "YourTeam"
  
      // Optional: defaults to project.name with spaces -> underscores
      // packageName = "Your_Mod_Name"
      
      // Optional
      // websiteUrl = "link_to_your_sources"
  
      // Optional: defaults to project.description, max 250 chars
      // description = "A short description of the mod."
  
      // Defaults to "hytale" — the Thunderstore community slug for Hytale
      // community = "hytale"
  
      // Tag the package per the Hytale community categories. Browse at
      // https://thunderstore.io/api/experimental/community/hytale/category/
      categories = ["plugins", "mods", "release"]
  
      // Required by Thunderstore TOS if applicable
      // hasNsfwContent = false
  
      // Dependencies in Thunderstore "Namespace-PackageName-Version" format
      dependency "Hytale", "HytaleAPI", "8.8.1"
      dependency "Hytale-HytaleAPI-8.8.1"  // alternative single-string form
  
      // --- Content bundling -------------------------------------------------
      // Each helper places a file/folder into the Thunderstore-required folder
      // structure inside the package zip:
      //
      //   plugin(path)      -> mods/<name>.jar
      //   earlyPlugin(path) -> earlyplugins/<name>.jar
      //   assetPack(path)   -> mods/<name>.zip
      //   world(path)       -> worlds/<dir>
      //   universe(path)    -> universes/<dir>
      //   save(path)        -> saves/<dir>
      //
      // If you don't call any of these, the plugin's built jar is auto-placed
      // into mods/ — matching the Hytale Modding Thunderstore plugin guide.
      //
      // plugin "build/libs/MyMod-${project.version}.jar"
      // world  "src/main/resources/worlds/my-cool-world"
    }
}
```

### Game Version

By default, HytalePublisher uses the `hytale_version` project property if present.

You can define this in `gradle.properties`:

```properties
hytale_version=your-game-version
```

If `hytale_version` is not set, some platforms (such as Modtale) may reject uploads due to invalid game version values.

This value is used for platforms like Modtale that require a specific version string.

You typically do not need to set `gameVersion` manually unless you want to override this behavior.

#### Dynamic version selectors

`gameVersion` accepts Gradle-style dynamic version selectors so you can track the latest Hytale build without updating `gradle.properties` for every server release:

```groovy
hytalePublisher {
    gameVersion = "2026.+"   // latest 2026.x build on the configured patchline

    modtale {
        enabled   = true
        projectId = "your-modtale-project-id"
        patchline = "release"   // or "pre-release"
    }
}
```

Supported selectors:

- `2026.+` — latest version starting with `2026.`
- `2026.04.+` — latest version starting with `2026.04.` (note: prefix matching is literal, including leading zeros)
- `+` — absolute latest version
- `latest.release` — same as `+`

Range syntax (e.g. `[2026.0,2027.0)`) is not supported. Use a prefix selector or a concrete version instead.

The selector is resolved at publish time by querying the Hytale Maven metadata for the configured `patchline`. The resolved concrete version (e.g. `2026.04.23-937872667`) is what gets uploaded to Modtale, so your published mod stays pinned to a specific server build.

#### Patchline scoping

The `modtale.patchline` field controls which Hytale Maven repository the resolver queries:

- `patchline = "release"` (default) resolves against `https://maven.hytale.com/release`
- `patchline = "pre-release"` resolves against `https://maven.hytale.com/pre-release`

`patchline` only affects dynamic selector resolution. When `gameVersion` is a concrete value it is uploaded as-is regardless of patchline.

#### Cache behavior

Maven metadata is cached under `<gradle-user-home>/caches/hytale-publisher/` for ten minutes to avoid repeated network calls during a publishing session. To force a fresh fetch (for example, immediately after a new server build is published), delete the cache file for your patchline:

```bash
# Linux / macOS
rm ~/.gradle/caches/hytale-publisher/maven-metadata-release.xml

# Or just clear the whole directory
rm -rf ~/.gradle/caches/hytale-publisher
```

If the network is unreachable but a cached copy exists, the resolver falls back to the cache with a warning. If nothing is cached and the network is down, publishing fails with a clear error rather than guessing.

#### Standalone resolution

Wildcard resolution does not require the [Hytale Tools](https://github.com/AzureDoom/Hytale-Gradle-Plugin) Gradle plugin to be applied. HytalePublisher fetches version metadata directly from the Hytale Maven, so you can use `2026.+` even in projects that build with a different toolchain.

---

---

[Back to Home](Home)
