<!-- markdownlint-disable -->

# Hardening Report: cbrgm--pr-size-labeler-action/v1.4.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cbrgm--pr-size-labeler-action/v1.4.2** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag, not an immutable SHA256 digest: `image: 'docker://ghcr.io/cbrgm/pr-size-labeler-action:v1'`. Whoever controls that tag can change the image it points to without anyone noticing. Pin it to a digest, e.g. ghcr.io/cbrgm/pr-size-labeler-action@sha256:<digest> # v1.

Locations:

- `action.yml:25`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index bde5ce3..3923877 100644
--- a/action.yml
+++ b/action.yml
@@ -22,7 +22,7 @@ inputs:
 
 runs:
   using: docker
-  image: 'docker://ghcr.io/cbrgm/pr-size-labeler-action:v1'
+  image: 'docker://ghcr.io/cbrgm/pr-size-labeler-action:v1@sha256:4335877ddd95857b3f68b38232b7a03be33f2dab021be3842aa41fb84f7ab71e'
   env:
     CONFIG_FILE_PATH: ${{ inputs.config_file_path }}
     GITHUB_EVENT_NAME: "pull_request"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://ghcr.io/cbrgm/pr-size-labeler-action:v1@sha256:4335877ddd95857b3f68b38232b7a03be33f2dab021be3842aa41fb84f7ab71e (digest resolved via registry, matches prior harden). Kept the docker:// scheme and the inline tag.

