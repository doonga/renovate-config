# renovate-config

Renovate configuration presets for greyrock-labs.

`default.json` turns automerge on for every update. Renovate asks Forgejo to merge each PR once
its checks pass (platform automerge, squash). Branch protection on each repository's `main`
requires `Kritika / Review` and CI. Kritika fails that check below a confidence score of 5, so
only updates it judges safe merge on their own. A repository that must hold some updates for the
owner sets `automerge: false` for them in its own config (home-ops: `.renovate/autoMerge.json5`).
dotfiles is not onboarded (its onboarding PR was closed), so Renovate leaves it alone. Before
onboarding it, give it branch protection or set `automerge: false` in its config.
