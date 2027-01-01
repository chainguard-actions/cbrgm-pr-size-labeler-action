<!-- markdownlint-disable -->

# Hardening Report: cbrgm--pr-size-labeler-action/v1.4.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cbrgm--pr-size-labeler-action/v1.4.3** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action, and its runs.image points to a tag that can be changed instead of a SHA digest: `image: 'docker://ghcr.io/cbrgm/pr-size-labeler-action:v1'`. Whoever controls that tag can point it at a different image, and that image would then run with the caller's github_token. Pin it by digest, e.g. `docker://ghcr.io/cbrgm/pr-size-labeler-action@sha256:<digest> # v1`.

Locations:

- `action.yml:25`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/cbrgm/pr-size-labeler-action:v1@sha256:c1b1f0581fb412b598ecd9f3f990936c75ef23f12d04d0621e0c776c37606387 (same digest as the v1.4.3 tag), preserving the docker:// scheme and inline tag.

