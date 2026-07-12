# template-repo

Template repository with the default GitHub governance policy.

GitHub templates copy repository contents but not repository rulesets. After creating a repository from this template, apply the tracked policy with:

```sh
./scripts/apply-default-ruleset.sh
```

The script requires the GitHub CLI (`gh`) to be authenticated with permission to administer the target repository. It auto-detects the current repository from `gh repo view` or the local `origin` remote, and creates `Default`, or replaces the existing `Default` ruleset, from [`.github/rulesets/default.json`](.github/rulesets/default.json).
