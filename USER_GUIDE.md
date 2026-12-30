# Uncatalog User Guide

Uncatalog opens Oracle BI Publisher and OTBI archives on your Windows computer. It helps you find SQL, templates, definitions, and recorded security context. Nothing is uploaded and no Oracle connection is needed.

## Why Uncatalog exists

You may remember a query you tuned carefully, a template you built from scratch, or sample XML that made a difficult report test possible. That work can be hard to find again inside a collection of old catalogs.

Uncatalog turns the content in your archives into material you can browse, review, and reuse. Inspect several catalogs together, choose useful components, and export them as a local reference library. Compare snapshots when something changes, or review the access evidence recorded in an archive.

This is a deterministic local tool. It does not need an LLM, an agent, a prompt, or an Oracle connection to process your files. Its purpose is to help developers recover the value in work they have already done and build their own reference libraries and workflows around it. You decide what to keep and how to use it. Recovered content still needs validation before reuse in another environment.

## What Uncatalog helps you achieve

| Task | What Uncatalog helps you do | Result to expect |
|---|---|---|
| Recover useful work | Extract dataset SQL, templates, data-model definitions, OTBI content, translations, sample data, and other supplied files from compatible archives. | A local, browseable reference library you can validate and reuse. |
| Curate an export | Search, preview, select, and export only the components you need. Choose a preserved, merged, or organized-flat layout. | A traceable local output folder with an Excel export report. |
| Review recorded access | Read catalog ACL evidence, compare it with a parent or saved reference, and record local review decisions. | A Security Audit workbook for offline review. It is evidence, not a calculation of effective Oracle access. |
| Compare snapshots | Compare two retained inspections to identify new, missing, updated, moved, and recorded access changes. | A comparison view and review workbook that explain what changed between two local snapshots. |
| Plan a dashboard customization | Map supplied and missing OTBI dependencies, select the objects you intend to own, and keep every other reference pointed to the seeded object. | A custom dashboard catalog and rewrite mapping to test in a non-production Oracle BI environment. |
| Retain local history safely | Reopen inspections and comparisons, change workspace settings, or remove only temporary files when you no longer need them. | A local history that you control; original catalogs and completed exports are retained. |

Uncatalog is designed to make the review and preparation work faster. It does not replace testing in Oracle BI, source control, approval processes, or environment-specific security review.

## Start here: no installation

Use Windows 11, 64-bit. Download and extract the whole portable ZIP into a writable folder. Start with the standard ZIP; it uses Microsoft Edge WebView2 already present on most Windows 11 PCs. Use the larger self-contained ZIP if that runtime is unavailable. Both provide the same app features. Follow your organization's approval requirements for running downloaded applications.

Open `uncatalog.exe` from the extracted folder. If the standard edition works, you are ready. There is no need to run commands or find WebView2 in Installed Apps. If Uncatalog specifically reports a missing WebView2 runtime, try the self-contained edition in a separate folder with its `WebView2` folder beside the app. Choose a writable workspace and retain it when upgrading. This PDF contains the main usage and maintenance instructions; the accompanying documents provide additional download, trust, support, and privacy information.

The screenshots in this guide come from the five sanitized product recordings. Counts, catalog names, and access entries are examples from those inspections. Your results depend on what your archives contain.

