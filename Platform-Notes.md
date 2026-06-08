# Platform Notes

### Modtale

- Uses `gameVersion` (defaults to `project.hytale_version`)
- Ensure your `hytale_version` matches a valid Modtale-supported version
- Accepts dynamic selectors like `2026.+` — see [Game Version](#game-version) for details
- Use `modtale.patchline` (`"release"` or `"pre-release"`) to scope dynamic resolution to a specific Hytale Maven repo

### CurseForge

- Uses numeric `gameVersionIds`
- Defaults to `[14284]` (Hytale Early Access)

### Modifold

- `gameVersions` and `loaders` must be arrays.
- `gameVersions` must contain exact Hytale game version names, for example `0.5.0-pre.9.1`.
- The old `Early Access` version category is no longer valid.
- If `modifold.gameVersions` is omitted, the plugin falls back to `hytalePublisher.gameVersion` / `project.hytale_version`.
- Multiple supported game versions can be uploaded at once.
- These are automatically JSON-encoded by the plugin
- Supports four dependency types via the DSL:
    - `required(slug, versionId?)` — the dependency is required for this build to work
    - `optional(slug, versionId?)` — the dependency is optional
    - `incompatible(slug, versionId?)` — this build is incompatible with the dependency
    - `embedded(slug, versionId?)` — the dependency is bundled inside this build
- The `versionId` argument is optional; omit it to allow any version of the dependency

### Thunderstore

- Authentication uses **Thunderstore service-account API tokens**, not your user account. Generate one at: `thunderstore.io -> Settings -> Teams -> [your team] -> Service Accounts`.
- The package version must be SemVer (`MAJOR.MINOR.PATCH`). If your project version includes a qualifier like `-beta`, the plugin strips it for the Thunderstore manifest. Once a version is uploaded it cannot be reused, bump your version for every release.
- The plugin auto-generates `manifest.json` inside the zip from your DSL.
  You don't need to maintain a manifest in your repo, but you DO need:
  - `icon.png` (256x256 PNG) at the project root
  - `README.md` at the project root
    ...both are required by Thunderstore.
- `hytalePublisher.changelogFile` is bundled as `CHANGELOG.md` inside the package zip. If the file is missing, HytalePublisher creates it automatically. Existing changelog files are matched case-insensitively.
- The Hytale community slug is `hytale`. Browse available category slugs at:
  https://thunderstore.io/api/experimental/community/hytale/category/
- Content folder conventions match the Hytale Modding Thunderstore guides:
  - Plugins (.jar)        -> `mods/`
  - Early plugins (.jar)  -> `earlyplugins/`
  - Asset packs (.zip)    -> `mods/`
  - Worlds                -> `worlds/`
  - Universes             -> `universes/`
  - Saves                 -> `saves/`
- Once a package is uploaded, its `name` and `team` are immutable. Triple check both before your first publish.

---

---

[Back to Home](Home)
