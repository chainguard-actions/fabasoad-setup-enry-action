<!-- markdownlint-disable -->

# Hardening Report: fabasoad--setup-enry-action/v0.4.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fabasoad--setup-enry-action/v0.4.3** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml references actions by a mutable tag instead of a full 40-character commit SHA: 'uses: actions/checkout@v7' (Download enry step) and 'uses: actions/setup-go@v6' (Setup Go step). Pin both to a commit SHA.

Locations:

- `action.yml:67`
- `action.yml:77`

### github-env-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. In `src/collect-info.sh`, the variable `bin_path` is constructed by concatenating the inherited process environment variable `$GITHUB_WORKSPACE` with a locally-computed suffix, and then written directly to `$GITHUB_OUTPUT` without sanitization (`printf '%s' ... | tr -d '\n\r'`). In a composite action, `$GITHUB_WORKSPACE` is set by the calling workflow and is therefore workflow-controlled/untrusted. A malicious caller could set `GITHUB_WORKSPACE` to a value containing newline characters, injecting arbitrary key=value pairs into `$GITHUB_OUTPUT` (and potentially influencing subsequent steps).

Offending line:
```sh
bin_path="$GITHUB_WORKSPACE/${bin_dir}"
echo "bin-path=${bin_path}" >> "$GITHUB_OUTPUT"   # FAIL: no tr -d newlines
```

Fix:
```sh
safe_bin_path=$(printf '%s' "$GITHUB_WORKSPACE/${bin_dir}" | tr -d '\n\r')
echo "bin-path=${safe_bin_path}" >> "$GITHUB_OUTPUT"
```

Locations:

- `src/collect-info.sh:33`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 631875a..ce04521 100644
--- a/action.yml
+++ b/action.yml
@@ -1,4 +1,3 @@
----
 name: "Setup Enry"
 author: "Yevhen Fabizhevskyi"
 description: "Setup Enry GitHub Action"
@@ -29,6 +28,23 @@ outputs:
 runs:
   using: "composite"
   steps:
     - name: Collect info
       id: info
       env:
@@ -36,23 +52,19 @@ runs:
       run: ./collect-info.sh "${INPUT_FORCE}"
       shell: sh
       working-directory: "${{ github.action_path }}/src"
-
     - name: Setup curl
       if: ${{ steps.info.outputs.bin-installed == 'false' && steps.info.outputs.curl-installed == 'false' }}
       run: ./install-curl.sh
       shell: sh
       working-directory: "${{ github.action_path }}/src"
-
     - name: Setup git
       if: ${{ steps.info.outputs.bin-installed == 'false' && steps.info.outputs.git-installed == 'false' }}
       run: ./install-git.sh
       shell: sh
       working-directory: "${{ github.action_path }}/src"
-
     - name: Setup jq
       if: ${{ steps.info.outputs.bin-installed == 'false' }}
       uses: dcarbone/install-jq-action@4fcb5062d7ce9bc4382d1a352d19ba3ba2c317c1 # v4.0.1
-
     - name: Get latest release
       if: ${{ steps.info.outputs.bin-installed == 'false' && inputs.version == 'latest' }}
       id: latest-release
@@ -61,25 +73,22 @@ runs:
       run: ./get-latest-release.sh "go-enry/enry" "${INPUT_GITHUB_TOKEN}"
       shell: sh
       working-directory: "${{ github.action_path }}/src"
-
     - name: Download enry
       if: ${{ steps.info.outputs.bin-installed == 'false' }}
       id: download-enry
       uses: actions/checkout@v7
       with:
         repository: "go-enry/enry"
         ref: "${{ format('v{0}', case(inputs.version == 'latest', steps.latest-release.outputs.version, inputs.version)) }}"
         fetch-depth: 1
         path: "${{ steps.info.outputs.bin-dir }}"
         persist-credentials: "false"
-
     - name: Setup Go
       if: ${{ steps.info.outputs.bin-installed == 'false' && steps.info.outputs.go-installed == 'false' }}
       uses: actions/setup-go@v6
       with:
         go-version-file: "${{ steps.info.outputs.bin-path }}/go.mod"
         cache-dependency-path: "${{ steps.info.outputs.bin-path }}"
-
     - name: Install enry
       if: ${{ steps.info.outputs.bin-installed == 'false' }}
       id: install-enry
@@ -87,20 +96,20 @@ runs:
         INPUT_VERSION: "${{ inputs.version }}"
         DOWNLOAD_ENRY_OUTPUT_REF: "${{ steps.download-enry.outputs.ref }}"
       run: |
-        go build -ldflags="-X main.commit=$(git rev-parse HEAD) -X main.version=${DOWNLOAD_ENRY_OUTPUT_REF}"
+        commit=$(git rev-parse HEAD)
+        ldflags=$(printf -- '-X main.commit=%s -X main.version=%s' "${commit}" "${DOWNLOAD_ENRY_OUTPUT_REF}")
+        go build -ldflags="${ldflags}"
         target_dir="${RUNNER_TEMP}/bin"
         mkdir -p "${target_dir}"
         mv enry "${target_dir}"
         echo "${target_dir}" >> "$GITHUB_PATH"
       shell: sh
       working-directory: ${{ steps.info.outputs.bin-path }}
-
     - name: Clean up
       env:
         BIN_PATH: "${{ steps.info.outputs.bin-path }}"
       run: rm -rf "${BIN_PATH}"
       shell: sh
-
     - name: Print version
       run: enry --version
       shell: sh

```

Locations:

- `action.yml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed src/collect-info.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/src/collect-info.sh b/src/collect-info.sh
index 0afa56f..51da9cb 100755
--- a/src/collect-info.sh
+++ b/src/collect-info.sh
@@ -35,8 +35,8 @@ main() {
   bin_dir="enry_$(date +%s)"
   echo "bin-dir=${bin_dir}" >> "$GITHUB_OUTPUT"
 
-  bin_path="$GITHUB_WORKSPACE/${bin_dir}"
-  echo "bin-path=${bin_path}" >> "$GITHUB_OUTPUT"
+  safe_bin_path=$(printf '%s' "$GITHUB_WORKSPACE/${bin_dir}" | tr -d '\n\r')
+  echo "bin-path=${safe_bin_path}" >> "$GITHUB_OUTPUT"
 }
 
 main "$@"

```

Locations:

- `src/collect-info.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, github-env-injection, prior-fix

**Notes:**

I fixed all three findings in a single pass.

- **Unpinned actions:** in action.yml, `actions/checkout@v7` is now pinned to commit `3d3c42e5aac5ba805825da76410c181273ba90b1` and `actions/setup-go@v6` to `924ae3a1cded613372ab5595356fb5720e22ba16`. Both SHAs came from `lookup_action_sha`, and the tag is kept as a trailing comment.
- **Output injection:** src/collect-info.sh now strips newline and carriage-return characters from the bin-path value before writing it to `$GITHUB_OUTPUT`.
- **Earlier fixes:** I re-applied the previous harden's change to the Install enry step. The commit hash is now captured on its own line, and the `-ldflags` string is built with `printf` before `go build` runs. The rest of that patch only removed the leading `---` and the blank lines between steps, which has no security effect, so I left those as upstream has them.

Nothing was run or tested after these edits.

