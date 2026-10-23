# Troubleshooting

## Windows blocks the preview application

Preview builds may be unsigned and Windows SmartScreen can ask for confirmation. Confirm that the ZIP came from the official [Releases](../../releases) page, compare its SHA-256 checksum with the release notes, then make your own decision about whether to run it.

## The application does not open

1. Extract the entire ZIP to a writable folder. Do not run `uncatalog.exe` from the ZIP preview.
2. Ensure the folder is not read-only and that endpoint protection has not quarantined the executable.
3. Install the Microsoft Edge WebView2 Runtime, or use the matching self-contained package when one is available on the release.
4. Include the Windows version and any displayed error text in a sanitized support report.

## A large archive takes time to inspect

Inspection work is local. Archive size, compression, number of components, and metadata/security complexity all affect duration. Keep Uncatalog open until the progress panel reports completion. You can stop a run; a stopped or failed run is marked as partial and can be resumed or re-inspected from the session.

## An archive does not inspect

Check that the extension is listed in [Compatibility](COMPATIBILITY.md), that the original archive can be read, and that there is enough free space in the configured workspace staging folder. Do not share the archive itself. Open a compatibility request with the extension, a redacted error, and a synthetic or sanitized description of the archive structure.

## Output or session cleanup

Exports are written only to the chosen destination. Workspace settings can remove temporary staging data or remove an entire local session. Session removal clears its local records and associated workspace data; it does not modify originals or already exported folders.

## Before reporting a problem

Read [Support](SUPPORT.md). Remove catalog paths, SQL, identities, ACL entries, and business content from screenshots and logs before posting.
