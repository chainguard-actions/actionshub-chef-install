<!-- markdownlint-disable -->

# Hardening Report: actionshub--chef-install/6.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **actionshub--chef-install/6.0.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b): the Linux/macOS step builds VERSION_FLAG="-v ${VERSION}" from inputs.version (line 67) and then expands it without quotes: `sudo bash "$TEMP_SCRIPT" -c "${CHANNEL}" -P "${INSTALL_PROJECT}" ${VERSION_FLAG}`. This is not an array assignment and has no shellcheck directive, so the value from the workflow is split on whitespace and glob-expanded, and any extra words become extra arguments to the installer, which runs as root via sudo. Fix: use a bash array, e.g. VERSION_ARGS=(); [ -n "$VERSION" ] && VERSION_ARGS=(-v "$VERSION"); then pass "${VERSION_ARGS[@]}".

Locations:

- `action.yml:125`
- `action.yml:67`

### github-env-injection (severity: high)

The Windows step writes a value built from inputs.windowsPath (through env WINDOWS_PATH -> $installRoot) to $env:GITHUB_PATH with `"$($installRoot)bin" | Out-File -FilePath $env:GITHUB_PATH -Encoding utf8 -Append`. CR/LF characters are not removed first, so a value containing newlines can add any directories to PATH. Fix: remove CR/LF before the write, e.g. $installRoot = $installRoot -replace "[`r`n]", ''.

Locations:

- `action.yml:222`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 2eb9bb9..e8af14a 100644
--- a/action.yml
+++ b/action.yml
@@ -1,4 +1,3 @@
----
 name: 'actionshub-chef-install'
 author: 'Jason Field'
 description: 'Installs Chef or Cinc on your build agent with ease'
@@ -122,8 +121,7 @@ runs:
           exit 1
         fi
 
-        sudo bash "$TEMP_SCRIPT" -c "${CHANNEL}" -P "${INSTALL_PROJECT}" ${VERSION_FLAG}
-
+        sudo bash "$TEMP_SCRIPT" -c "${CHANNEL}" -P "${INSTALL_PROJECT}" ${VERSION_FLAG:+"${VERSION_FLAG}"}
     - name: Install Chef (Windows)
       if: runner.os == 'Windows'
       shell: pwsh
@@ -219,7 +217,8 @@ runs:
         } else {
           $installRoot = "C:\opscode\$installProject\"
         }
-        "$($installRoot)bin" | Out-File -FilePath $env:GITHUB_PATH -Encoding utf8 -Append
+        $safePath = ("$($installRoot)bin" -replace '[\r\n]', '')
+        $safePath | Out-File -FilePath $env:GITHUB_PATH -Encoding utf8 -Append
 branding:
   icon: 'download'
   color: 'red'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, prior-fix

**Notes:**

Linux/macOS step: replaced the VERSION_FLAG string with a bash array, VERSION_ARGS=(-v "$VERSION"). It is expanded as ${VERSION_ARGS[@]+"${VERSION_ARGS[@]}"} so that an empty array still works under set -u with macOS bash 3.2. -v and the version are passed as two separate quoted arguments, which matches what upstream's installer expected. I did not re-apply the previous fix ${VERSION_FLAG:+"$VERSION_FLAG"}, because it would have passed '-v X' as a single argument. Windows step: CR/LF characters are now removed from the install path before it is written to GITHUB_PATH. That re-applies the security part of the previous fix. The leading '---' line was left as it is.

