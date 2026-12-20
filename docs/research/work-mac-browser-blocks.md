# Browser and account blocks on the work Mac: research

Research for [Fullchee/renounce#15](https://github.com/Fullchee/renounce/issues/15). Gathered 2026-12-20, against current Chrome, Firefox and Cloudflare docs and Chromium `main`.

Tags: **[unverified]** means no primary source confirmed it. **[test]** means you must confirm it on the work Mac.

Limits for the work Mac come from [#11](https://github.com/Fullchee/renounce/issues/11): nothing personal is installed. That means no configuration profile, no system app and no root file. Allowed: Screen Time, browser extensions, browser policy from an account the holder owns, and Cloudflare Gateway. Gateway is reached only through the browser's own secure DNS setting. [Tamper-resistant blocking](tamper-resistant-blocking.md) covers profiles, MDM and filters, so this doc skips them.

The domain list is `blocklists/combined-domains.txt` in [Fullchee/domain-blocklist](https://github.com/Fullchee/domain-blocklist): **12,517 domains, 201,733 bytes**, one per line, no comments (counted 2026-12-20).

## TL;DR

- **Only Chrome can take policy from an account the holder owns.** Sign Chrome into a Cloud Identity Free account on a domain the holder owns. That pushes user-level policy to that one profile, at no licence cost. The only cost is the domain. Firefox and Safari have no account-pushed policy.
- **That policy locks extensions, not DNS or other profiles.** `ExtensionInstallForcelist`, `URLBlocklist` and `IncognitoModeAvailability` are per-profile, so a user policy can set them. `DnsOverHttpsMode`, `BrowserSignin`, `BrowserGuestModeEnabled` and `BrowserAddPersonEnabled` are browser-wide (`per_profile: false`), so only a machine-level source can set them. The escape is a new Chrome profile or Guest mode.
- **Gateway secure DNS works in Chrome and Firefox, but the user can turn it off.** Each Gateway DNS location has its own DoH URL. Paste it into the browser's secure DNS setting by hand. No account-pushed policy can lock it.
- **Only an extension holds the full list.** The Admin console `URLBlocklist` caps at 1,000 URLs. A Chrome extension's `declarativeNetRequest` guarantees 30,000 static rules and allows 30,000 dynamic rules, so 12,517 domains fit. LeechBlock NG has no list cap and can load the list from a URL.
- **Alerts come from a small custom extension.** The managed profile force-installs it. It sends a heartbeat, tests a canary domain to see whether Gateway DNS is still on, and sets `setUninstallURL`. Gateway query counts back this up through the GraphQL API.
- **The employer pushes no browser policy today.** But any future Chrome machine policy from the employer forces Chrome's secure DNS off on this Mac.

## 1. Browser policy from an account the holder owns

| Browser | Account-pushed policy? | Cost | Source |
|---|---|---|---|
| **Chrome** | Yes: user-level cloud policy for a profile signed in with a managed account | Cloud Identity Free: USD 0. A domain the holder owns: about USD 10–15 a year **[unverified]** | [Google](https://support.google.com/chrome/a/answer/2657289), [Google](https://docs.cloud.google.com/identity/docs/editions) |
| **Edge** | Only through Microsoft Intune, which needs a paid licence **[unverified]** | Paid | None |
| **Firefox** | No. Policies come only from `policies.json` in the app bundle or `/etc/firefox/policies`, a macOS configuration profile, Windows Group Policy, or Intune. A Mozilla account syncs data, not policy. | None | [Mozilla](https://mozilla.github.io/policy-templates/) |
| **Safari** | No. Safari settings come from a configuration profile or Screen Time. | None | [tamper-resistant blocking §1](tamper-resistant-blocking.md) |

### How Chrome user-level policy works

- **Who gets it**: users who "sign in with a managed Google Account on any device", Mac included. Accounts must be in a "domain-verified account" ([Google](https://support.google.com/chrome/a/answer/2657289), [Google](https://support.google.com/chrome/a/answer/9025411)).
- **Which edition**: Cloud Identity Free includes Chrome "User policies and reporting" ([Google](https://docs.cloud.google.com/identity/docs/editions)). So the holder buys a domain, creates a Cloud Identity Free tenant, and makes one managed account for the user. The holder keeps the admin password.
- **Nothing installed**: user-level policy needs no enrollment token. Machine-level Chrome Enterprise Core needs a token written to a root plist, which is out.
- **Precedence**: by default, platform policy beats machine cloud policy, then OS-user policy, then cloud user policy. A device policy wins over a clashing user policy ([Google](https://support.google.com/chrome/a/answer/9037717), [Google](https://support.google.com/chrome/a/answer/9025411)). The employer can override the holder's policy at any time.

### Which policies a user-level source can set

Chromium marks each policy `per_profile: true` (stored in Profile Prefs) or `false` (stored in Local State, browser-wide) ([Chromium](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/docs/enterprise/add_new_policy.md)). A cloud user policy applies to one profile, so only per-profile policies take effect **[test]**: check `chrome://policy` after sign-in.

| Policy | `per_profile` | Use on the work Mac |
|---|---|---|
| `ExtensionInstallForcelist` | true | Force-install the blocker and alert extensions. Users "can't uninstall or turn off" them ([Chromium](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/policy/resources/templates/policy_definitions/Extensions/ExtensionInstallForcelist.yaml)) |
| `URLBlocklist` | true | Admin console cap is 1,000 URLs ([Google](https://support.google.com/chrome/a/answer/7532419)), too small for 12,517 domains |
| `IncognitoModeAvailability` | true | Turn off Incognito in the managed profile |
| `DeveloperToolsAvailability` | true | Turn off DevTools, which can alter an extension's code ([Chromium](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/policy/resources/templates/policy_definitions/Extensions/ExtensionInstallForcelist.yaml)) |
| `DnsOverHttpsMode`, `DnsOverHttpsTemplates` | **false** | Cannot be locked from a user account ([Chromium](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/policy/resources/templates/policy_definitions/Miscellaneous/DnsOverHttpsMode.yaml)) |
| `BrowserSignin`, `ForceBrowserSignin` | **false** | Cannot force sign-in from a user account ([Chromium](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/policy/resources/templates/policy_definitions/Miscellaneous/BrowserSignin.yaml)) |
| `BrowserGuestModeEnabled`, `BrowserAddPersonEnabled` | **false** | Cannot stop Guest mode or new profiles ([Chromium](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/policy/resources/templates/policy_definitions/Miscellaneous/BrowserGuestModeEnabled.yaml)) |

**The hole**: the user opens Guest mode or adds a profile, and nothing in that profile is locked. Whether signing out of the managed profile on desktop removes it is not documented **[test]**. Every escape ends the managed profile's heartbeat, so §4 detects it.

## 2. Secure DNS pointed at Cloudflare Gateway

- **Endpoint**: each Gateway DNS location gets a unique DoH hostname, `https://<DOH_SUBDOMAIN>.cloudflare-gateway.com/dns-query`. Gateway matches DoH queries by that hostname, so no source IP is needed ([Cloudflare](https://developers.cloudflare.com/cloudflare-one/networks/resolvers-and-proxies/dns/locations/dns-resolver-ips/)).
- **Free plan fit**: USD 0, 50 users, 3 network locations, logs kept up to 24 hours, no Logpush ([Cloudflare](https://www.cloudflare.com/plans/zero-trust-services/)). Gateway allows 100 lists of 1,000 entries ([Cloudflare](https://developers.cloudflare.com/cloudflare-one/account-limits/)), so the list takes 13 lists.
- **Chrome**: set secure DNS to the Gateway URL by hand in Settings, Privacy and security, Security. The user can switch it back off. User-level policy cannot lock it (§1).
- **Chrome on a managed Mac**: Chrome forces secure DNS off when it has machine-level policies and no DoH policy. On macOS, `ShouldDisableDohForManaged()` checks only `HasMachineLevelPolicies()`. It ignores cloud user policy and MDM enrollment ([Chromium](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/chrome/browser/net/stub_resolver_config_reader.cc)). The work Mac has no Chrome machine policy today (§5), so the setting holds. It breaks the day the employer pushes any Chrome policy.
- **Firefox**: set `network.trr.mode` to 3 (TRR-only) with the Gateway URL. In mode 3, a failed lookup fails instead of falling back to plain DNS. The user can set mode 5 to turn it off, and user changes stop the rollout heuristics ([Mozilla](https://source.firefox.dev/docs/networking/dns/dns-over-https-trr.html)). Only a local `DNSOverHTTPS` policy with `Locked` stops that ([Mozilla](https://mozilla.github.io/policy-templates/)), and local policy is out.
- **Safari**: no secure DNS setting. It uses system DNS, which needs a DNS profile, and profiles are out.
- **Sophos**: Sophos runs a web content filter and a transparent proxy on this Mac. Whether it lets DoH to `*.cloudflare-gateway.com` through is unknown **[test]**.

## 3. Extensions that hold the full list

| Extension | Holds 12,517 domains? | Lock | On removal |
|---|---|---|---|
| **Custom MV3 extension** (Chrome) | Yes. `declarativeNetRequest` guarantees 30,000 static rules and allows 30,000 dynamic rules. One rule's `requestDomains` can list many domains and matches subdomains ([Chrome](https://developer.chrome.com/docs/extensions/reference/api/declarativeNetRequest)) | Force-install from user policy | Can't be removed in the managed profile. Elsewhere, `setUninstallURL` opens a URL on uninstall, which can ping an alert ([Chrome](https://developer.chrome.com/docs/extensions/reference/api/runtime#method-setUninstallURL)) |
| **LeechBlock NG** (Chrome, Firefox) | Yes, no documented cap. It matches URLs in `webNavigation` and `tabs` listeners, not DNR rules ([source](https://github.com/proginosko/LeechBlockNG/blob/master/background.js)). Speed with 12.5k entries **[test]** | Options password. "Load list of sites from URL" fetches the list at browser start ([LeechBlock](https://www.proginosko.com/leechblock/faq/load-from-url/)) | "A Chrome extension cannot prevent the user from uninstalling it" unless force-installed ([LeechBlock](https://www.proginosko.com/leechblock/faq/remove-extension-chrome/)). No uninstall URL in its code, so no alert |
| **Cold Turkey extension** | Untested ([#13](https://github.com/Fullchee/renounce/issues/13)) | Needs the desktop app, which is out | None |

- **Custom extension cost**: publishing on the Chrome Web Store has a one-time USD 5 developer fee **[unverified]**. List it as unlisted. An off-store extension can't be force-installed on an unmanaged Chrome **[unverified]**.
- **Disable vs remove**: Chrome has no event for "disabled". A force-installed extension can't be disabled. A user-installed one can, silently, so only a missing heartbeat shows it.
- **Firefox and Safari**: Firefox extensions can be removed in `about:addons` with no policy to stop it. A Safari web extension ships inside an App Store app, which counts as installing an app. Deny both browsers instead (§6).

## 4. Signals that a block went away

| Signal | What it catches | Cost | Source |
|---|---|---|---|
| **Extension heartbeat** to healthchecks.io or ntfy, from the force-installed extension (`chrome.alarms`) | Managed profile closed, signed out, or Chrome not used. Pings stop | Free | [tamper-resistant blocking](tamper-resistant-blocking.md) |
| **Canary check** in the same extension: fetch a domain on the list | Secure DNS off or pointed away from Gateway: the canary resolves | Free | Design, **[test]** that the extension sees the failure |
| **`setUninstallURL`** | An unforced copy of the extension removed | Free | [Chrome](https://developer.chrome.com/docs/extensions/reference/api/runtime#method-setUninstallURL) |
| **Gateway query count** for the work Mac's DoH location, from `gatewayResolverQueriesAdaptiveGroups` | DoH turned off in every browser. Counts drop to zero during work hours | Free. Needs an API token with Account Analytics Read | [Cloudflare](https://developers.cloudflare.com/cloudflare-one/insights/analytics/gateway/) |
| **Chrome user reporting** in the Admin console | Managed profile's last activity and extensions | Free with Cloud Identity Free | [Google](https://docs.cloud.google.com/identity/docs/editions) |
| **Screen Time passcode use** via Family Sharing | Holder's passcode used | Free | [tamper-resistant blocking §1](tamper-resistant-blocking.md) |

- **No single signal tells tamper from idle.** A heartbeat gap during work hours, with Gateway queries still flowing from another resolver path, points to a second profile or browser. Decide the thresholds in the tamper-alert ticket.
- **Gateway can't alert by itself** on a drop in queries. Something must poll the API on a schedule and alert **[unverified]**.

## 5. Employer browser policy on this Mac

Checked read-only on 2026-12-20:

- **`/Library/Managed Preferences`** holds FileVault, MCX, TCC, notification settings, FileVault key escrow, service management, system extension policy, `com.apple.webcontent-filter` (only a `PayloadUUID`, the Sophos filter) and `io.kandji.extensions`.
- **Per-user folder** adds `com.apple.familycontrols.contentfilter` (`limitWebProxies = 0`, the user's own Screen Time profile), `com.apple.ironwood.support` and `complete.plist`. `complete.plist` holds the same domains and no browser domain.
- **No `com.google.Chrome`, `com.microsoft.Edge`, `org.mozilla.firefox` or `com.apple.Safari` plist.** The employer pushes no browser policy, so nothing conflicts today.
- **Installed browsers**: Chrome, Edge and Safari. Firefox is not installed.
- **Risk**: one Chrome machine policy from the employer turns off user-set secure DNS (§2) and outranks the holder's user policy (§1). `chrome://policy` shows the source of each policy, so the alert extension can watch for it **[unverified]**.

## 6. Recommended work Mac stack

1. **Chrome is the only browser.** Deny Safari and Edge with Screen Time app limits under the holder's passcode **[test]**. Keep Firefox off the Mac. A Gateway query drop or heartbeat gap flags a new browser.
2. **Chrome signed into the holder's Cloud Identity Free account.** User policy force-installs the blocker extension and the alert extension, and turns off Incognito and DevTools.
3. **The blocker holds the whole list** in DNR dynamic rules, refreshed from `combined-domains.txt`. LeechBlock NG with "Load list of sites from URL" is the no-code fallback, without alerts.
4. **Secure DNS set by hand to the Gateway DoH URL** in the managed profile, as a second layer and a signal.
5. **Alerts**: heartbeat, canary and uninstall ping from the extension, plus a scheduled Gateway query-count check.

What this can't stop: a second Chrome profile, Guest mode, or secure DNS turned off. Each one ends the heartbeat or trips the canary, so it alerts the holder. That meets the work Mac bar of best effort plus an alert.
