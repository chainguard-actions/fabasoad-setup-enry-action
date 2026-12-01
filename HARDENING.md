<!-- markdownlint-disable -->

# Hardening Report: fabasoad--setup-enry-action/v0.4.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fabasoad--setup-enry-action/v0.4.1** was hardened automatically. 7 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml uses action refs that are tags, not full commit SHAs: 'uses: dcarbone/install-jq-action@v3' (line 54), 'uses: actions/checkout@v4' (line 68), 'uses: actions/setup-go@v5' (line 77). Pin each one to a 40-character commit SHA.

Locations:

- `action.yml:54`
- `action.yml:68`
- `action.yml:77`

### script-injection (severity: high)

Rule (a): the 'Install enry' step puts an expression straight into the run script: 'go build -ldflags="-X main.commit=$(git rev-parse HEAD) -X main.version=${{ steps.download-enry.outputs.ref }}"'. Move the value into an env: variable and expand it with double quotes.

Locations:

- `action.yml:88`

### script-injection (severity: high)

Rule (a): the 'Clean up' step puts an expression straight into the run script: 'run: rm -rf "${{ steps.info.outputs.bin-path }}"'. Move the value into an env: variable and expand it with double quotes.

Locations:

- `action.yml:97`

### github-env-injection (severity: high)

The 'Install enry' step (a composite action) runs 'echo "${target_dir}" >> "$GITHUB_PATH"', where target_dir="${RUNNER_TEMP}/bin". RUNNER_TEMP comes from the inherited process environment and is not computed in this script, so under the check's rule (e) it counts as workflow-controlled. Nothing removes newlines from it before the write. Apply printf '%s' "$target_dir" | tr -d '\n\r' first.

Locations:

- `action.yml:92`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index a0be3f1..5118d03 100644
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
       uses: dcarbone/install-jq-action@v3
-
     - name: Get latest release
       if: ${{ steps.info.outputs.bin-installed == 'false' && inputs.version == 'latest' }}
       id: latest-release
@@ -61,42 +73,41 @@ runs:
       run: ./get-latest-release.sh "go-enry/enry" "${INPUT_GITHUB_TOKEN}"
       shell: sh
       working-directory: "${{ github.action_path }}/src"
-
     - name: Download enry
       if: ${{ steps.info.outputs.bin-installed == 'false' }}
       id: download-enry
       uses: actions/checkout@v4
       with:
         repository: "go-enry/enry"
         ref: ${{ format('v{0}', inputs.version == 'latest' && steps.latest-release.outputs.version || inputs.version) }}
         fetch-depth: 1
         path: ${{ steps.info.outputs.bin-dir }}
-
     - name: Setup Go
       if: ${{ steps.info.outputs.bin-installed == 'false' && steps.info.outputs.go-installed == 'false' }}
       uses: actions/setup-go@v5
       with:
         go-version-file: "${{ steps.info.outputs.bin-path }}/go.mod"
         cache-dependency-path: "${{ steps.info.outputs.bin-path }}"
-
     - name: Install enry
       if: ${{ steps.info.outputs.bin-installed == 'false' }}
       id: install-enry
       env:
         INPUT_VERSION: "${{ inputs.version }}"
+        ENRY_REF: "${{ steps.download-enry.outputs.ref }}"
       run: |
-        go build -ldflags="-X main.commit=$(git rev-parse HEAD) -X main.version=${{ steps.download-enry.outputs.ref }}"
+        go build -ldflags="-X main.commit=$(git rev-parse HEAD) -X main.version=${ENRY_REF}"
         target_dir="${RUNNER_TEMP}/bin"
         mkdir -p "${target_dir}"
         mv enry "${target_dir}"
-        echo "${target_dir}" >> "$GITHUB_PATH"
+        safe_target_dir=$(printf '%s' "${target_dir}" | tr -d '\n\r')
+        echo "${safe_target_dir}" >> "$GITHUB_PATH"
       shell: sh
       working-directory: ${{ steps.info.outputs.bin-path }}
-
     - name: Clean up
-      run: rm -rf "${{ steps.info.outputs.bin-path }}"
+      env:
+        BIN_PATH: "${{ steps.info.outputs.bin-path }}"
+      run: rm -rf "${BIN_PATH}"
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
index 0afa56f..ba064c3 100755
--- a/src/collect-info.sh
+++ b/src/collect-info.sh
@@ -36,7 +36,8 @@ main() {
   echo "bin-dir=${bin_dir}" >> "$GITHUB_OUTPUT"
 
   bin_path="$GITHUB_WORKSPACE/${bin_dir}"
-  echo "bin-path=${bin_path}" >> "$GITHUB_OUTPUT"
+  safe_bin_path=$(printf '%s' "${bin_path}" | tr -d '\n\r')
+  echo "bin-path=${safe_bin_path}" >> "$GITHUB_OUTPUT"
 }
 
 main "$@"

```

Locations:

- `src/collect-info.sh`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed src/get-latest-release.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/src/get-latest-release.sh b/src/get-latest-release.sh
index 0d212dc..56697c9 100755
--- a/src/get-latest-release.sh
+++ b/src/get-latest-release.sh
@@ -10,7 +10,8 @@ main() {
     -H "X-GitHub-Api-Version: 2022-11-28" \
     "https://api.github.com/repos/${repo}/tags" \
     | jq -r '.[0].name | sub("^v"; "")')
-  echo "version=${version}" >> "$GITHUB_OUTPUT"
+  safe_version=$(printf '%s' "${version}" | tr -d '\n\r')
+  echo "version=${safe_version}" >> "$GITHUB_OUTPUT"
 }
 
 main "$@"

```

Locations:

- `src/get-latest-release.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, github-env-injection, prior-fix

**Notes:**

I fixed all the findings, but I haven't run the action, so none of these changes are tested yet.

- **Pinned actions:** the three actions are now pinned to full commit SHAs that I looked up, with the original tag kept as a comment: dcarbone/install-jq-action v3 (b7ef57d4...), actions/checkout v4 (11d5960a...) and actions/setup-go v5 (40f1582b...).
- **Script injection:** I moved the download step's ref output into an `ENRY_REF` env variable for the go build ldflags. I also moved the bin-path output into a `BIN_PATH` env variable for the Clean up step.
- **Newlines in written values:** newlines and carriage returns are now stripped from the directory written to GITHUB_PATH in the Install enry step.
- **Previous fixes:** I re-applied the earlier newline-stripping in `src/collect-info.sh` (bin-path output) and `src/get-latest-release.sh` (version output).

I kept upstream's `---` line and blank lines, which the previous patch had removed. They are only formatting and don't affect security.

