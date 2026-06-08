# Credential and Project ID Reference

| Platform     | API key source                           | Project ID location                                   |
|--------------|------------------------------------------|-------------------------------------------------------|
| Modtale      | `modTaleKey` or `MODTALE_KEY`            | `modtale.projectId`                                   |
| CurseForge   | `curseKey` or `CURSE_KEY`                | `curseforge.projectId`                                |
| Modifold     | `modifoldKey` or `MODIFOLD_KEY`          | `modifold.projectId`                                  |
| Thunderstore | `thunderstoreToken` or `TCLI_AUTH_TOKEN` | `thunderstore.namespace` / `thunderstore.packageName` |

API key property names and environment variable names can be customized in the DSL using `apiKeyProp` and `apiKeyEnv`.

You can get your API from the following links:
- Modtale: https://modtale.net/dashboard/developer
- CurseForge: https://authors.curseforge.com/#/settings/api-tokens
- Modifold: https://modifold.com/settings/api

---

---

[Back to Home](Home)
