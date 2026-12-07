# FAQ and troubleshooting

## What does “Catalogs need attention” mean?

Uncatalog could not verify one or more archives safely enough to include their contents. It leaves originals unchanged and continues with archives that were verified successfully.

Use **Export issue report** on the inspection screen to save the archive name, status, and message. Review the CSV before sharing it because it can include local source paths.

## Why might an archive fail inspection?

An inspection error does not necessarily mean that an archive is damaged. Oracle exports vary across product generations and export paths. A valid archive can use a variation that this release cannot yet recognize safely.

| Message or situation | What to do |
| --- | --- |
| Unsupported catalog version | Use the current Uncatalog release, then report the example if it still fails. |
| Truncated record or corruption message | Obtain a fresh authorized copy or re-export it. Report the repeatable problem if it continues. |
| Invalid legacy metadata or no recoverable content | Keep the original file and report a sanitized, shareable example if possible. |
| Interpretation warning | Check the original definition before relying on the recovered interpretation. |

Do not rename, edit, decompress, or repair the original archive before reporting it.

## How do I report an unsupported archive?

1. Reproduce the issue with the current release.
2. Export and review the issue report; redact confidential paths.
3. Open the project’s catalog compatibility issue template. Include the app version (shown at the bottom of the sidebar or in **Workspace settings**), Windows version, archive type, message, and expected result.
4. Share only a small sanitized sample that you are authorized to provide.

Catalogs can contain query text, report names, paths, sample data, configuration, and customer information. Never attach a production or customer archive to a public issue.

## Where can I report a problem or suggest an improvement?

Use the Uncatalog GitHub Issues page. Choose the catalog compatibility report for an archive that will not inspect, or request an improvement for an idea. Include your app version, Windows version, archive type, and the exact message you saw. See [SUPPORT.md](SUPPORT.md) for a safe reporting checklist.

## Can I compare older and newer runs?

Yes. **Compare** uses retained local session manifests to identify new, missing, moved, and updated objects, plus separately recorded access changes. Removing temporary files keeps a session available for comparison; removing it from history does not.

## Will updating Uncatalog remove my history?

No. Extract the new ZIP into a new app folder and keep using the same `Uncatalog Data\` workspace. It contains saved sessions and comparison history. If the new version needs a database update, Uncatalog creates a backup in `Uncatalog Data\backups\` first. See [UPDATING.md](UPDATING.md) for the steps.

## Does Uncatalog upload, execute, or modify my files?

No. It processes selected archives locally, does not execute recovered SQL, templates, XML, or configuration files, and does not modify the originals.

## Why is Security Audit or permission comparison empty?

For Security Map, Audit Excel, and permission comparisons to show access entries, the archive must have been exported from Oracle BI with **permissions included**. If permissions were excluded when saving the archive, Uncatalog still recovers and compares catalog objects, but no access entries will be present.
