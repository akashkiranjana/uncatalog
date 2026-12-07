# Install Uncatalog (Windows)

Uncatalog is **portable**: no installer, no account, no administrator rights, no background service, and no network connection required.

**Requirement:** Windows 11 (64-bit) and a folder you can write to.

## 1. Download

Choose one ZIP from the official GitHub Release. Both contain the same Uncatalog features and neither installs anything.

Always get the current release from [the Uncatalog website](https://uncatalog.akashkiranjana.com/) or [official GitHub Releases](https://github.com/akashkiranjana/uncatalog/releases/latest). This guide uses V1.0 filenames as examples; a later release will have a different version number. Use the filenames and checksum list from the release you actually download.

| Download | Choose it when | What it includes |
|---|---|---|
| `Uncatalog-Windows-x64-v1.0.0.zip` | Recommended for most Windows 11 PCs | Uncatalog and the WebView2 runtime already available on Windows |
| `Uncatalog-Windows-x64-SelfContained-v1.0.0.zip` | WebView2 is missing, blocked by IT policy, or the computer must stay offline | The same app plus its own private WebView2 runtime |

Start with the standard ZIP. If it opens, that is the right package. If it says WebView2 is unavailable, use the self-contained ZIP. It is larger because it carries the extra runtime beside the app. It does not install the runtime system-wide.

### No command or Installed Apps check is needed

Extract the standard ZIP and open `uncatalog.exe`. If it opens normally, keep using it. You do not need to search Windows Installed Apps for WebView2, run PowerShell, or install development software. WebView2 may be available even when it is not listed where you expect.

If the app specifically reports a missing WebView2 runtime, close it, extract the self-contained ZIP into a separate folder, and open that copy. Keep its `WebView2` folder beside `uncatalog.exe`. This package includes the runtime locally and does not install it for the whole computer.

If either edition is blocked by your organization's application policy, ask IT for approval. A portable package does not bypass that policy. For other errors, use the troubleshooting section instead of assuming the runtime is the cause.

## 2. Verify the download (optional, recommended)

This check helps confirm that your ZIP matches the file published for that release and was not damaged or changed during download. It is optional, does not install anything, and is not an antivirus scan or a guarantee that software is safe.

1. Download the ZIP and `SHA256SUMS.txt` from the **same GitHub Release**. The standard and self-contained ZIPs have different hashes.
2. In File Explorer, open the folder where you saved the ZIP, usually **Downloads**.
3. Right-click the downloaded ZIP and choose **Copy as path** (or **Show more options**, then **Copy as path**).
4. Open the Windows Start menu, type **PowerShell**, and open **Windows PowerShell**. Administrator access is not needed.
5. Type `Get-FileHash `, paste the copied path, then type ` -Algorithm SHA256` and press Enter. Keep the quotation marks around the path. For example:

```powershell
Get-FileHash "C:\Users\YourName\Downloads\Uncatalog-Windows-x64-v1.0.0.zip" -Algorithm SHA256
```

6. Open `SHA256SUMS.txt` in Notepad. Find the line with the **exact ZIP filename** you downloaded.
7. Compare its long hexadecimal value with the **Hash** shown in PowerShell. Uppercase and lowercase letters mean the same thing; all the characters must otherwise match. You do not need to send the value anywhere.

If the values differ, do not run that copy. Download it again from the official release and repeat the check. If the filename contains a later version, use that actual path in the command, not the V1.0 example above.

## 3. Extract and run

1. Right-click the ZIP → **Extract All…** to a normal writable folder, for example `C:\Tools\Uncatalog` or `D:\Uncatalog`.
   Avoid `Program Files` (not writable) and do not run the app from inside the ZIP preview.
2. Open the extracted folder and double-click **`uncatalog.exe`**. If you downloaded the Self-contained ZIP, keep the `WebView2` folder next to `uncatalog.exe` (do not move `uncatalog.exe` out by itself).
3. Try the included `Workforce-demo.catalog` (synthetic data) to see how it works.

### Windows SmartScreen warning

Early releases may be unsigned, so Windows may show *"Windows protected your PC"*. If you downloaded from the official release page and the hash matches, choose **More info → Run anyway**. (If the ZIP is marked "blocked", right-click it → Properties → **Unblock** before extracting.)

## Where your data lives

Everything stays beside the app, in the folder you extracted:

| What | Where |
|---|---|
| Working data and session history | `Uncatalog Data\` (changeable in Workspace settings) |
| Exports | The output folder you choose |
| Your original catalog files | Never modified |

## Update

Updating Uncatalog replaces the app files. Your sessions, comparison history, and workspace settings live in `Uncatalog Data\` and stay separate.

1. Close Uncatalog.
2. Download the new ZIP and extract it into a **new** folder. Do not extract over the old folder.
3. Start the new app. Open **Workspace settings** and choose your existing `Uncatalog Data\` folder. You can also copy that folder beside the new app before opening it.
4. Check that your Recent sessions are present.
5. Delete the old **app** folder only after you are happy with the update. Keep `Uncatalog Data\`.

If an update needs to change the local session database, Uncatalog makes a copy first in `Uncatalog Data\backups\`. Your original archives and completed exports are not changed.

For a fuller explanation, see [UPDATING.md](UPDATING.md).

## Uninstall

Close the app and delete the folder. There is nothing in the registry and no services to remove.

## Troubleshooting

| Problem | Fix |
|---|---|
| Error about WebView2 on launch | Use the self-contained ZIP, or ask IT to install Microsoft Edge WebView2 Runtime. |
| App won't start from the ZIP | Extract the whole ZIP first. |
| "Access denied" / can't write data | Move the folder out of `Program Files` or a read-only/network location. |
| SmartScreen blocks the file | See above; verify the hash first. |
| More help | See the [FAQ](FAQ.md) or open a support issue. |
