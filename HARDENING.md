<!-- markdownlint-disable -->

# Hardening Report: gaurav-nelson--github-action-markdown-link-check/1.0.17

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **gaurav-nelson--github-action-markdown-link-check/1.0.17** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

entrypoint.sh (the Docker action's entrypoint script, which runs on every invocation) writes the contents of error.txt to $GITHUB_ENV between fixed heredoc delimiters: `echo "MLC_OUTPUT<<EOF" >> "$GITHUB_ENV"; cat error.txt >> "$GITHUB_ENV"; echo "EOF" >> "$GITHUB_ENV"`. error.txt is markdown-link-check output. It includes link URLs and text taken from markdown files in the repository, and someone opening a pull request controls those files. If that output contains a line that is exactly `EOF`, the block ends early and each following line becomes a new environment variable (for example LD_PRELOAD or NODE_OPTIONS) for later steps. Fix: generate the delimiter from a secure random source on every run, e.g. `EOF="EOF_$(od -An -N16 -tx1 /dev/urandom | tr -d ' \n')"`.

Locations:

- `entrypoint.sh:98`
- `entrypoint.sh:99`
- `entrypoint.sh:100`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index 1d6216e..bd8a8b4 100644
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -95,9 +95,12 @@ check_errors () {
          cat error.txt
          printf "\n"
          echo -e "${YELLOW}=========================================================================${NC}"
-         echo "MLC_OUTPUT<<EOF" >> "$GITHUB_ENV"
-         cat error.txt >> "$GITHUB_ENV"
-         echo "EOF" >> "$GITHUB_ENV"
+         mlc_delimiter="mlc_$(openssl rand -hex 16)"
+         {
+            printf 'MLC_OUTPUT<<%s\n' "$mlc_delimiter"
+            cat error.txt
+            printf '%s\n' "$mlc_delimiter"
+         } >> "$GITHUB_OUTPUT"
          exit 113
       else
          echo -e "${YELLOW}=========================> MARKDOWN LINK CHECK <=========================${NC}"

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

entrypoint.sh: the MLC_OUTPUT heredoc block used a fixed 'EOF' delimiter. It now uses a random one generated on every run (EOF_ followed by 16 bytes from /dev/urandom via od; busybox in the Alpine image provides od). The block still goes to $GITHUB_ENV and error.txt is written unchanged, as upstream does. The previous harden had moved this block to $GITHUB_OUTPUT. I didn't repeat that, because it changes behaviour (later steps would lose env.MLC_OUTPUT). The security part of that patch, the random delimiter, is re-applied. Not tested. Not part of the findings: I also pinned the Dockerfile base image node:21.7.3-alpine3.18 to its sha256 digest.

