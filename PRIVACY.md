# NaviX Privacy Policy

**Effective date:** July 24, 2026

**Last updated:** July 24, 2026

This policy describes how the official NaviX desktop applications, browser
bridge, website, account portal, payment flow, licensing service, and update
delivery handle information. It does not govern independently built forks or
third-party distributions. Their operators are responsible for publishing
their own terms and privacy practices.

## 1. Privacy at a glance

- Normal desktop navigation processes accessibility and input data locally.
- NaviX does not include advertising or an in-product analytics SDK.
- Interface text, accessibility trees, screenshots, and typed content are not
  uploaded by the normal navigation path.
- Optional local visual recognition runs only after the user enables it and
  remains on the current device.
- Account, payment, trial, licensing, and update services necessarily process
  limited service data described below.
- Diagnostics are previewed locally and are shared only when the user chooses
  to export or send them.

## 2. Desktop information processed locally

To place labels and perform an action, NaviX may temporarily process:

- the foreground application and window identity;
- accessibility roles, accessible names, actions, state, and screen geometry;
- visible browser-control metadata supplied by the optional Browser Bridge;
- keyboard events needed while a NaviX interaction mode is active; and
- current display, pointer, focus, and window-layout information.

This information is used to find visible targets, render the overlay, validate
the selected target, and carry out the requested action. Target snapshots and
action handles are kept in memory or short-lived local caches and are replaced
when their window, document, settings, or generation changes.

NaviX does not intentionally capture ordinary typing while idle. It exits or
reduces functionality around secure input and password controls. The Browser
Bridge does not collect password values or the current value of editable
controls. Its native connection is local to the current operating-system user.

If local visual recognition is explicitly enabled, NaviX may capture the
visible foreground window and run the operating system's local recognition
framework. These images and recognized text are not sent to NaviX servers.

## 3. Information stored on the device

Depending on the features used, NaviX stores local preferences such as:

- shortcuts, appearance, grid, wheel, scrolling, and language settings;
- ignored applications and user-created compatibility or exclusion rules;
- normalized application identifiers or website origins, without URL paths,
  query strings, fragments, credentials, or page content;
- local cache metadata and target-frequency summaries; and
- license credentials, signed leases, and device keys in protected operating
  system storage where the platform supports it.

Device private keys are created locally and are not uploaded. The licensing
service receives only the corresponding public key or cryptographic digest and
proofs signed by the private key.

## 4. Website, account, payment, and licensing data

Official hosted services may process the following information:

| Service | Information | Purpose |
| --- | --- | --- |
| Firebase Authentication | Firebase user ID, verified email, authentication provider, and session tokens | Sign-in, email verification, and account recovery |
| Stripe Checkout | Checkout session and event IDs, customer email, purchase amount, currency, payment status, refund, or dispute state | Payment processing and license fulfillment |
| NaviX license service | License and activation IDs, device public-key digest, platform, optional device name, seat state, signed-lease times, trial start/end, and successful-command count | Trial enforcement, device activation, renewal, revocation, and annual device-unbind limits |
| Cloudflare | Requests needed to host the site and API, security metadata, and infrastructure logs | Delivery, abuse prevention, availability, and debugging |
| Aliyun OSS or GitHub Releases | Download request and ordinary delivery metadata controlled by those providers | Application and update delivery |

NaviX does not receive or store full payment-card details. Stripe collects and
processes those details on its hosted Checkout pages.

The 500-command trial value is a licensing metric, not a record of what was
clicked or typed. The service receives a count, device proof, and lease state;
it does not receive the corresponding target text or keystrokes.

## 5. Diagnostics and support

The built-in diagnostic preview is local and excludes interface text,
screenshots, typed queries, raw key events, license tokens, private keys, and
full file paths by default. It may contain application versions, operating
system and permission status, anonymized counts, timing histograms, scan modes,
and structured error codes.

No diagnostic report is uploaded automatically. If a user exports and shares a
report through GitHub or another support channel, that service processes the
submitted content under its own privacy terms. Review the preview before
sharing it.

## 6. Cookies and browser storage

The public product site does not use advertising cookies. Firebase may use
browser storage to keep the user signed in. The purchase-token fallback keeps
the entered token in page memory and does not intentionally place it in the
URL, cookies, `localStorage`, or `sessionStorage`.

## 7. Retention

- UI target data is memory-resident or short-lived and is invalidated as the
  active context changes.
- Local preferences and user rules remain until the user changes, resets, or
  removes them or uninstalls the application and its local data.
- Protected license material remains until removal, account/device reset, or
  operating-system cleanup.
- Account, purchase, activation, unbind, refund, fraud-prevention, and trial
  records are retained while needed to provide the license, enforce seats and
  revocation, resolve disputes, meet legal obligations, and protect the
  service. Backups and security logs may persist for a limited additional
  period under the infrastructure provider's retention controls.

## 8. Sharing and subprocessors

NaviX does not sell personal information. Information is disclosed only as
needed to operate the official service, comply with law, protect users and the
service, or complete a user-requested transaction. Current service categories
include Firebase/Google for authentication, Stripe for payments, Cloudflare
for hosting and storage, and Aliyun OSS or GitHub for release delivery.

These providers may process information in countries other than the user's
country. Their own terms and privacy notices apply to their services.

## 9. User choices and requests

Users can:

- deny or revoke Accessibility, Input Monitoring, Screen Recording, or similar
  permissions in operating-system settings;
- disable optional Browser Bridge or local visual-recognition features;
- clear user rules, ignored applications, caches, and application settings;
- sign out of Firebase and remove active devices through the account portal;
  and
- request access, correction, or deletion where applicable law provides it.

For an account or privacy request, use the support contact identified by the
official signed release or payment receipt. Do not post an email address,
license token, checkout ID, diagnostic report, or other personal information
in a public GitHub issue. If no private support channel is available, open a
minimal issue asking the maintainers to establish private contact, without
including sensitive details.

Deleting account information can revoke licenses or prevent future activation,
renewal, receipt recovery, refunds, or device management. Some transaction,
security, and legal records may need to be retained.

## 10. Children

The official paid service is not directed to children under 13 or the higher
minimum age required by local law. Do not use the account or payment service if
the user cannot legally consent to the processing described here.

## 11. Security

NaviX uses local processing, least-privilege operating-system permissions,
protected credential storage, signed device proofs, short-lived server leases,
signed releases, and restricted deployment secrets. No system is perfectly
secure. See [SECURITY.md](SECURITY.md) for supported versions and private
vulnerability reporting.

## 12. Changes

Material changes will be published in this repository with a new “Last
updated” date. When appropriate, the official application or website may also
provide notice before the change takes effect.

## 13. Public transparency

This public introduction repository contains product-facing privacy and
security policies, but intentionally contains no customer data, credentials,
service implementation, payment code, license code, or internal operations
documentation. If this policy and observed product behavior disagree, this
policy describes the intended official-service behavior and the discrepancy
should be reported and fixed.
