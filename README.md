# metabase-runtime

The Fremkit container recipe for running [Metabase](https://github.com/metabase/metabase).
Click "Metabase" in the Fremkit dashboard and an environment running
Metabase boots in seconds — no setup steps.

This repo is the canonical landing for the curated Metabase template
in Fremkit. It does NOT contain Metabase's source code; it pulls the
official upstream image at runtime via the devcontainer config below. The
upstream project lives at https://github.com/metabase/metabase.

## What's in here

- `.devcontainer/devcontainer.json` — Fremkit container recipe (image
  digest pinned, ports forwarded, postStart command configured)

## License

MIT for this recipe (Voidraft LLC). The Metabase image itself is
distributed under its own license — see https://github.com/metabase/metabase for details.
