# Uncatalog

**Recover the useful parts of Oracle BI Publisher and Presentation Catalog archives—locally.**

Uncatalog is a Windows desktop utility for inspecting local archive files, reviewing their contents and security context, and exporting only the components you choose. It is built for teams that need to recover SQL, report assets, templates, sample data, OTBI content, and audit evidence without uploading enterprise archives to a cloud service.

> Your archives stay on your machine. Uncatalog does not require an Oracle connection, account, or AI service.

## Download

Read the [illustrated user guide (PDF)](USER_GUIDE.pdf) for the complete workflow, screenshots, maintenance instructions, and optional download verification. It is also included in both portable ZIPs. Its revision history identifies the release covered; always use the current version listed on the website or Releases page.

Download the latest Windows portable ZIP from [Releases](../../releases/latest). Extract the entire ZIP to a writable folder, then open `uncatalog.exe`.

There is no installer and no background service. The small package requires the Microsoft Edge WebView2 Runtime already present on many Windows systems. A self-contained package is provided with releases when a local WebView2 Runtime is unavailable.

## What it helps with

- Inspect `.catalog`, `.xdmz`, `.xdoz`, `.xdrz`, `.xssz`, and `.xsbz` archives locally.
- Recover and preview selected dataset SQL, Value Set SQL, report templates, sample data, definitions, translations, OTBI content, and supporting files.
- Preserve archive structure, merge selected archive hierarchies, or export to organized flat folders.
- Review observed catalog ACL context, parent comparisons, and local review decisions without modifying Oracle.
- Produce Excel reports with export provenance and selected-object security context.
- Keep original archives untouched and verify that they remain unchanged while they are inspected.

## Before you begin

- **Platform:** Windows x64
- **Privacy:** archive contents, paths, SQL, templates, and security context remain local.
- **Input only:** Uncatalog does not write back to an Oracle environment or create deployable Oracle archives.
- **Support boundary:** it presents observed direct ACL and XML policy context; it does not calculate final effective Oracle access.

See [Getting started](GETTING_STARTED.md) for first-run steps and [Privacy](PRIVACY.md) for the local-processing commitment.

## Compatibility and troubleshooting

See the [compatibility guide](COMPATIBILITY.md) for supported archive inputs, Windows and WebView2 requirements, and the current support boundaries. If something does not start or an archive cannot be inspected, begin with [Troubleshooting](TROUBLESHOOTING.md).

## Common questions

[FAQ](FAQ.md) covers local processing, original-archive safety, security-audit scope, large-archive timing, and the kinds of information that are safe to include in a support request.

## Screenshots

Product screenshots will accompany the first public release. They will show the inspection and selection workspace, export-layout preview, and the independent Security audit view using non-sensitive sample data.

## Support and feedback

Use [GitHub Issues](../../issues) for reproducible bugs and compatibility requests. Please remove archive contents, credentials, user identifiers, and sensitive catalog paths before posting.

For known behavior and release history, see [Releases](../../releases) and [Support](SUPPORT.md).

## Acknowledgements

Uncatalog is built with open-source libraries and platform components. See [Acknowledgements](ACKNOWLEDGEMENTS.md) for third-party notices and release-specific attribution.

## Project availability

This repository is the public home for Uncatalog downloads, documentation, release notes, and support. The desktop application is distributed as a free Windows utility. Source availability is reviewed as product adoption, community needs, and the long-term support model evolve; no specific source-release commitment is made here.

Uncatalog is an independent tool and is not affiliated with or endorsed by Oracle.
