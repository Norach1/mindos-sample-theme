# Harbor: a MindOs theme template

Harbor is a working MindOs theme (navy nights with a lantern-amber accent, and a sea-salt paper day). Start your own theme from it: copy the folder, rename it, change the colors, publish.

A theme is CSS. It changes how MindOs looks; it can't run code. The full reference is the [theme author guide](https://github.com/Norach1/mindos-themes/blob/main/docs/author-guide.md), and the CSS variables are listed in the [theme API](https://github.com/Norach1/mindos-themes/blob/main/docs/theme-api.md).

## Files

```
my-theme/
  manifest.json            required: who and what the theme is
  theme.css                required: the theme itself (at most 4 MB)
  screenshot.png           optional: shown in Browse (PNG, at most 2 MB)
  versions.json            optional: which MindOs version each theme version needs
  README.md                required by the registry, shown in Browse
  LICENSE                  required by the registry
  package.json             npm scripts (no dependencies)
  scripts/validate-theme.mjs   the local check
  scripts/version-bump.mjs     keeps manifest.json and versions.json in step with `npm version`
  scripts/lib/theme-rules.mjs  MindOs's own theme rules (generated; don't edit)
  .github/workflows/ci.yml       runs the check on every push
  .github/workflows/release.yml  creates a draft release when you push a version tag
```

MindOs downloads only `manifest.json`, `theme.css` and `screenshot.png`. These names are fixed.

## 1. Make it yours

1. Copy this folder, or use it as a GitHub template repository.
2. Edit `manifest.json`:

   | Field | Rule |
   |---|---|
   | `id` | 2–64 lowercase letters, digits and single hyphens. Unique in the registry, and it never changes. |
   | `name` | One line, at most 100 characters. |
   | `version` | `MAJOR.MINOR.PATCH`, for example `1.0.0`. It is also the release tag (no `v`). |
   | `author` | Your name, one line. |
   | `minAppVersion` | Optional. The oldest MindOs version the theme works with. |
   | `authorUrl` | Optional, `https://` only. |
   | `description` | Plain text, at most 500 characters. Registry entries need one. |
   | `modes` | `["dark"]`, `["light"]` or `["dark", "light"]`: the schemes your CSS styles. |

3. Edit `theme.css`. Keep the two blocks and change the values:

   ```css
   :root[data-scheme='dark'] {
     color-scheme: dark;
     --base-canvas: #0d1724;   /* app background */
     --base-panel: #0f1b29;    /* sidebars, panels */
     --app-text: #dbe4ee;
     --app-accent: #f2b45a;    /* buttons, links, selection */
   }

   :root[data-scheme='light'] {
     color-scheme: light;
     --base-canvas: #ece8df;
     --app-text: #1d2b3a;
     --app-accent: #13777a;
   }
   ```

   Use only the variables listed in the theme API. Write your selectors as `:root[data-scheme='dark']` or `:root[data-scheme='light']`; a plain `:root { … }` loses to MindOs's own rules. A theme that styles only one scheme lists only that mode, and MindOs keeps its default look in the other.

## 2. Try it in MindOs

1. In MindOs, open **Settings › Themes › Open folder**.
2. Put your theme folder there. The folder name must equal the `id`.
3. Click **Reload**, then **Use** next to your theme.
4. Edit `theme.css` and save: MindOs applies the change immediately.
5. Check both schemes (**Settings › Appearance › Theme**: Light, Dark, System), and a couple of Style presets and accents.

If something goes wrong and the window becomes hard to use, press **Ctrl+Alt+Shift+T** (⌘⌥⇧T on macOS) to go back to the default look, or start MindOs with `--safe-mode`.

## 3. Check it

```sh
npm run validate          # or: node scripts/validate-theme.mjs
```

Errors are things MindOs or the registry will refuse. Warnings are probably mistakes: leftover template values, variables outside the API, a mode without CSS, network URLs that MindOs blocks.

## 4. Publish a release

MindOs reads `manifest.json` on your default branch to learn the latest version. It then downloads `manifest.json`, `theme.css` and `screenshot.png` from the GitHub release **tagged exactly with that version**, as individual release files (not only inside the source archive).

```sh
npm version patch         # 1.0.0 → 1.0.1 in package.json, manifest.json, versions.json; commits and tags "1.0.1"
git push --follow-tags    # pushes the commit and the tag
```

The tag starts `.github/workflows/release.yml`. It checks the theme, checks that the tag equals the manifest version, and creates a **draft** release with the files attached. Review the draft on GitHub and press **Publish**.

To release without the workflow, run `npm run package` and attach the files in `release/` to a release tagged with the version.

`versions.json` maps each version to the MindOs version it needs. When your latest version needs a newer MindOs than a user has, MindOs offers them the newest older version that fits.

## 5. Submit it to the community registry

1. Make sure the repository is public, with this README (describe your theme) and a LICENSE.
2. Publish the release (step 4).
3. Open a pull request on the registry repository that adds **one** entry at the end of `community-themes.json`:

   ```json
   {
     "id": "harbor",
     "name": "Harbor",
     "author": "Your Name",
     "description": "Deep navy nights with a lantern-amber accent, and a sea-salt paper day.",
     "repo": "your-github-name/mindos-theme-harbor",
     "modes": ["dark", "light"]
   }
   ```

   `id`, `name`, `description` and `modes` must match your `manifest.json`. Use the theme pull request template and keep its checklist.
4. An automated check comments on the pull request. A maintainer then reviews the theme by hand.

Updates need no registry change: publish a new release and bump the version on your default branch.

## License

MIT (see LICENSE). Replace the name in LICENSE with yours.
