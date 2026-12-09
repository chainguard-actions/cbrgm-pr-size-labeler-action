<!-- markdownlint-disable -->

# Hardening Report: cbrgm--pr-size-labeler-action/v1.4.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cbrgm--pr-size-labeler-action/v1.4.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of a SHA digest: `image: 'docker://ghcr.io/cbrgm/pr-size-labeler-action:v1'`. Whoever controls that tag can change the image this action runs. Pin it to a digest instead, e.g. `docker://ghcr.io/cbrgm/pr-size-labeler-action@sha256:<digest> # v1`.

Locations:

- `action.yml:25`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index bde5ce3..b6b395f 100644
--- a/action.yml
+++ b/action.yml
@@ -22,7 +22,7 @@ inputs:
 
 runs:
   using: docker
-  image: 'docker://ghcr.io/cbrgm/pr-size-labeler-action:v1'
+  image: 'docker://ghcr.io/cbrgm/pr-size-labeler-action:v1@sha256:b277b1fe8f4d2fbc8485e8ceda9ecdee22c2ad701c90623a24facf88b87287ba'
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

Pinned runs.image to docker://ghcr.io/cbrgm/pr-size-labeler-action:v1@sha256:b277b1fe…287ba. The floating v1 tag now points at a newer image (sha256:4335877d…). The digest used is the one for the v1.4.0 image tag, which matches this upstream version and the previous harden. Kept the docker:// scheme and the inline tag.

