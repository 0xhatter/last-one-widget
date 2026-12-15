# Rulesets

Ready-made rulesets for this repo. Import them under **Settings › Rules › Rulesets › New ruleset › Import a ruleset**.

- `protect-main.json`: `main` only changes through a squash-merged pull request that passes **gitleaks** and **checksums**; no force pushes, no deletion, linear history. Repository admins can bypass.
- `protect-release-tags.json`: only admins can create, move or delete `v*` release tags.
