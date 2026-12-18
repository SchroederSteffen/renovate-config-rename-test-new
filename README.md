# renovate-config-rename-test

Renovate Config Rename Test

## Suggest preset repository replacements

The default preset includes `replacement.json`, which asks Renovate to propose:

```diff
- "github>SchroederSteffen/renovate-config-rename-test-old"
+ "github>SchroederSteffen/renovate-config-rename-test-new"
```

Named presets, paths, and Git refs after the repository name are preserved, for
example `:allNonMajor` or `:allNonMajor#v1.0.0`. The custom manager checks
`renovate.json`, `renovate.jsonc`, `renovate.json5`, and `.renovaterc` variants,
including files under `.github` and `.gitlab`.

The regex captures `github>` as an unchanged `currentValue` rather than treating
the repository name as a version. `replacementName` changes only the repository
name; no `replacementVersion` is needed. The regex also recognizes the new name
so Renovate can validate the replacement after editing the file.

Publish these presets in the renamed repository. Consumers already extending
the default preset inherit the replacement rule, provided the old repository
reference still resolves (for example, through GitHub's rename redirect). If it
does not resolve, restore access or update the consumer configuration manually:
Renovate must load its presets before it can propose any changes.

Consumers extending only a named preset can opt in separately:

```json
{
  "extends": [
    "github>SchroederSteffen/renovate-config-rename-test-old:allNonMajor",
    "github>SchroederSteffen/renovate-config-rename-test-new:replacement"
  ]
}
```

If `enabledManagers` is configured, include `custom.regex`. References in
`package.json` and arbitrary preset files are not scanned by this manager.

`renovate.json` intentionally keeps the old name as a replacement test case.
