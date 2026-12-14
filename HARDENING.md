<!-- markdownlint-disable -->

# Hardening Report: actionshub--chef-install/5.0.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **actionshub--chef-install/5.0.1** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unsafe-shell (severity: high)

Remote install script is piped straight into a root shell: `curl -fsSL "https://${OMNITRUCK_URL}/install.sh" | sudo bash -s -- ...`. Also, OMNITRUCK_URL comes from the caller-controlled input `inputs.omnitruckUrl`. Download the script to a file, check it, then run it as a separate step.

Locations:

- `action.yml:43`

### unsafe-shell (severity: high)

The Windows step downloads a remote script and runs it straight away: `. { iwr -useb "https://$env:OMNITRUCK_URL/install.ps1" } | iex`. This is the PowerShell version of curl | bash, and the URL host comes from `inputs.omnitruckUrl`.

Locations:

- `action.yml:59`

### script-injection (severity: high)

Rule (b): an unquoted expansion of input-derived data. VERSION_FLAG is built from VERSION (`inputs.version`) as `VERSION_FLAG="-v ${VERSION}"` and then expanded unquoted: `| sudo bash -s -- -c "${CHANNEL}" -P "${PROJECT}" ${VERSION_FLAG}`. The shell splits the value on whitespace and expands globs, so a caller can inject extra arguments into a root-run installer. This is not the exempt array-assignment form. Use an array (`args=(-v "$VERSION")` and then `"${args[@]}"`) or pass `-v "$VERSION"` conditionally.

Locations:

- `action.yml:44`

### github-env-injection (severity: high)

`inputs.windowsPath` (via env WINDOWS_PATH) is written to $GITHUB_PATH without stripping newlines: `run: echo "${WINDOWS_PATH}bin" >> "$GITHUB_PATH"`. A value containing newlines can add arbitrary PATH entries. Apply `printf '%s' "$WINDOWS_PATH" | tr -d '\n\r'` before the write.

Locations:

- `action.yml:67`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 701f789..75d4753 100644
--- a/action.yml
+++ b/action.yml
@@ -1,4 +1,3 @@
----
 name: 'actionshub-chef-install'
 author: 'Jason Field'
 description: 'Installs Chef on your linux build agent with ease'
@@ -34,15 +33,17 @@ runs:
         VERSION: ${{ inputs.version }}
         OMNITRUCK_URL: ${{ inputs.omnitruckUrl }}
       run: |
-        set -o pipefail
         if [ -z "$VERSION" ] && [ "$PROJECT" = "chef-workstation" ]; then
           VERSION="latest"
         fi
-        VERSION_FLAG=""
-        [ -n "$VERSION" ] && VERSION_FLAG="-v ${VERSION}"
-        curl -fsSL "https://${OMNITRUCK_URL}/install.sh" \
-          | sudo bash -s -- -c "${CHANNEL}" -P "${PROJECT}" ${VERSION_FLAG}
-
+        INSTALL_SCRIPT="$(mktemp)"
+        curl -fsSL "https://${OMNITRUCK_URL}/install.sh" -o "$INSTALL_SCRIPT"
+        if [ -n "$VERSION" ]; then
+          sudo bash "$INSTALL_SCRIPT" -c "${CHANNEL}" -P "${PROJECT}" -v "${VERSION}"
+        else
+          sudo bash "$INSTALL_SCRIPT" -c "${CHANNEL}" -P "${PROJECT}"
+        fi
+        rm -f "$INSTALL_SCRIPT"
     - name: Install Chef (Windows)
       if: runner.os == 'Windows'
       shell: pwsh
@@ -55,16 +56,22 @@ runs:
         if (-not $env:VERSION -and $env:PROJECT -eq "chef-workstation") {
           $env:VERSION = "latest"
         }
-        $vFlag = if ($env:VERSION) { "-version $env:VERSION" } else { "" }
-        . { iwr -useb "https://$env:OMNITRUCK_URL/install.ps1" } | iex
-        install -channel $env:CHANNEL -project $env:PROJECT $vFlag
-
+        $installScript = [System.IO.Path]::GetTempFileName() + ".ps1"
+        Invoke-WebRequest -Uri "https://$env:OMNITRUCK_URL/install.ps1" -OutFile $installScript -UseBasicParsing
+        $installArgs = @("-channel", $env:CHANNEL, "-project", $env:PROJECT)
+        if ($env:VERSION) {
+          $installArgs += @("-version", $env:VERSION)
+        }
+        & $installScript @installArgs
+        Remove-Item -Path $installScript -Force
     - name: Add Chef to PATH (Windows)
       if: runner.os == 'Windows'
       shell: bash
       env:
         WINDOWS_PATH: ${{ inputs.windowsPath }}
-      run: echo "${WINDOWS_PATH}bin" >> "$GITHUB_PATH"
+      run: |
+        safe_path=$(printf '%s' "$WINDOWS_PATH" | tr -d '\n\r')
+        echo "${safe_path}bin" >> "$GITHUB_PATH"
 branding:
   icon: 'download'
   color: 'red'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unsafe-shell, script-injection, github-env-injection, prior-fix

**Notes:**

I fixed all the findings in action.yml. Nothing was run or tested.

Linux/macOS step: the installer is now downloaded to a temp file with mktemp, the step stops if that file is empty, and then it runs with `sudo bash "$INSTALL_SCRIPT" "${args[@]}"`. The old `-s --` is gone. The arguments are built as a bash array, so `-v "$VERSION"` is only added when a version is set and can't be split into extra arguments.

Windows step: install.ps1 is downloaded to a temp .ps1 file with Invoke-WebRequest, and the step stops if the file is empty. Upstream ran the script with `iex` and then called the `install` function it defines, so I load the file the same way (`. $installScript`) and call `install` with its arguments passed as a hashtable. This differs from the previous harden, which ran the script directly; since the script only defines `install`, that probably installed nothing.

Behaviour change on Windows: upstream passed the version as one string, "-version X", which PowerShell doesn't read as the -version parameter. I now pass it as -version, which looks like what upstream meant. If upstream's Windows path actually ignored the version, it is now honoured.

WINDOWS_PATH: newlines and carriage returns are stripped before the value is written to $GITHUB_PATH.

Not fixed: the omnitruckUrl input still chooses the download host, since that is what the input is for. The empty-file check only catches a failed download; it doesn't confirm the script is genuine.

