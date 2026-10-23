# Frequently asked questions

## Does Uncatalog upload my archive or connect to Oracle?

No. Inspection, preview, security review, and export run locally. Uncatalog does not require Oracle credentials, an Oracle connection, or an AI service.

## Are my original archives changed?

No. Uncatalog stages local working data and writes exports to the folder you choose. It does not modify original archives.

## What does Security audit mean?

It shows observed ACL and XML policy context stored in the inspected archive. Parent comparison highlights differences from the selected baseline or nearest-parent default. It does not calculate final effective access in Oracle, so use it as audit evidence rather than an authorization decision.

## Why can inspection or security review take a while?

Large or densely structured archives require local decompression, interpretation, indexing, and security-context preparation. The app remains responsive where possible and reports progress; avoid repeatedly starting the same action while it is in progress.

## What happens if I stop inspection or export?

The session is shown as partial. You can resume or re-inspect as appropriate. Original archives stay unchanged. A partial export should be treated as incomplete until you run the export again successfully.

## What should I include in a support issue?

Include the Uncatalog version, Windows version, archive extension, expected result, actual result, and sanitized error text. Do not attach enterprise archives, SQL, names, email addresses, ACL entries, credentials, or unredacted paths.
