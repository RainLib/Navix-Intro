# NaviX Security Policy

## Supported versions

NaviX is currently a pre-release project. Security fixes are applied to the
latest signed release and the current `main` branch. Development artifacts,
forks, locally modified builds, and older releases may not receive fixes.

| Version | Security support |
| --- | --- |
| Latest signed release | Supported |
| Current `main` | Best effort; not a production release |
| Older releases | Unsupported; upgrade before reporting a version-specific issue |
| Third-party forks or distributions | Contact their distributor |

## Reporting a vulnerability

Do not disclose an unpatched vulnerability, exploit, license token, private
key, user data, or diagnostic archive in a public issue or discussion.

Use the public introduction repository's private vulnerability reporting page:

<https://github.com/RainLib/NaviX-Intro/security/advisories/new>

If private reporting is unavailable, open a public issue containing only a
request for a private contact channel. Do not include technical vulnerability
details or sensitive data in that issue.

A useful report includes:

- the affected NaviX version, commit, platform, and architecture;
- the component and security boundary involved;
- clear reproduction steps or a minimal proof of concept;
- the demonstrated and potential impact;
- whether user interaction, permissions, or an existing license are required;
- any suggested mitigation; and
- a safe way to contact the reporter.

Encrypt or redact license credentials, checkout/session identifiers, Firebase
tokens, device proofs, private keys, certificates, crash dumps, screenshots,
and personal data. Never send a real production signing key.

## Response targets

These are best-effort targets, not a service-level agreement:

- acknowledgement within five business days;
- initial triage within ten business days;
- a status update at least every fourteen days while remediation is active;
- coordinated disclosure after a fix or mitigation is available.

Complex cross-platform or upstream issues may require more time. Reporters will
be told when a report is out of scope, duplicated, already known, or dependent
on an operating-system or third-party fix.

## In scope

- macOS and Windows desktop runtimes and overlays;
- Accessibility, UI Automation, input hooks, action validation, and secure
  input boundaries;
- the Browser Bridge extension, native host, socket, and named-pipe protocols;
- grid, wheel, scrolling, search, Mission Control, and target execution where a
  flaw crosses a documented permission or process boundary;
- official website, Firebase account integration, Stripe webhook/fulfillment,
  trial and license services, device binding, leases, unbind, and revocation;
- signed rule/update delivery and rollback or signature verification;
- release workflows, credential handling, installer signing, notarization,
  checksums, and dependency supply chain; and
- unintended disclosure of UI text, keyboard input, diagnostics, tokens, or
  device/account information.

## Usually out of scope

- social engineering, phishing, physical access, or a fully compromised local
  administrator account without an additional NaviX boundary bypass;
- denial of service that requires sustained high-volume traffic;
- automated scanner output without a reproducible security impact;
- missing headers or best-practice observations without an exploitable result;
- attacks against Stripe, Firebase, Cloudflare, Apple, Microsoft, GitHub,
  Aliyun, or another third party that do not arise from NaviX configuration or
  code;
- license bypass claims that only patch a locally controlled executable and do
  not forge credentials, escape device binding, expose service secrets, or
  affect other users; and
- vulnerabilities found only in unsupported forks or modified builds.

## Research rules

To keep research authorized and safe:

- test only accounts, devices, licenses, and data you own or have explicit
  permission to use;
- use test-mode payments and non-production credentials;
- do not access, modify, retain, or destroy another user's information;
- do not disrupt the service, degrade availability, or run broad automated
  attacks;
- stop testing and report immediately if personal data or a secret is exposed;
- do not persist access, install malware, or move laterally; and
- allow a reasonable remediation period before public disclosure.

Good-faith research following this policy will not be intentionally pursued by
the project as a violation of its policies. This statement cannot authorize
testing against third-party systems or override applicable law.

## Security design boundaries

NaviX treats visible UI metadata, keyboard events, payment/account records, and
license credentials as sensitive. Important controls include:

- local-first UI scanning and no automatic diagnostic upload;
- fail-open keyboard interception and secure-input/password-field checks;
- current-user-only Browser Bridge IPC with strict message and identity limits;
- target generation, document, geometry, and action revalidation before input;
- device private keys that remain in Secure Enclave, Keychain, or protected
  platform storage where supported;
- single-use challenges, signed device proofs, finite leases, seat checks,
  revocation, and replay-resistant fulfillment;
- Ed25519-signed licenses and compatibility packages;
- Developer ID/Hardened Runtime/notarization on macOS and Authenticode on
  Windows for official releases;
- pinned dependencies, automated tests, SBOM generation, checksums, and secret
  separation between application, CI, and service environments.

Purely client-side protections cannot make a locally controlled binary
unpatchable. Device-bound keys and server leases are intended to prevent token
copying and limit the useful lifetime of a bypass; they do not claim absolute
DRM. An offline device also cannot learn of revocation until its signed lease
expires or it reconnects.

Detailed engineering threat models, licensing implementation, credentials,
and internal operations remain outside this public introduction repository.

## Disclosure and credit

The project prefers coordinated disclosure. With the reporter's permission,
material fixes may credit the reporter in a GitHub Security Advisory, release
notes, or changelog. Reporters may remain anonymous.
