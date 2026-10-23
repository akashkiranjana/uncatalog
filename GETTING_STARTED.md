# Getting started

## 1. Download and extract

Download the current portable ZIP from [Releases](../../releases/latest). Extract the entire ZIP to a folder you can write to, such as `Downloads\\Uncatalog`.

Do not run the executable from inside the ZIP preview.

## 2. Open Uncatalog

Double-click `uncatalog.exe`. If Windows displays a SmartScreen notice for an unsigned preview build, review the publisher and release information before deciding whether to continue.

## 3. Add archives

Choose individual archive files or scan a local folder. Uncatalog recognizes these local archive types:

- `.catalog`
- `.xdmz`
- `.xdoz`
- `.xdrz`
- `.xssz`
- `.xsbz`

## 4. Inspect, review, and export

Inspection verifies and stages local archive contents. Nothing is selected automatically: choose the categories or individual components you want to export. Use the **Value Set SQL** chip when you want to include or omit generated Value Set / parameter-LOV SQL separately from other SQL.

Choose an output layout, preview the resulting paths, select a destination folder, and export. The original archives remain unchanged.

## 5. Optional security review

Use **Security audit** to inspect observed ACL context across the session. This is separate from export selection. The export workbook includes security details only for objects selected for that export, including a selected-object ACL comparison when parent context is available.

## WebView2 requirement

The small package uses the Microsoft Edge WebView2 Runtime. If it is unavailable, use the self-contained package from the matching release when one is provided. The self-contained package carries its own WebView2 runtime and does not install it system-wide.
