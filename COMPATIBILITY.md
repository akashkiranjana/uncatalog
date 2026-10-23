# Compatibility

## Supported environment

| Area | Current support |
| --- | --- |
| Operating system | Windows 10 or Windows 11, 64-bit |
| Processor | x64 |
| Distribution | Portable ZIP; extract it fully before running |
| Web content runtime | Microsoft Edge WebView2 Runtime for the small package; use the matching self-contained package when it is supplied |
| Network connection | Not required for archive inspection, security review, or export |

## Supported local inputs

Uncatalog currently recognizes these archive extensions:

- `.catalog`
- `.xdmz`
- `.xdoz`
- `.xdrz`
- `.xssz`
- `.xsbz`

Archive support depends on the archive being readable and using the expected Oracle BI Publisher or Presentation Catalog structure. Report the archive extension and a sanitized description of the layout if a supported archive does not inspect successfully.

## Current boundaries

Uncatalog is a local inspection and export utility. It does not:

- connect to Oracle services or require Oracle credentials;
- deploy content, modify an Oracle environment, or recreate a deployable Oracle archive;
- execute recovered SQL or render reports;
- calculate final effective access after Oracle inheritance, roles, and runtime policy evaluation;
- guarantee recovery of encrypted, corrupted, or unsupported archive contents.

The security audit presents observed direct ACL and XML policy context. Treat it as review evidence, not an Oracle authorization decision.
