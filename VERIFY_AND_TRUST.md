# Verify Uncatalog and Get It Approved at Work

Uncatalog is portable: no installer, no admin rights, no services, no registry entries, no network access. This page helps you verify a download and helps IT teams evaluate it.

## 1. Verify your download (optional, recommended)

This optional check confirms that the downloaded ZIP matches the published release file. It helps detect an incomplete or changed download; it does not replace antivirus checks or your organization's approval process. See **Verify the download** in [INSTALL.md](INSTALL.md) for the full beginner steps, including opening PowerShell and copying the local file path.

1. Download the current version from the [Uncatalog website](https://uncatalog.akashkiranjana.com/) or [official Releases](https://github.com/akashkiranjana/uncatalog/releases/latest) page. V1.0 is an example in this guide, not a promise that it is still the latest.
2. Open PowerShell and check the ZIP's SHA-256 hash against the matching filename in `SHA256SUMS.txt` from the same release. Replace the example with your downloaded file's path:
   ```powershell
   Get-FileHash "C:\Users\YourName\Downloads\Uncatalog-Windows-x64-v1.0.0.zip" -Algorithm SHA256
   ```
3. Optionally verify the build attestation (proves the ZIP was built by the project's GitHub workflow):
   ```powershell
   gh attestation verify .\Uncatalog-Windows-x64-v1.0.0.zip --repo akashkiranjana/uncatalog
   ```
4. Optionally upload the ZIP to [VirusTotal](https://www.virustotal.com). Links to scan results for each release are in the release notes.

## 2. Why Windows may warn you

The early releases are **not code-signed** (certificates cost money and are optional for freeware). Because the file is new and unsigned, Windows SmartScreen shows *"Windows protected your PC"* and a few antivirus engines can flag it as "unknown" or, rarely, as a false positive. Unsigned, rarely-downloaded executables get this treatment regardless of content. Signing is planned once the project can fund it.

If the hash matches the official release: **More info → Run anyway**, or right-click the ZIP → Properties → **Unblock** before extracting.

## 3. Information for IT and security teams

| Question | Answer |
|---|---|
| Installer / admin rights? | None. Extract and run. |
| Network access? | None. Block it at the firewall to confirm. |
| Services, drivers, startup entries, registry writes? | None. |
| Where does it write? | Its own folder (`Uncatalog Data`) and user-chosen export folders. |
| Does it modify input files? | No. Source hashes are checked before and after reading. |
| Does it execute content from archives? | No. |
| Runtime dependency | The standard ZIP uses Microsoft Edge WebView2, installed on most Windows 11 PCs. The self-contained ZIP carries a private runtime beside the app. |
| Packers / obfuscators / self-extractors? | None. The app is a standard Windows executable inside a ZIP. |
| Third-party licences | `THIRD-PARTY-LICENSES.txt` |

Allow-listing options: by file hash (from `SHA256SUMS.txt`), or by approved folder path in AppLocker/WDAC. Hashes change on each release.

## 4. If your antivirus flags it

1. Confirm the hash matches the official release.
2. Report a false positive to your vendor. For Microsoft Defender: <https://www.microsoft.com/wdsi/filesubmission>.
3. Open a support issue with the vendor name, detection name and version. We submit false positives to vendors for each release.
