# Privacy and local processing

Uncatalog is designed to process archive data on the computer where you run it.

## What stays local

The application does not need an Oracle connection, account, cloud storage, or AI service for its core workflow. Archive files, extracted payloads, SQL, templates, paths, user identifiers found inside archives, and observed security context are processed and stored locally in the workspace you choose.

## What Uncatalog does not do

- It does not upload archive contents to a hosted Uncatalog service.
- It does not execute recovered SQL.
- It does not modify the original archive files.
- It does not write changes back to Oracle.
- It does not include mandatory product telemetry in the core desktop workflow.

## Your responsibilities

Export reports and manifests can contain source paths, component names, hashes, and security context. Treat them as enterprise records and store or share them according to your organization’s policies.

When requesting support, never attach real archives, credentials, production SQL, personal information, or unredacted security data to a public issue.
