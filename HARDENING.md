<!-- markdownlint-disable -->

# Hardening Report: fabasoad--setup-enry-action/v0.4.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fabasoad--setup-enry-action/v0.4.2** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml has composite steps whose uses: refs are mutable tags, not 40-character commit SHAs: 'uses: dcarbone/install-jq-action@v3' (line 54), 'uses: actions/checkout@v5' (line 68), 'uses: actions/setup-go@v6' (line 77).

Locations:

- `action.yml:54`
- `action.yml:68`
- `action.yml:77`

### script-injection (severity: high)

Rule (a): the 'Install enry' step puts an expression straight into its run: script: 'go build -ldflags="-X main.commit=$(git rev-parse HEAD) -X main.version=${{ steps.download-enry.outputs.ref }}"'. Pass the value in through an env: variable and reference it double-quoted.

Locations:

- `action.yml:88`

### script-injection (severity: high)

Rule (a): the 'Clean up' step puts an expression straight into its run: script: 'run: rm -rf "${{ steps.info.outputs.bin-path }}"'. Pass the value in through an env: variable and use "$BIN_PATH" instead.

Locations:

- `action.yml:97`

### github-env-injection (severity: high)

The 'Install enry' step writes target_dir="${RUNNER_TEMP}/bin" to $GITHUB_PATH ('echo "${target_dir}" >> "$GITHUB_PATH"'). RUNNER_TEMP is a process env var the composite action inherits, not one the script sets, so the check treats it as untrusted. The write is not preceded by the printf '%s' ... | tr -d '\n\r' sanitization step.

Locations:

- `action.yml:92`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 97ce0c2..7630c7a 100644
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
@@ -61,42 +73,42 @@ runs:
       run: ./get-latest-release.sh "go-enry/enry" "${INPUT_GITHUB_TOKEN}"
       shell: sh
       working-directory: "${{ github.action_path }}/src"
-
     - name: Download enry
       if: ${{ steps.info.outputs.bin-installed == 'false' }}
       id: download-enry
       uses: actions/checkout@v5
       with:
         repository: "go-enry/enry"
         ref: ${{ format('v{0}', inputs.version == 'latest' && steps.latest-release.outputs.version || inputs.version) }}
         fetch-depth: 1
         path: ${{ steps.info.outputs.bin-dir }}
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
       env:
         INPUT_VERSION: "${{ inputs.version }}"
+        ENRY_REF: "${{ steps.download-enry.outputs.ref }}"
       run: |
-        go build -ldflags="-X main.commit=$(git rev-parse HEAD) -X main.version=${{ steps.download-enry.outputs.ref }}"
+        go build \
+          -ldflags "-X main.commit=$(git rev-parse HEAD)" \
+          -ldflags "-X main.version=${ENRY_REF}"
         target_dir="${RUNNER_TEMP}/bin"
         mkdir -p "${target_dir}"
         mv enry "${target_dir}"
         echo "${target_dir}" >> "$GITHUB_PATH"
       shell: sh
       working-directory: ${{ steps.info.outputs.bin-path }}
-
     - name: Clean up
-      run: rm -rf "${{ steps.info.outputs.bin-path }}"
+      env:
+        BIN_PATH: ${{ steps.info.outputs.bin-path }}
+      run: rm -rf "${BIN_PATH}"
       shell: sh
-
     - name: Print version
       run: enry --version
       shell: sh

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, github-env-injection, prior-fix

**Notes:**

All the fixes are in action.yml. Nothing has been run yet, so they still need a test run.

- **unpinned-uses:** pinned the three actions to full commit SHAs from lookup_action_sha, with the tag kept as a comment: dcarbone/install-jq-action v3, actions/checkout v5 and actions/setup-go v6.
- **script-injection:** in 'Install enry', the steps.download-enry.outputs.ref expression now comes in through an env var, ENRY_REF. In 'Clean up', the bin-path expression now comes in through BIN_PATH and is used as "${BIN_PATH}".
- **github-env-injection:** the value written to $GITHUB_PATH now has newlines and carriage returns stripped first, using printf '%s' piped into tr -d '\n\r'.
- **prior-fix:** re-applied the previous harden's env-var changes, with one deliberate difference. The previous patch split the build flags into two separate -ldflags options. Go only uses the last -ldflags it sees, so the commit stamp would have been dropped. I kept upstream's single -ldflags="-X main.commit=... -X main.version=${ENRY_REF}" instead.