Screenshots and filenames are examples. Get the current release from the [Uncatalog website](https://uncatalog.akashkiranjana.com/) or [official GitHub Releases](https://github.com/akashkiranjana/uncatalog/releases/latest). Use the version and filenames shown there when downloading or checking a hash. See Revision history for the release covered by this edition of the guide.

## Find your task

- [Inspect an archive](#quick-start-5-minutes)
- [Find and select components](#finding-and-selecting-components)
- [Choose an output layout](#output-layouts)
- [Review access](#security-map-and-audit)
- [Read the audit workbook](#reading-the-security-audit-workbook)
- [Compare snapshots](#compare-sessions)
- [Plan a safe OTBI dashboard customization](#customizing-otbi-dashboards-custom-catalog)
- [Manage storage and history](#sessions-and-cleanup)
- [Check for updates or send feedback](#updates-and-feedback)

## What it opens

`.catalog`, `.xdmz`, `.xdoz`, `.xdrz`, `.xssz`, and `.xsbz` archives, either by picking individual files or by using **Scan folder**, which walks all subfolders recursively, skips symlinks and your Uncatalog workspace folder, and lists every matching archive before inspection starts.

## What it does *not* do

- It doesn't connect to Oracle, run SQL, render reports, or evaluate effective Oracle permissions.
- Standard component exports are **reference material**. Original files are never modified.
- The separate **Custom catalog** workflow can create a `.catalog` for Oracle BI. It only rewrites the selected supplied dashboard objects and must be validated in a non-production environment before promotion.

## Quick start (5 minutes)

1. Launch `uncatalog.exe` from the extracted app folder. The **Add archives** stage offers two ways to choose your inputs.

![Step 1: Choose archive files and Scan a folder on the start screen](screenshots/13-add-options.jpg)

2. Use **Choose archive files** to select a file such as `Reports.catalog`, or use **Scan a folder** to find supported archives in that folder and its subfolders. Review the discovered files. A general `.zip` file is not a supported input; use one of the archive formats listed above.

![Step 2: Selecting a folder to scan](screenshots/14-scan-folder.jpg)

3. Check the selected archive list, then click **Inspect archives**. Progress and elapsed time are shown. Wait for the verification result before selecting components.

![Step 3: Review selected inputs and start inspection](screenshots/01-archives.jpg)

4. Select the categories or individual components you want. Use search and Type to narrow the list. Click a component to preview readable content such as SQL or XML; previewing it does not select it.

![Step 4: Select and preview the recovered components](screenshots/02-preview.jpg)

5. Choose **Continue to export**. Select a layout, choose the output folder, check **Your output**, then click **Export components**.

![Step 5: Choose the layout and destination, then export](screenshots/03-layouts.jpg)

6. When the export finishes, choose **Open output** and inspect the files. The output also includes an Excel export report connecting files to their source.

![Step 6: Browse the exported files](screenshots/16-export-result.jpg)

## Choosing what to export

Recovered content is grouped into categories such as data-model SQL, report templates, translations, sample data, definitions and OTBI objects. Select whole categories or individual items. Selecting a few components never skips verification of the whole archive.

## Finding and selecting components

An archive is the file you opened. A catalog object is a report, data model, analysis, or folder inside it. A component is an individual recovered file, such as one report template or one dataset query. One object can contribute several components, so component counts need not equal object counts.

Use **Choose archive files** for specific files, or **Scan a folder** to discover supported files below a folder. Review the proposed inputs before inspecting. Multiple catalogs can be inspected in one session. The resulting list is a local collection, not a connection to the source Oracle pod.

During inspection, the progress area identifies the current operation. **Stop** requests cancellation; wait for the app to settle before resuming or starting another operation. A successful verification means the app could process the archive. It does not certify that a recovered query runs or that a report renders correctly in Oracle.

The selection screen has several controls with different purposes:

| Control | Use |
|---|---|
| Category chips | Select or deselect a category for export. Counts show recovered components. |
| Search box and Type dropdown | Narrow the displayed component list. Filtering alone does not select files. |
| Select filtered | Select the components matching the active filters. Review the total selection before continuing. |
| Clear filtered | Deselect matching components. Selections outside the active filter can remain. |
| Component checkbox | Include or exclude an individual component. |
| Component row | Open its preview. Previewing a file does not select it. |
| Copy in the preview | Copy the displayed text for reference. Use an export for the complete file. |
| Continue to export | Choose the output layout and destination for the current selection. |

For a clean selection, remove search and type filters before clearing or reviewing the whole list. A selected item remains selected when a different filter hides it. Preview may be unavailable for binary templates or images; export those files and open them with an appropriate application.

| Category | What to expect |
|---|---|
| SQL queries | Dataset SQL recovered from compatible data-model definitions. Validate it in your own environment. |
| Value Set SQL | A focused selection of recovered value-set queries where recognized. It can overlap the SQL selection rather than represent extra files. |
| OTBI content | Analysis, dashboard, prompt, and related definitions when present. These are not automatically converted to database SQL. |
| Report templates / Subtemplates | Reusable report layouts and shared template material included in the archive. |
| Translation XLIFF | Translation files when supplied. A zero count means none was recovered. |
| Sample data | Sample XML or data included with the report, not newly generated test data. |
| Original definitions | Recovered object definitions for reference and further inspection. |
| Supporting assets | Other included files such as images, configuration, or stylesheets. |

Only files present in the exported archive can be recovered. An item hidden in Oracle navigation may still be present in an archive, but Uncatalog does not currently provide a separate hidden-object indicator or recover content omitted from that archive.

You can rename a session using the edit control beside its name. Recent sessions lets you return to an inspection; hover a truncated label for the full name and a status dot for its status. The compact time uses local time in `YYYYMMDD_HHMM` format.

## Output layouts

![Export layouts and output preview](screenshots/03-layouts.jpg)

| Layout | Result |
|---|---|
| **Preserved hierarchy** | Mirrors the catalog's internal folder paths, one tree per archive. |
| **Merged hierarchy** | Combines several archives into one tree. Collisions are kept, not overwritten. |
| **Organized flat** | A few top-level folders (`SQL`, `BIPReport`, `DataModel`, `OTBI`, `Other`) with descriptive file names, e.g. `SQL/Headcount_ModelEmployees.sql`. |

### Layout examples

Suppose you inspect two archives, `HR.catalog` and `Payroll.catalog`, each containing reports under `/shared/Custom/...`. Here is how the output folder differs for each layout:

- **Preserved hierarchy** *(keeps each archive separate)*:
  ```text
  Uncatalog-<session>-<id>/
  ├── HR/shared/Custom/HR/Headcount/Headcount_DM/dataset.sql
  ├── HR/shared/Custom/HR/Headcount/Headcount_RPT/Template_en_US.rtf
  ├── Payroll/shared/Custom/Payroll/Payslip/Payslip_DM/dataset.sql
  └── uncatalog-export-report-<session>-<timestamp>.xlsx
  ```
- **Merged hierarchy** *(combines multiple archives into one shared catalog tree; colliding paths get a suffix instead of overwriting)*:
  ```text
  Uncatalog-<session>-<id>/
  ├── shared/Custom/HR/Headcount/Headcount_DM/dataset.sql
  ├── shared/Custom/HR/Headcount/Headcount_RPT/Template_en_US.rtf
  ├── shared/Custom/Payroll/Payslip/Payslip_DM/dataset.sql
  └── uncatalog-export-report-<session>-<timestamp>.xlsx
  ```
- **Organized flat** *(best for building a searchable SQL/template library without deep nested folders)*:
  ```text
  Uncatalog-<session>-<id>/
  ├── SQL/Headcount_DM_dataset.sql
  ├── SQL/Payslip_DM_dataset.sql
  ├── BIPReport/Headcount_RPT_Template_en_US.rtf
  ├── DataModel/Headcount_DM.xdm
  └── uncatalog-export-report-<session>-<timestamp>.xlsx
  ```

Nothing is silently overwritten in any layout. Changing your component selection or layout creates a new unique export folder (`Uncatalog-<session>-<id>`), so you can refine selections and export again in the same session without overwriting earlier exports.

### Long paths and incomplete exports

Windows, network shares, and sync providers can reject a deeply nested destination even when the individual folder and file names are valid. Uncatalog checks for paths beyond Windows' extended-length limit before copying begins. If it finds one, no selected files are written and the message identifies the planned path. Choose a shorter output folder such as `C:\UncatalogExports`, or choose **Organized flat**, then start the export again.

Changing the layout creates a new output structure. It always exports the complete current selection into a new output folder. It does not combine files from an incomplete preserved or merged export with a new organized-flat export.

Some network, sync, and removable drives enforce lower limits than Windows reports. In that case an export can stop after some files are verified. The output folder contains an Excel export report. Its **Export summary** records the error and file counts, while **Exported files** lists every planned file with **Exported** or **Not completed** status. Choose a shorter destination or **Organized flat**, then run the complete selection again. The earlier partial folder is retained for review and is never overwritten.

### How duplicate names and collisions are handled

When you export multiple archives together (or a data model with multiple datasets that share a name), Uncatalog keeps every selected file without overwriting:

- **Duplicate SQL datasets:** If multiple derived SQL queries map to the same filename (for example `SQL/Headcount_DM_dataset.sql`), they are numbered sequentially (`Headcount_DM_dataset_1.sql`, `Headcount_DM_dataset_2.sql`).
- **Same path or name across archives (Merged hierarchy / Organized flat):** The first file keeps the clean name, and each additional colliding file gets a short unique suffix before its extension (for example `Headcount_DM--a1b2c3d4e5f60718.xdm`).
- **Preserved hierarchy:** Each archive is exported into its own top-level folder, so files from different archives never collide.
- **Tracing each file back to its source:** The **Exported files** sheet in `uncatalog-export-report-<session>-<timestamp>.xlsx` records the **Source catalog**, **Original catalog path**, and **Final output path** for every exported file.

## Security Map and audit

Open **Security Map** from a session to explore access context recorded in the archive, filter it, and compare against parent folders. Record review decisions and download an **Audit Excel** workbook.

![Security Map with object list and access detail](screenshots/04-security-map.jpg)

It shows what the archive records; it does not simulate Oracle's effective permissions. For Security Map and permission comparisons to show access entries, the archive must have been exported from Oracle BI with **permissions included**; otherwise Uncatalog still recovers objects and folders, but access entries will be empty. See [Reading access information](#reading-access-information) for the filters and comparison labels.

## Customizing OTBI dashboards (Custom catalog)

When you inspect one or more OTBI dashboard catalogs, Uncatalog automatically scans dashboard layouts, pages, prompts, analyses, saved filters, and Action Link (*Navigate to BI Content*) references — recursively and cycle-safely. This section is **optional**: you can always export components as-is without using it.

![Dashboard dependencies banner showing supplied and missing reference counts](screenshots/17-otbi-dashboard-dependencies.jpg)

### Review dependencies with Export CSV

1. Inspect your dashboard `.catalog` file (for example, `Line Manager Dashboard.catalog` or `_portal.catalog`).
2. Click **Export CSV** on the **Dashboard dependencies** banner to download a reviewable CSV listing:
   - **Source object type** (`Dashboard layout` or `Dashboard page`)
   - **Depth** (how many hops away the dependency lives)
   - **Link type** (`Action link (BI Content)`, `Saved filter`, `Based on analysis`, `Prompt`, or `Direct reference`)
   - **Parent object** and **Referenced catalog path**
   - **Status** (`Included in supplied catalogs`, `Multiple matches found`, or `Not supplied`)
3. If dependent objects are listed as **Not supplied**, add the catalog containing those objects (for example, `Transactional Analysis Samples.catalog`) and re-inspect. Uncatalog will immediately resolve and count the supplied dependencies.

![Dependency CSV highlighting supplied objects and link types](screenshots/18-otbi-dependency-csv.jpg)

### Select objects, set custom folders and names

1. Click **Custom catalog** to open **Create custom dashboard catalog**.
2. Enter your **existing** target custom catalog folder in Oracle BI (for example, `/shared/Custom/Demo`). Create this folder in Oracle BI before unarchiving so paths match cleanly.
3. Every dashboard starts **collapsed** with a summary checkbox (you can also hold **Shift** or **Ctrl** to multi-select). Expand a dashboard to pick individual analyses, prompts, or pages.
4. For any checked object, enter:
   - An optional **target subfolder** (for example, `analyses`, `prompts`, or `filters`).
   - An optional **custom name** (Uncatalog clears stale seeded localization caption keys on renamed objects so Oracle BI displays your new name on the catalog icon, not just in the URL).
5. Use **Selected only** to filter the view and confirm every impacted dashboard and object that was auto-selected.

![Custom catalog modal filtered to Selected only showing auto-selected dependencies](screenshots/19-otbi-custom-dashboard-modal.jpg)

### Keep specific shared links on their seeded path

If a prompt or analysis is shared across multiple dashboard pages, Uncatalog auto-selects it everywhere it appears. To leave a specific page untouched, simply **uncheck** it on that page — the status updates to **Keeps original seeded path**, and that page continues pointing to Oracle's original path after export.

![Unchecked shared prompt on Absence Calendar keeping the original seeded path](screenshots/20-otbi-keep-seeded-link.jpg)

### Export and review `rewrite-mapping.csv`

Click **Export custom catalog** and choose a local output folder. Uncatalog writes:
- **One rolled-up `.catalog` file** keeping the dashboard folder hierarchy intact alongside your chosen subfolders (`analyses`, `prompts`, etc.).
- **`rewrite-mapping.csv`**, listing every **Rewritten** link (original → new custom path) and every **Kept original** link so you can audit the exact blast radius before uploading.

![rewrite-mapping.csv filtered to Rewritten rows showing old and new paths](screenshots/21-otbi-rewrite-mapping.jpg)

### Unarchive and verify in Oracle BI

1. In Oracle BI, open your target folder (for example, `/Shared Folders/Custom/Demo`) and **Unarchive** the generated `.catalog` file.
2. Confirm your custom subfolders (`analyses`, `prompts`, etc.) appear cleanly beside the dashboard, with your **custom names visible on the icons**.
3. **Verify after unarchiving:**
   - Edit the custom dashboard and open a tab you **customized** (for example, **Absence**). Click **Edit** on the customized prompt or analysis and confirm the URL points to your new `/shared/Custom/...` path.
   - Open a tab where you **unchecked** a shared object (for example, **Absence Calendar**). Click **Edit** on that prompt and confirm it still points to the original seeded `/shared/Human Capital Management/...` path.
   - Cross-check any unexpected links against `rewrite-mapping.csv`.

![Oracle BI target folder showing clean subfolders and custom object names after unarchiving](screenshots/22-otbi-oracle-bi-result.jpg)

## Compare sessions

![Choosing the earlier and later comparison inputs](screenshots/10-comparison-inputs.jpg)

1. Open **Compare** in the sidebar.
2. On **Earlier side**, choose the baseline you want to compare against. This is a direction you choose, not a guarantee about the files' creation dates.
3. On **Later side**, choose the snapshot you want to evaluate.
4. Either side can use a **Retained session** or **Archive files**. For archive inputs, pick files or scan a folder, review the input list, and provide a useful session name.
5. Choose **Inspect & compare**. New archive inputs are inspected and retained as local sessions before comparison.
6. Read **Component changes** and **Security changes** separately. Expand an object to see the contributing changed components and complete paths.
7. Choose **Download review workbook** for a shareable review record.

![Comparison result with expandable objects](screenshots/11-comparison-results.jpg)

An updated result identifies changed content. The app does not explain why a developer changed it or show a line-by-line SQL diff. Export readable definitions from the relevant snapshots and use your usual text comparison tool when you need that detail. If temporary files have been removed, re-inspection is needed to export them again.

The workbook contains **Comparison summary**, **Changed objects**, **Component changes**, **Security changes**, and **Security access changes**. The last sheet lists principals, earlier and later named rights, and rights added or removed. A security difference is a recorded difference, not proof of an unauthorized change.

![Principal-level security differences in the comparison workbook](screenshots/12-comparison-workbook.jpg)

**Compare** checks any two saved inspections (or newly selected archive files / scanned folders) and lists component and recorded security changes. It works even after the original archive files are gone.

Each side is treated as **one combined catalog snapshot** (rather than pairing archive files one-to-one by filename). When you scan a folder or pick a multi-archive session, all verified archives on that side are combined by their internal catalog paths.

### What each status means

- **New:** Present on the **Later** side, not on the **Earlier** side.
- **Missing:** Present on the **Earlier** side, not on the **Later** side.
- **Updated:** Same catalog path on both sides, but the component's content changed.
- **Moved / renamed:** The catalog path changed, and Uncatalog found a unique component with the exact same content on both sides. If identical duplicate files exist at multiple paths, they stay listed as **New** and **Missing** rather than guessing which copy moved.

> **Tip:** If a BI Publisher report disappears from a working folder, comparing against an earlier backup quickly shows whether it was actually deleted (**Missing**) or accidentally dragged/moved into another folder (**Moved / renamed**, showing both the old and new paths).

Sample data and supporting assets are excluded from the component comparison to keep the diff focused on reusable work. Security changes are compared separately.

> **Caveat for multi-archive and folder comparisons:** Each side should represent one environment or one point-in-time snapshot (for example, `DEV_Export/` vs `PROD_Export/`). Avoid scanning a folder on one side that mixes multiple versions of the same catalog (such as `v1.catalog` and `v2.catalog` in the same folder), because both share the same internal catalog paths on that side.

## Sessions and cleanup

Inspection history and temporary extracted files serve different purposes. History supports saved comparisons; temporary files provide the content needed for previews and exports.

- **Remove temporary files**: frees disk space; history is kept (re-inspect to export again).
- **Remove this session from history**: deletes all of that session's local data and removes it from comparison.

Neither touches your original archives or finished exports.

After removing temporary files, use **Resume / re-inspect** with available source archives when you need to preview or export again. Keeping a session does not turn it into a permanent backup of every recovered file. Keep your source catalogs and completed exports separately.

Removing a session removes it from the local history and makes comparisons that depend on it unavailable. If it is the active session, return to Home and choose another session or start a new inspection. This action is not a way to clear filters or change an export selection.

## Settings

![Workspace settings and storage controls](screenshots/08-settings.jpg)

Open **Workspace settings** to configure:

- **Workspace folder:** Stores temporary unpacked files and your local session and comparison history. By default this is `Uncatalog Data` next to `uncatalog.exe`, and you can move it to any writable folder on any drive. Switching to a different workspace folder loads that folder's own history while leaving older sessions untouched in the previous folder.
- **Default output location:** Optional default folder for exports (any writable folder on any drive). You can still pick a one-time folder for any export.
- **Staging limit (GB):** Maximum temporary disk space Uncatalog may use (20 GB by default).
- **Appearance:** Switch themes using the appearance toggle in the sidebar.

If a previously chosen workspace or output folder is deleted, Uncatalog recreates it automatically when the drive is available and writable. If the drive is disconnected or permissions are denied, Uncatalog shows an error message so you can choose a different writable folder in **Workspace settings**.

When you update the app, keep using this same workspace folder to retain your history. See [UPDATING.md](UPDATING.md).

The staging limit applies to temporary processing space, not the size of finished exports. Compressed archives may require much more space after unpacking. Exceeding the limit stops the affected archive with a message. Free space or choose an appropriate limit before retrying; a higher setting does not create disk space.

The appearance icon beside **Appearance** cycles between light and dark themes. It changes presentation without changing selections, inspection results, or exported content. Hover icon-only controls for their descriptions. **Done** closes the settings panel; storage cleanup controls perform separate actions.

## Updates and feedback

**Check for updates** opens the product website in your browser. It does not replace the running app automatically. Download the appropriate portable ZIP, close the old app, extract the new version into a new folder, and select the existing workspace. Keep the old data folder until you have checked the new version. Database upgrades create a backup; see [UPDATING.md](UPDATING.md) before rolling back to an older app.

**Send feedback** opens the website's issue and feature-request form. Choose a category, describe what happened and what you expected, and include the version. For a reproducible problem, list the steps and exact error message. Attach a sanitized screenshot or issue report when useful. Never include passwords, confidential SQL, or customer data. Feedback is a deliberate submission through the website, not continuous app usage tracking.

![The feedback form opened from Uncatalog](screenshots/09-feedback.jpg)

## Reading access information

Open **Review Security Audit** from the inspected session or its sidebar entry. This optional review covers inspected objects and folders, including objects not selected for export. Opening it does not change your export selection.

In **Structure**, expand folder arrows to browse deeper. Three levels open initially. The hierarchy scrolls within its panel. Selecting a node shows its inspected path; use the link to view its access in Security Map. A structural parent can be present without its own recorded ACL.

![Expandable catalog hierarchy](screenshots/06-structure.jpg)

In **Security Map**, use search to find a path or object. Hover an object-type icon for its meaning. The list has paging controls for large inspections. Select a row to populate **Object access**. The expand icon gives the access detail more room; restore it to return to the split view.

| Show option | Meaning |
|---|---|
| All objects and folders | The full inspected hierarchy, including nodes without recorded grants. |
| Selected for export | Nodes represented by your selected components. |
| All direct access | Nodes with recorded direct access entries. |
| Differs from parent / selected baseline | Direct access differs from the active comparison reference. |
| Direct user grants | Nodes with direct grants to a user, rather than only roles. |
| Recursive XML policy | Context from a recorded recursive XML Publisher folder policy. |
| Marked for review | Nodes marked Needs review or Proposed change. |

The default **Compare** reference is the nearest parent folder with an available ACL (access-control list). Choose another folder or object as a baseline to compare against that reference instead. The comparison summary names the reference path. Reset to the nearest-parent option when you finish a baseline review.

**Matches** means the recorded grant sets match the chosen reference. **Differs** calls attention to a difference; it does not mean the access is wrong. **Selected baseline** identifies the reference itself. **No explicit ACL** means no direct entry was found, not that nobody can access the item in Oracle.

The access detail lists owners when recorded, users or application roles, and named rights. **Added** means an entry exists on this node but not the reference. **Missing** means it exists on the reference but not this node. Changed rights show differences for an entry present on both. Read the text labels as well as the colors.

![Expanded access detail and comparison evidence](screenshots/05-access-detail.jpg)

**Mark for review** opens the local review controls. Use **Expected** for access you have reviewed, **Needs review** for a question, or **Proposed change** to record an intended action. Add a useful note and save it. These decisions never apply permissions in Oracle.

Matching a parent does not prove effective inheritance. Role membership, runtime policies, and permissions omitted from an export are outside this offline view. Include permissions when creating the source Oracle export if you want to review those records here.

## Reading the Security Audit workbook

Use **Audit Excel** to save the session-wide audit. The active comparison reference is recorded in the workbook. Open the saved `.xlsx` file in Excel or a compatible spreadsheet application. Filter columns and scroll horizontally to read the full entries.

![Security audit workbook with named rights](screenshots/07-audit-workbook.jpg)

| Sheet | How to use it |
|---|---|
| Export summary | Check inspection counts and the comparison basis before reading differences. |
| Security hierarchy | Browse one row per object or folder, including owner, selected state, grant counts, and review decision. |
| Security ACLs | Read recorded principals and named rights with their direct or recursive-policy context. |
| ACL comparison | Read this node's rights beside the comparison rights and the named additions or removals. Check Comparison basis and Compared with first. |
| Security exceptions | Start a focused review of parent differences and items marked for attention. An exception needs interpretation, not automatic removal. |
| Review decisions | Share local review conclusions and notes. This sheet is not an Oracle permission-change script. |

The Excel report generated with a component export has a different scope: **Export summary** and **Exported files** describe the selected output. Optional **Selected security context**, **Selected ACLs**, and **Selected ACL comparison** cover those selected objects. Use the session Audit Excel for the wider inspection.

## Need help or have an idea?

### Where to find additional documents

The portable ZIP includes this PDF and optional companion documents. Open them from the folder where you extracted Uncatalog, or read them in the documentation repository on GitHub once it is public. Markdown (`.md`) is a plain-text document format: GitHub displays it as a readable page, and Notepad can open it locally. You can use this PDF without a Markdown reader.

| Companion document | When to use it |
|---|---|
| [INSTALL.md](INSTALL.md) | Choose a portable ZIP, extract it, or optionally verify its checksum. |
| [UPDATING.md](UPDATING.md) | Move to a newer app while retaining your workspace. |
| [SUPPORT.md](SUPPORT.md) | Report an issue or request an improvement. |
| [FAQ.md](FAQ.md) | Read short answers to common questions. |
| [PRIVACY.md](PRIVACY.md) | Understand local processing and deliberate website actions. |
| [VERIFY_AND_TRUST.md](VERIFY_AND_TRUST.md) | Help your IT team evaluate the download. |

The PDF includes the main download, update, support, privacy, and verification references at the end. Links to companion documents open their GitHub pages when the distribution repository is public; local copies remain available in your extracted app folder.

Use the Uncatalog GitHub Issues page to report a problem or request an improvement. Include the app version, Windows version, archive type, and the exact message you saw. Before sharing an issue report or screenshot, remove local paths and confidential information. See [SUPPORT.md](SUPPORT.md).

You can also use **Send feedback** in the sidebar. The website form shown in the recording asks for your email so you can receive a reply. An optional attachment accepts one supported image or ZIP, up to 5 MB. Review the current form for its accepted formats before attaching a file.

## If something fails

An archive marked **Catalogs need attention** is skipped; others continue. Use **Export issue report** (CSV), review it for local paths, and see the [FAQ](FAQ.md) to report it safely.

## Privacy

- Archives are processed on your PC only.
- Local archive processing requires no account and does not upload archives or report app usage. Website actions such as updates and feedback open external pages. Feedback sends the information you deliberately submit.
- Keep archives and session manifests private: they contain paths and metadata from your environment. Only share the synthetic demo.

## Limits

- Windows 64-bit only for now.
- Definition XML up to 32 MB is interpreted; larger files can still be exported raw.
- Previews are capped at 256 KB; exports are not truncated.
- Support for Oracle catalog variants grows with user reports.
