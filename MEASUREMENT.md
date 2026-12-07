# Reach and adoption measurement

Last updated: November 15, 2026. Applies to Uncatalog V1.0.

## The V1.0 position

Uncatalog V1.0 does **not** contain product telemetry. It makes no network
connections, creates no account, and does not report archive use, exports,
errors, or device details. This is deliberate: enterprise archives and their
security context stay on the user's computer.

The project can still learn whether the release is reaching people without
turning the application into a tracking product.

## What may be measured now

The maintainer may keep a private monthly record of these aggregate signals:

| Signal | What it means | What it does not mean |
|---|---|---|
| GitHub Release asset download count | Requests for a particular ZIP asset | Unique people, completed installs, or active users |
| Public repository stars, watchers, and followers | Interest in the public project page | Product use |
| Issue and discussion volume | Voluntary support and compatibility engagement | The total number of problems or users |
| Voluntary testimonials or survey replies | Reported value from people who chose to respond | A representative user survey |
| Aggregate product-site visits, if a site is added | Page reach and referral trends | Desktop-app activity |

Use careful portfolio language. For example: “The V1.0 release was downloaded
N times from its official release page” is acceptable when N is the release
asset counter and dated. “Used by N people” is not supported by that number.

## Website analytics, if a site is added

Use a privacy-preserving aggregate service and document it in
[PRIVACY.md](PRIVACY.md) before enabling it. The first version should measure
only page views, broad referral categories, and download-link requests.

Do not require an account to download. Do not use cross-site advertising
pixels, fingerprinting, session replay, keystroke capture, or a tracking pixel
inside the desktop application. A download request must never be described as a
completed download unless the distribution host provides that evidence.

## Future opt-in product analytics

This is deliberately deferred beyond V1.0. It may be considered only if it
provides a clear benefit, such as prioritising unsupported archive formats or
measuring whether a release fixes a reliability problem.

Before implementation, all of the following must exist:

1. An explicit, reversible Settings consent toggle that defaults to **Off**.
2. A plain-language, in-app list of every event and field that can be sent.
3. A local anonymous-ID reset action. The ID must be random and must not be
   derived from a Windows account, hardware, tenant, network, or organisation.
4. A documented provider, retention period, access controls, and deletion path.
5. Automated tests proving that prohibited data cannot enter the event payload.

Permitted fields would be limited to app version, coarse OS family, event name,
timestamp, broad count/duration buckets, and stable error categories. Events
would be rate-limited and batched.

The following are permanently out of scope for telemetry: archive bytes,
names, paths, hashes, sizes, SQL, XML, templates, recovered content, user or
role names, ACL data, permission values, Windows usernames, email addresses,
hardware identifiers, organisation names, and free-form diagnostics.

## Portfolio evidence

Keep a dated internal spreadsheet or note of the aggregate figures and the
source for each claim. Publish only aggregate claims after there is enough data
to make them meaningful. Never invent adoption, user, or impact figures.
