# Stunt Island Recut

This repository publishes [stunt-island-recut.github.io](https://stunt-island-recut.github.io/).
Edit the [homepage](https://github.com/stunt-island-recut/stunt-island-recut/tree/master/website)
and [player](https://github.com/stunt-island-recut/stunt-island-recut/tree/master/web)
in the main repository.

[Deploy website](.github/workflows/pages.yml) builds `nix build .#website`
from the main repository’s `master` branch. It uploads the result to
GitHub Pages as an artifact. Keep **Settings → Pages → Source** set to
**GitHub Actions**.

A push here or a manual run always rebuilds. The main repository can
also dispatch this workflow with its `SITE_DISPATCH_TOKEN` secret.
An hourly check compares the published `revision.txt` to the current
source commit and deploys any missed updates.
