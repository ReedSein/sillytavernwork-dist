# SillyTavernWork release artifacts

This repository contains immutable, generated SillyTavern rolecard artifacts published from an allowlisted private build. It intentionally excludes engineering source, private design records, credentials, user data, and source maps.

Each release is stored under `cards/<slug>/<version>/` with a machine-readable `release-manifest.json` and `SHA256SUMS`. Use the matching immutable Git tag rather than a moving branch URL when referencing an artifact.

No workspace-wide content license is granted by this repository. Rolecard text, media, embedded scripts, and third-party assets remain subject to the terms stated by their authors and upstream owners.
