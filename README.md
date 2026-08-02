# drewk-ops.github.io

This repository exists for a single purpose: to host the `apple-app-site-association` (AASA) file at the root of the `drewk-ops.github.io` domain, so that Universal Links work for the **Loot** iOS app. Apple fetches the AASA file only from the fully qualified domain root (`https://drewk-ops.github.io/.well-known/apple-app-site-association`), which a project-page repository such as `loot-site` cannot serve — hence this separate organization-page repository. The `.nojekyll` file at the root is **required**: without it, GitHub Pages runs the site through Jekyll, which strips directories beginning with a dot and the `.well-known` directory would never be published.

The actual Loot site lives at <https://drewk-ops.github.io/loot-site/>.
