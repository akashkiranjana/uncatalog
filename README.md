# Uncatalog

Start with the [illustrated user guide (PDF)](USER_GUIDE.pdf) or download the latest release from the **[official Uncatalog website](https://uncatalog.akashkiranjana.com/)** or [GitHub Releases](https://github.com/akashkiranjana/uncatalog/releases).

**Free, offline Windows utility for Oracle Fusion BI Publisher and OTBI `.catalog` archives.**

Uncatalog opens `.catalog`, `.xdmz`, `.xdoz`, `.xdrz`, `.xssz`, and `.xsbz` archives locally—recovering SQL queries, XML data models, RTF/XSL/eText templates, subtemplates, stylesheets, translations, and OTBI objects. It also scans recursive OTBI dashboard dependencies, generates selectively rewritten custom dashboard `.catalog` files, exports security audit Excel workbooks, and compares two catalog runs.

![Uncatalog](screenshots/02-preview.jpg)

## Why

Years of reports sit in archives nobody can search. Uncatalog recovers what you need without an Oracle connection.

## Highlights

- **Recover**: Extract SQL, XML data models, RTF/XSL/eText templates, subtemplates, stylesheets, sample data, translations, and OTBI objects.
- **Map OTBI dashboard dependencies**: Recursively scan dashboard layouts, pages, analyses, prompts, saved filters, and action links (cycle-safe) and export a dependency CSV highlighting supplied vs. missing references.
- **Rewrite custom OTBI dashboards**: Select only the objects you want to customize, choose custom subfolders and names, and export a ready-to-upload custom dashboard `.catalog` plus `rewrite-mapping.csv` while keeping unselected links pointed to original seeded paths.
- **Organize**: Preserved, merged, or organized flat layouts, with no silent overwrites.
- **Audit**: A Security Map of access context recorded in the archive, plus an Excel security audit workbook.
- **Compare**: See what changed (new, missing, moved, updated, and permission changes) between two inspections.
- **Local and private**: No uploads, no account, no cloud, no AI, no telemetry. Originals are never modified.
- **Portable**: Download, unzip, and run. No installer or administrator rights.

## Download

Choose the standard or self-contained portable ZIP from the official GitHub Release. See [INSTALL.md](INSTALL.md) to choose the right package before running it.

The standard ZIP uses Microsoft Edge WebView2 Runtime already available on most Windows 11 PCs. The self-contained ZIP includes a private copy for machines where it is missing or unavailable.

Requires Windows 11 64-bit.

## Documentation

- [Install guide](INSTALL.md)
- [Updating Uncatalog](UPDATING.md)
- [User guide](USER_GUIDE.md)
- [FAQ and troubleshooting](FAQ.md)
- [Privacy notice](PRIVACY.md)
- [How release and adoption measures work](MEASUREMENT.md)
- [Download verification](VERIFY_AND_TRUST.md)

## Support

Open an [issue](https://github.com/akashkiranjana/uncatalog/issues) for a bug, unsupported archive, or improvement idea. **Never attach production or customer archives.** Use the synthetic demo or a sanitized sample. See [SUPPORT.md](SUPPORT.md) for what to include and how to report a security issue privately.

## License

Uncatalog is free proprietary software, not open source. See [LICENSE.txt](LICENSE.txt) and the included third-party notices.

Not affiliated with or endorsed by Oracle. Oracle and BI Publisher are trademarks of Oracle Corporation.
