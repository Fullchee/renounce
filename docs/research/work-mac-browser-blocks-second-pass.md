# Browser and account blocks on the work Mac: research

Research for the work Mac blocker ([issue #15](https://github.com/Fullchee/renounce/issues/15)). Gathered 2026-12-20, against Chrome's current policy definitions (Chromium `main`), Cloudflare One docs and Google Admin help.

Tags: **[unverified]** means no primary source confirmed it. **[test]** means you must confirm it on the work Mac.

The work Mac is managed by the employer (Kandji/Iru MDM, Sophos Endpoint with a transparent proxy and web content filter). The rules: no configuration profile, no system app, no root file. Allowed: Screen Time settings, browser extensions, browser policy pushed from an account the holder owns, and Cloudflare Gateway reached only through a browser's secure DNS setting. Terms follow [GLOSSARY.md](../../GLOSSARY.md).

[`tamper-resistant-blocking.md`](tamper-resistant-blocking.md) already settles these points, so this doc doesn't repeat them:

- **Screen Time** caps, its admin hole, and the Family Sharing "passcode last used" view (§1 there).
- **Profiles and MDM**, which are out of bounds here (§2 there).
- **Off-device alerts** through ntfy and healthchecks.io.

The domain list is `combined-domains.txt` from [Fullchee/domain-blocklist](https://github.com/Fullchee/domain-blocklist): **12,517 domains, about 200 KB** (counted 2026-12-20).

## TL;DR

- **Chrome policy can come from the holder's account, but only per profile.** The holder signs up for Cloud Identity Free ($0) on a domain they own (about one domain renewal a year) and makes the user a managed account. Signing that account into Chrome creates a managed profile that gets user policy with nothing installed ([Google](https://support.google.com/chrome/a/answer/9025411)). It can force-install an extension, disable incognito and lock DevTools in that profile. It **can't** lock secure DNS, guest mode or "add person": those policies are machine-only (`per_profile: false`) ([DnsOverHttpsMode](https://github.com/chromium/chromium/blob/main/components/policy/resources/templates/policy_definitions/Miscellaneous/DnsOverHttpsMode.yaml), [BrowserGuestModeEnabled](https://github.com/chromium/chromium/blob/main/components/policy/resources/templates/policy_definitions/Miscellaneous/BrowserGuestModeEnabled.yaml), [BrowserAddPersonEnabled](https://github.com/chromium/chromium/blob/main/components/policy/resources/templates/policy_definitions/Miscellaneous/BrowserAddPersonEnabled.yaml)). Other profiles and guest mode stay unmanaged ([Google](https://support.google.com/chrome/a/answer/15591684)).
- **Secure DNS can point at Gateway, but the user can turn it off.** Chrome's secure DNS setting is browser-wide, so one custom Gateway DoH URL covers every profile, guest and incognito. Nothing the holder owns can lock it. If the employer adds any machine-level Chrome policy, Chrome turns secure DNS off by itself ([Chromium source](https://github.com/chromium/chromium/blob/main/chrome/browser/net/stub_resolver_config_reader.cc)).
- **Gateway can hold the whole domain list on the free plan.** The free plan allows 1,000 entries per list and 100 lists ([Cloudflare](https://developers.cloudflare.com/cloudflare-one/account-limits/)), so the list fits in 13 lists.
- **Inside a browser, LeechBlock NG holds the full list**, loaded from a URL ([LeechBlock FAQ](https://www.proginosko.com/leechblock/faq/load-from-url/)). Force-installed by the holder's user policy, the user can't remove it from the managed profile ([LeechBlock FAQ](https://www.proginosko.com/leechblock/faq/remove-extension-chrome/)). A custom MV3 extension also fits: Chrome guarantees 30,000 static rules ([Chrome](https://developer.chrome.com/docs/extensions/reference/api/declarativeNetRequest)).
- **No block can alert the holder on its own; the signals are all "something stopped".** The useful ones: Gateway queries stopping for a DoH location, list fetches stopping, an extension heartbeat stopping, and an uninstall URL opening. Gateway has no built-in "no queries" alert, so a scheduled job must check.
- **The employer pushes no browser policy today.** Machine policy beats cloud user policy if they add one ([Google](https://support.google.com/chrome/a/answer/9037717)).
- **Safari and Edge are the open escapes.** Safari has no secure DNS setting and no account policy; only Screen Time reaches it. Edge can use the same Gateway DoH URL, but cloud policy for Edge needs a Microsoft 365 tenant.

## 1. Browser policy from an account the holder owns

### Chrome

**How it works.** The holder signs up for Google Cloud Identity Free on a domain they own and creates a managed account for the user. The user signs that account into Chrome, which creates a managed profile. User-level policies set in the Admin console "apply when users sign in to Chrome browser on any Windows, Mac, Linux, Android, or iOS device" ([Google](https://support.google.com/chrome/a/answer/9025411)). No enrollment token and no local file are needed. Machine-level management (a "managed browser") needs an enrollment token on the device ([Google](https://support.google.com/chrome/a/answer/15591684)), so it's out.

**Cost.**

| Item | Cost | Source |
|---|---|---|
| Cloud Identity Free | $0; "increases your user cap by 50"; includes "User policies and reporting" | [Google](https://docs.cloud.google.com/identity/docs/editions) |
| Domain verification | Required: "You can only apply policies to user accounts that are part of a domain-verified account" | [Google](https://support.google.com/chrome/a/answer/9025411) |
| A domain | About US$10–15 a year at-cost registrars **[unverified]** | — |

**Which policies a user-level (managed profile) policy can set.** A policy marked `per_profile: false` is stored in Chrome's machine-wide Local State, not in a profile ([Chromium](https://github.com/chromium/chromium/blob/main/docs/enterprise/add_new_policy.md)). A profile's cloud user policy can't set it.

| Policy | Per profile? | What it gives the blocker | Source |
|---|---|---|---|
| `ExtensionInstallForcelist` | Yes | Force-installs LeechBlock (or another Chrome Web Store extension) in the managed profile. On macOS, extensions from outside the Web Store need MDM or Chrome Enterprise Core | [Chromium](https://github.com/chromium/chromium/blob/main/components/policy/resources/templates/policy_definitions/Extensions/ExtensionInstallForcelist.yaml) |
| `URLBlocklist` | Yes | **Up to 1,000 URLs** ("You can block and allow up to 1,000 URLs"), so it can't hold the domain list | [Google](https://support.google.com/chrome/a/answer/7532419), [Chromium](https://github.com/chromium/chromium/blob/main/components/policy/resources/templates/policy_definitions/Miscellaneous/URLBlocklist.yaml) |
| `IncognitoModeAvailability` | Yes | Turns off incognito in the managed profile | [Chromium](https://github.com/chromium/chromium/blob/main/components/policy/resources/templates/policy_definitions/Miscellaneous/IncognitoModeAvailability.yaml) |
| `DeveloperToolsAvailability`, `ExtensionDeveloperModeSettings` | Yes | Default 0 already blocks DevTools on force-installed extensions. 2 blocks DevTools in the profile entirely | [Chromium](https://github.com/chromium/chromium/blob/main/components/policy/resources/templates/policy_definitions/Miscellaneous/DeveloperToolsAvailability.yaml), [Chromium](https://github.com/chromium/chromium/blob/main/components/policy/resources/templates/policy_definitions/Extensions/ExtensionDeveloperModeSettings.yaml) |
| `DnsOverHttpsMode`, `DnsOverHttpsTemplates` | **No** | Can't be locked from the holder's account | [Chromium](https://github.com/chromium/chromium/blob/main/components/policy/resources/templates/policy_definitions/Miscellaneous/DnsOverHttpsMode.yaml), [Chromium](https://github.com/chromium/chromium/blob/main/components/policy/resources/templates/policy_definitions/Miscellaneous/DnsOverHttpsTemplates.yaml) |
| `BrowserGuestModeEnabled`, `BrowserAddPersonEnabled` | **No** | Can't stop guest mode or new profiles | [Chromium](https://github.com/chromium/chromium/blob/main/components/policy/resources/templates/policy_definitions/Miscellaneous/BrowserGuestModeEnabled.yaml), [Chromium](https://github.com/chromium/chromium/blob/main/components/policy/resources/templates/policy_definitions/Miscellaneous/BrowserAddPersonEnabled.yaml) |
| `BrowserSignin` | **No** | Google: it "can only be set as a cloud policy for Chrome browsers enrolled in Chrome Enterprise Core … not as a cloud-based user policy" | [Google](https://support.google.com/chrome/a/answer/7572556) |

**How the user gets around it.**

- **Use another profile, guest mode or a new profile.** Managed profile policy doesn't reach them: for a managed profile, "other accounts (personal, guest, incognito)" aren't available for enforcement ([Google](https://support.google.com/chrome/a/answer/15591684)).
- **Delete the managed profile.** Google's admin pages don't say whether the user can delete it ([Google](https://support.google.com/chrome/a/answer/9844476)). Chrome's normal "Manage profiles, then Delete" path probably works **[test]**.
- **Wait out a machine policy.** If the employer later sets the same policy, theirs wins (§5).

**Verdict:** worth it for one thing: a force-installed extension the user can't remove from the profile they work in. It is not a lock on Chrome as a whole.

### Firefox

- **No account-pushed policy exists.** Mozilla documents policies from Windows Group Policy, Intune, configuration profiles on macOS, or `policies.json` in the app bundle or `/etc/firefox/policies` ([Mozilla](https://mozilla.github.io/policy-templates/)). All are out of bounds here. Firefox Sync carries no policy **[unverified]**.
- **Firefox isn't installed on the work Mac.** If the user installs it, it is an unmanaged escape with no lock.

### Safari

- **No account policy.** Safari takes managed settings only from configuration profiles ([Apple](https://developer.apple.com/documentation/devicemanagement/webcontentfilter)), which are out of bounds.
- **Screen Time is the only allowed layer.** See tamper-resistant-blocking.md §1 for its limits.

### Microsoft Edge

- **Cloud policy needs a Microsoft 365 tenant.** The Edge management service lives in the Microsoft 365 admin center. Policies reach users "logged into Microsoft Edge" with Microsoft Entra accounts ([Microsoft](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-management-service)). Whether a free Entra tenant qualifies is **[unverified]**.
- **Device policy wins.** "Any policies you apply with Microsoft Edge management service will be overridden if they conflict with an existing Group Policy Object (GPO) or Mobile Device Management (MDM) policy" (same source).
- **Skip it.** Point Edge's secure DNS at Gateway (§2) and treat Edge as an escape to watch.

## 2. Secure DNS pointed at Cloudflare Gateway

### Gateway side

- **Each DNS location gets its own DoH URL**: `https://<DOH_SUBDOMAIN>.cloudflare-gateway.com/dns-query`. "Gateway looks up the DNS location by its unique hostname" ([Cloudflare](https://developers.cloudflare.com/cloudflare-one/networks/resolvers-and-proxies/dns/locations/dns-resolver-ips/)).
- **A DoH-only location needs no source IP.** You can skip the IPv4 endpoint if "your users will send all DNS requests from this location using DNS over HTTPS via a browser" ([Cloudflare](https://developers.cloudflare.com/cloudflare-one/networks/resolvers-and-proxies/dns/locations/)).
- **Token auth doesn't fit browsers.** `--endpoints-doh-require-token` "requires a valid user identity or token" (same source). A browser's secure DNS setting takes only a URL, so leave it off **[unverified]**.
- **Use one location per browser.** The free plan allows 3 locations ([Cloudflare](https://www.cloudflare.com/plans/zero-trust-services/)). Separate locations give one signal per browser (§4).

| Free plan limit | Value | Fits 12,517 domains? | Source |
|---|---|---|---|
| Users | 50 | n/a | [Cloudflare](https://www.cloudflare.com/plans/zero-trust-services/) |
| DNS locations | 3 on the free plan (250 account cap) | n/a | [Cloudflare plans](https://www.cloudflare.com/plans/zero-trust-services/), [limits](https://developers.cloudflare.com/cloudflare-one/account-limits/) |
| Entries per list | 1,000 (Standard) | Yes, as 13 lists | [Cloudflare](https://developers.cloudflare.com/cloudflare-one/reusable-components/lists/) |
| Lists per account | 100 | Yes | [Cloudflare](https://developers.cloudflare.com/cloudflare-one/account-limits/) |
| DNS policies | 500 | Yes, one block policy per list if needed | [Cloudflare](https://developers.cloudflare.com/cloudflare-one/account-limits/) |
| CSV upload | under 2 MB; API at 600 requests a minute | Yes | [Cloudflare](https://developers.cloudflare.com/cloudflare-one/reusable-components/lists/) |
| Log retention | 24 hours | n/a | [Cloudflare](https://www.cloudflare.com/plans/zero-trust-services/) |
| Logpush | Not on free | n/a | [Cloudflare](https://www.cloudflare.com/plans/zero-trust-services/) |

The lists API lets a scheduled job sync the 13 lists from `combined-domains.txt` ([Cloudflare](https://developers.cloudflare.com/cloudflare-one/reusable-components/lists/)). The ratchet then depends on who can push to the domain list repo.

### Browser side

| Browser | Can point at Gateway? | Can the user turn it off? | Source |
|---|---|---|---|
| Chrome | Yes: Settings, Privacy and security, Use secure DNS, custom provider **[test]** | **Yes.** Only a machine-level `DnsOverHttpsMode` can lock it, and that's out | [Chromium](https://github.com/chromium/chromium/blob/main/components/policy/resources/templates/policy_definitions/Miscellaneous/DnsOverHttpsMode.yaml) |
| Edge | Yes, same Chromium setting **[unverified]** | Yes | — |
| Firefox (not installed) | Yes, custom DoH provider URL | Yes. Only the `DNSOverHTTPS` policy with `Locked` stops it, and that needs `policies.json` or a profile | [Mozilla](https://mozilla.github.io/policy-templates/) |
| Safari | **No.** Safari uses the system resolver | n/a | **[unverified]** |

**When Chrome turns secure DNS off by itself.** On macOS, Chrome forces secure DNS off when `HasMachineLevelPolicies()` is true and no DoH policy is set ([Chromium source](https://github.com/chromium/chromium/blob/main/chrome/browser/net/stub_resolver_config_reader.cc)). That check "ignores cloud policies which are loaded on a per-profile basis" (same source). So:

- **The holder's user policy doesn't trigger it.** The managed profile is safe to add.
- **Any employer Chrome policy would trigger it.** One Kandji-pushed `com.google.Chrome` setting would switch the Gateway layer off. Gateway queries would then stop, which §4 catches.
- **The parental-controls check is Windows-only** (same source). macOS Screen Time doesn't turn Chrome's DoH off.

**Firefox's canary domain doesn't apply.** The `use-application-dns.net` check "does not apply for users who have made the choice to turn on DoH by themselves" ([Mozilla](https://support.mozilla.org/kb/canary-domain-use-application-dnsnet)).

**Sophos.** Sophos's transparent proxy and web filter see the DoH connection to `*.cloudflare-gateway.com` on port 443. Whether Sophos blocks, inspects or passes it is **[test]**. If Sophos blocks it, Chrome in custom (secure) mode fails to resolve anything, which the user would notice at once **[test]**.

**Verdict:** Gateway is the only layer that covers every Chrome profile, guest and incognito at once. It is one click to undo, so its value is the signal when it stops.

## 3. Extensions that hold the full list

| Extension | Holds 12,517 domains? | Lock | Source |
|---|---|---|---|
| **LeechBlock NG** | Yes. "Load list of sites from URL" fetches the list "when the browser is first started and also when the options are changed". Options use local storage by default, not the size-capped sync storage | Options password, held by the holder (stored inside the extension, so readable with DevTools unless DevTools is locked) | [FAQ](https://www.proginosko.com/leechblock/faq/load-from-url/), [common.js](https://github.com/proginosko/LeechBlockNG/blob/master/common.js) |
| **Custom MV3 extension** | Yes. Enabled static rulesets are "guaranteed at least 30,000 rules"; dynamic rules allow 30,000 | Only what force-install gives | [Chrome](https://developer.chrome.com/docs/extensions/reference/api/declarativeNetRequest) |
| uBlock Origin Lite, BlockSite | Not checked | — | **[unverified]** |
| Cold Turkey extension | Needs its desktop app, which is out (issue #13) | — | **[unverified]** |

- **LeechBlock performance with 12.5k sites is [test].** Its FAQ blames slowdowns on many tabs, not list size ([FAQ](https://www.proginosko.com/leechblock/faq/slow-browser/)).
- **LeechBlock managed storage is Firefox-only**, so the holder can't push its options through Chrome policy ([FAQ](https://www.proginosko.com/leechblock/faq/managed-storage/)).
- **A custom extension must be in the Chrome Web Store** to be force-installed by user policy on a Mac ([Chromium](https://github.com/chromium/chromium/blob/main/components/policy/resources/templates/policy_definitions/Extensions/ExtensionInstallForcelist.yaml)). That costs the Web Store's one-time developer fee **[unverified]**.

### What happens when the user removes one

| How it was installed | Can the user remove it? | Source |
|---|---|---|
| Force-installed by the managed profile's policy | No, not from that profile. "A Chrome extension cannot prevent the user from uninstalling it", but force-install makes it so it "cannot be removed or disabled" | [LeechBlock FAQ](https://www.proginosko.com/leechblock/faq/remove-extension-chrome/) |
| Installed by hand | Yes, any time | same source |
| Any extension, any profile | The user can still browse from another profile or guest, where it isn't installed | [Google](https://support.google.com/chrome/a/answer/15591684) |

**An extension can report its own removal.** `runtime.setUninstallURL` sets a URL "to be opened after the extension is uninstalled" (http or https, max 1,023 characters) ([Chrome](https://developer.chrome.com/docs/extensions/reference/api/runtime#method-setUninstallURL), [MDN](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/runtime/setUninstallURL)). LeechBlock's source doesn't call it ([background.js](https://github.com/proginosko/LeechBlockNG/blob/master/background.js)). Whether it fires when the whole profile is deleted is **[unverified]**.

## 4. Signals that a block went away

| Signal | Catches | Built-in alert? | How to alert the holder | Source |
|---|---|---|---|---|
| **Gateway queries stop for a DoH location** | Secure DNS turned off, employer policy forcing DoH off, other browser in use | No | A scheduled Cloudflare Worker reads `gatewayResolverQueriesAdaptiveGroups` from the GraphQL API and sends an ntfy alert when a location goes quiet during work hours. Free-plan access to that dataset is **[test]** | [Cloudflare analytics](https://developers.cloudflare.com/cloudflare-one/insights/analytics/gateway/), [logs](https://developers.cloudflare.com/cloudflare-one/insights/logs/dashboard-logs/gateway-logs/) (logs carry DNS location and DoH subdomain) |
| **LeechBlock list fetches stop** | LeechBlock removed, profile not used | No | Serve the list from a Worker URL and log each fetch. LeechBlock fetches it at each browser start; `$T` in the URL adds a timestamp **[test]** | [FAQ](https://www.proginosko.com/leechblock/faq/load-from-url/) |
| **Extension heartbeat** | Extension disabled or removed | No | A custom extension pings healthchecks.io on a timer. Needs the custom extension from §3 | — |
| **Uninstall URL opens** | Extension removed from a profile | n/a | `setUninstallURL` points at an ntfy-forwarding URL. Custom extension only | [Chrome](https://developer.chrome.com/docs/extensions/reference/api/runtime#method-setUninstallURL) |
| **Admin console managed profile page** | Profile not seen lately | Not documented | The holder checks "Most recent report" and "Most recent policy sync" by hand. Extension and machine-policy details are **not shown for unaffiliated profiles**, which this one is | [Google](https://support.google.com/chrome/a/answer/14707830) |
| **Chrome log events** | Extension uninstall events | Activity rules exist; whether Cloud Identity Free includes them is **[unverified]** | Admin console reporting rules | [Google](https://support.google.com/chrome/a/table/13465257) |
| **Screen Time passcode use** | Screen Time passcode entered | Shown in Family Sharing | See tamper-resistant-blocking.md §1 | — |

- **"Quiet" has innocent causes.** Sleep, weekends and holidays also stop Gateway queries. Check only during work hours, and use a long grace period.
- **Safari use leaves no signal** in any of these. Gateway never sees its queries.

## 5. Does the employer already push browser policy?

Checked read-only on this Mac on 2026-12-20.

- **`/Library/Managed Preferences`** holds: `com.apple.MCX.FileVault2`, `com.apple.MCX`, `com.apple.TCC.configuration-profile-policy`, `com.apple.notificationsettings`, `com.apple.security.FDERecoveryKeyEscrow`, `com.apple.servicemanagement`, `com.apple.system-extension-policy`, `com.apple.webcontent-filter` (only a PayloadUUID; the Sophos content filter payload), `io.kandji.extensions`.
- **The per-user folder `fullchee/`** adds `com.apple.familycontrols.contentfilter` (`limitWebProxies = 0`, the existing user-level Screen Time profile), `com.apple.ironwood.support` and `complete.plist`.
- **No browser plist.** There is no `com.google.Chrome`, `org.mozilla.firefox`, `com.microsoft.Edge` or `com.apple.Safari` plist, and `complete.plist` has no browser domains.
- **Installed browsers:** Google Chrome, Microsoft Edge, Safari. Firefox isn't installed.

**No conflict today.** Two ways that can change:

- **Machine policy beats the holder's.** Chrome's order is "Platform policies, Machine cloud policies, OS-user policies, Cloud-user policies (Chrome profile)". "User cloud policies only take precedence if the associated Chrome profile is affiliated" ([Google](https://support.google.com/chrome/a/answer/9037717)). The holder's profile won't be affiliated with the employer.
- **Any machine Chrome policy turns off user-set secure DNS** (§2).
- **The employer's own Google account may carry user policy.** If the user signs Chrome into a work Google account, that profile may already have the employer's cloud user policy. Check `chrome://policy` in each profile **[test]**.

## Recommended stack

1. **Gateway DoH in Chrome and Edge.** Create two DoH-only locations, one per browser, with the domain list synced into 13 lists. Set each browser's secure DNS to its custom URL.
2. **A holder-owned managed Chrome profile.** Cloud Identity Free on the holder's domain. Force-install LeechBlock, disable incognito, set DevTools to 2. Do all browsing there.
3. **LeechBlock loads the list from a Worker URL.** The holder sets the options password. The Worker logs each fetch.
4. **One scheduled Worker raises the alerts.** It sends ntfy when a Gateway location or the list fetch goes quiet during work hours.
5. **Screen Time for Safari**, with the holder's passcode: limit Safari with an App Limit **[test]**. It's a speed bump, given the admin hole.

## To test on this Mac

- **Chrome secure DNS custom URL** resolves through Gateway and blocks a listed domain.
- **Sophos** lets DoH to `*.cloudflare-gateway.com` through.
- **The managed profile** can be deleted by the user, and what the holder sees afterwards.
- **LeechBlock** stays fast with 12,517 sites loaded from a URL.
- **Gateway GraphQL analytics** work on the free plan.
- **`chrome://policy`** in the existing work profile shows no employer user policy.
- **A Screen Time App Limit** on Safari holds against an admin account.
