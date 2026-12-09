<!-- markdownlint-disable -->

# Hardening Report: cbrgm--pr-size-labeler-action/v1.4.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cbrgm--pr-size-labeler-action/v1.4.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a tag that can change, not a SHA digest: `image: 'docker://ghcr.io/cbrgm/pr-size-labeler-action:v1'`. Pin it to an @sha256 digest instead, e.g. `docker://ghcr.io/cbrgm/pr-size-labeler-action@sha256:<digest> # v1`.

Locations:

- `action.yml:25`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index bde5ce3..5583081 100644
--- a/action.yml
+++ b/action.yml
@@ -22,7 +22,7 @@ inputs:
 
 runs:
   using: docker
-  image: 'docker://ghcr.io/cbrgm/pr-size-labeler-action:v1'
+  image: 'docker://ghcr.io/cbrgm/pr-size-labeler-action:v1@sha256:bf7128c4366e0d93c1849bc3e61a530ba6b19d9bef6c570fa4292ce4214a3a3d'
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

Pinned runs.image in action.yml to a digest and kept the docker:// scheme and the v1 tag inline. The image is now docker://ghcr.io/cbrgm/pr-size-labeler-action:v1@sha256:bf7128c4366e0d93c1849bc3e61a530ba6b19d9bef6c570fa4292ce4214a3a3d. This is the same digest the previous harden used. A registry lookup shows it is the digest of the v1.4.1 tag, the version this mirror is built from. The floating v1 tag has since moved to a newer image (sha256:4335877d...), so I did not use its current digest.

