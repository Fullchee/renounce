# Tamper-resistant blocking of sites and apps on macOS and iOS: research

Research for a manga, manhwa and webtoon blocker that an admin user can't quietly undo alone. Gathered 2026-11-30, against macOS 27 and iOS 27 docs.

Tags: **[unverified]** means no primary source confirmed it. **[test]** means you must confirm it on your own device and OS version.

This builds on the sibling Pomodoro research, [`macos-break-blocker.md`](../../../pomodoro/docs/research/macos-break-blocker.md). That doc already settles these points, so this one doesn't repeat them:

- **Root LaunchDaemon with KeepAlive.** An admin can still `launchctl bootout` it, but the gap is detectable.
- **A password held by someone else.** Store a salted hash in a root-owned file.
- **Off-device alerts.** Send every tamper event to ntfy, and use healthchecks.io heartbeats, so a deleted log still shows up as missing pings.
- **Monotonic time and clock-change detection.** Plus the general rule: you can't prevent tampering, but you can detect it and alert.

The list to block is `combined-domains.txt` from [Fullchee/domain-blocklist](https://github.com/Fullchee/domain-blocklist). It holds **12,517 domains** today (count of non-comment lines, 2026-11-30).

## TL;DR

- **Nothing built into Apple's consumer UI takes 12.5k domains.** Apple's documented caps are 500 URLs in the iOS `WebContentFilter` deny list and 50 domains per Screen Time API policy. The Mac Screen Time payload has no documented cap, but there's no import UI and other browsers may ignore it.
- **The only way to make "undo needs another person" real on a Mac you're admin of is MDM plus Automated Device Enrollment (ADE).** From macOS 10.15, no one, not even an admin, can remove profiles that MDM installed ([Apple](https://developer.apple.com/documentation/devicemanagement/toplevel)). ADE lets the MDM owner make the enrollment itself non-removable ([Apple](https://support.apple.com/guide/deployment/depc0aadd3fe)). Apple Business has been free since April 14, 2026 and includes MDM ([Apple Newsroom](https://www.apple.com/ae/newsroom/2026/03/introducing-apple-business/)). The other person owns that account. Your escape is then "erase the Mac", and ADE re-enrolls it at setup.
- **For a 12.5k list on the Mac, write your own content filter.** Use an `NEFilterDataProvider` system extension: no list cap, it sees every app's sockets, and it needs no supervision on macOS ([TN3134](https://developer.apple.com/documentation/technotes/tn3134-network-extension-provider-deployment)). It needs a paid Developer ID ([Apple](https://developer.apple.com/developer-id/)). MDM can then make the extension impossible to disable while SIP is on (`NonRemovableSystemExtensions`, [Apple](https://developer.apple.com/documentation/devicemanagement/systemextensions)). Turning SIP off takes a reboot into Recovery, which is a built-in delay, and the daemon can detect it.
- **On iPhone and iPad, a custom content filter needs a supervised device or a child Family Sharing account** ([TN3134](https://developer.apple.com/documentation/technotes/tn3134-network-extension-provider-deployment)). An adult "individual" Screen Time API app is capped at 50 domains per policy ([Apple](https://developer.apple.com/documentation/managedsettings/webcontentsettings/filterpolicy/specific(_:))). So on iOS, use DNS filtering locked by a supervised profile, plus Screen Time app limits with a passcode the other person holds.
- **DNS filtering (Pi-hole, NextDNS, Control D) is the cross-device layer, not the lock.** An admin can change DNS, use browser DNS over HTTPS (DoH) or a VPN. Lock it with managed browser policies (`DnsOverHttpsMode`, Firefox `DNSOverHTTPS` with `Locked`). Detect bypass with a canary check (see [Recommended stack](#recommended-stack)).

## 1. Screen Time with a passcode someone else holds

### What it can do

| | Mac | iPhone and iPad |
|---|---|---|
| **Web block list** | Content & Privacy, then Limit Adult Websites, then Customize, then Restricted list. You add one URL at a time with the Add button ([Apple](https://support.apple.com/guide/mac-help/mchlbcf0dfe2)) | Same UI. Same one-at-a-time entry |
| **Max list size** | Not documented ([Apple](https://support.apple.com/guide/mac-help/mchlbcf0dfe2)) **[unverified]** | Not documented for the UI. The MDM equivalent caps `DenyListURLs` at 500 ([Apple](https://developer.apple.com/documentation/devicemanagement/webcontentfilter)) |
| **Bulk import** | No UI. A configuration profile can carry the list (see §2, `com.apple.familycontrols.contentfilter`) | No UI |
| **Apps** | App Limits and Downtime ([Apple](https://support.apple.com/guide/mac-help/mm710ea791a4/mac)) | App Limits, Downtime, Always Allowed |
| **Other browsers** | Apple's page lists the web settings under Safari only ([Apple](https://support.apple.com/guide/mac-help/mchlbcf0dfe2)). Community reports say Chrome and Firefox aren't filtered ([Apple Community](https://discussions.apple.com/thread/254655333)); OSXDaily says they are ([OSXDaily](https://osxdaily.com/2020/07/14/how-to-block-websites-on-mac-with-screen-time)) **[test]** | WebKit-based, so all iOS browsers **[unverified]** |

### How an admin gets around it

- **Admin accounts are the hole Apple names.** Turning on Screen Time for a family member with an administrator account prompts you to make it a standard account ([Apple](https://support.apple.com/guide/mac-help/mm710ea791a4/mac)). Users report that an admin can override Screen Time settings ([MacRumors](https://forums.macrumors.com/threads/admin-rights-for-14-y-o-apple-says-std-for-screen-time-but-not-convenient.2279105)). You want to keep admin, so on a Mac, Screen Time is a speed bump at best.
- **Family Sharing gives the passcode holder a remote view.** "View when the Screen Time passcode was last used, and on which device" ([Apple](https://support.apple.com/guide/mac-help/mm710ea791a4/mac)). That is a built-in tamper signal, but only for passcode use, not for admin workarounds.
- **The rest is a browser escape.** Use any browser Screen Time doesn't filter **[test]**.

**Verdict:** good for apps on iOS (app limits with a passcode someone else holds). Weak for a 12.5k web list on either platform.

## 2. Configuration profiles and MDM

### Payloads that block

| Payload | Platforms | List size | Blocks apps? | Notes |
|---|---|---|---|---|
| `com.apple.webcontent-filter`, `FilterType = BuiltIn`, `DenyListURLs` | iOS, iPadOS, visionOS | **≤ 500 URLs**: "Limit the number of these URLs to no more than 500" | No | Substring match on URL. Dropping `www.` also blocks other subdomains ([Apple](https://developer.apple.com/documentation/devicemanagement/webcontentfilter)). On macOS only `Plugin` is supported (same source) |
| `com.apple.webcontent-filter`, `FilterType = Plugin` | iOS, macOS | Whatever your filter supports | Can block any app's traffic | Points at a third-party content filter (§3). `FilterURLs` (OS 26+) wires a URL filter. `SafariHistoryRetentionEnabled` (OS 26+) turns off private browsing (same source) |
| `com.apple.familycontrols.contentfilter` (`filterDenyList`) | macOS only | Not documented **[test]** with 12.5k | No | Manual install is allowed; supervision isn't needed ([Apple](https://developer.apple.com/documentation/devicemanagement/parentalcontrolscontentfilter)). This is the Mac Screen Time web filter, with the same browser caveat as §1 **[test]** |
| `com.apple.dnsSettings.managed` | iOS, macOS | n/a (points at a DoH or DoT server) | No | `ProhibitDisablement` works only on supervised devices. From MDM it applies only to managed Wi-Fi; a manual install also covers cellular. Deprecated in OS 27 for the declarative `com.apple.configuration.network.dns-settings` ([Apple](https://developer.apple.com/documentation/devicemanagement/dnssettings)) |
| Declarative `com.apple.configuration.app.settings` (`DeniedApps`, `DeniedBinaries`) | iOS 27, macOS 27, supervised | Not documented | **Yes** | On macOS an Endpoint Security client denies binaries by `TeamID`, `SigningID` or `CDHash`, and alerts the user ([Apple](https://developer.apple.com/documentation/devicemanagement/allowing-and-denying-apps-and-binaries)) |
| `com.apple.applicationaccess.new` (`pathDenyList`) | macOS | Not documented | Yes, by path | Deprecated in macOS 27. Manual install is allowed ([Apple](https://developer.apple.com/documentation/devicemanagement/parentalcontrolsapplicationrestrictions)) |
| `com.apple.system-extension-policy` (`NonRemovableSystemExtensions`) | macOS 15+, MDM only | n/a | n/a | The extension "can't be disabled or uninstalled when SIP is enabled". Needs user-approved MDM ([Apple](https://developer.apple.com/documentation/devicemanagement/systemextensions)) |

### Who can remove a profile

| How it got there | Who can remove it | Source |
|---|---|---|
| Manual install, no lock | Any admin, in System Settings | [Apple](https://support.apple.com/guide/deployment/depc0aadd3fe) |
| Manual install, `PayloadRemovalDisallowed` and no removal password | Any admin: "removing the profile requires admin auth" | [Apple](https://developer.apple.com/documentation/devicemanagement/toplevel) |
| Manual install with `com.apple.profileRemovalPassword` | Only with the password. `profiles remove` "requiring a removal password without the correct password will fail" (`man profiles`). On iOS this needs supervision; on macOS it doesn't | [Apple](https://developer.apple.com/documentation/devicemanagement/profileremovalpassword) |
| Installed by MDM | "As of macOS 10.15, users can never remove MDM profiles, not even the admin." Removing the *enrollment* removes them all | [Apple](https://developer.apple.com/documentation/devicemanagement/toplevel), [Apple](https://support.apple.com/guide/deployment/depc0aadd3fe) |
| MDM via Automated Device Enrollment | You "can choose whether the user can remove the enrollment profile, or whether only the device management service can remove it". A non-removable one needs MDM or an erase | [Apple](https://support.apple.com/guide/deployment/depc0aadd3fe) |

**A manual profile with a removal password is the cheapest real lock on a Mac.** The other person sets the password. Gaps:

- **Root may edit the profile store.** `/private/var/db/ConfigurationProfiles` showed only the `sunlnk` flag on this Mac (`ls -lO`), not `restricted`. So root may be able to tamper with stored profiles **[test]**.
- **The 500-entry cap doesn't apply on macOS.** The Mac payload (`familycontrols.contentfilter`) has no stated cap, but may be Safari-only **[test]**.
- **No alert.** Detect removal yourself: the root daemon runs `profiles list` and sends an ntfy alert when the identifier disappears.

### ADE on your own Mac

- **Apple Business is free and has MDM built in.** It launched April 14, 2026 "as a free service", with "built-in mobile device management (MDM)" ([Apple Newsroom](https://www.apple.com/ae/newsroom/2026/03/introducing-apple-business/)).
- **An existing Mac can join.** Apple Configurator for iPhone adds it. It needs Apple silicon or a T2 chip and macOS 12.0.1+, and an already set-up Mac must be erased first ([Apple](https://support.apple.com/guide/business/axm200a54d59)).
- **The first 30 days are escapable.** A device added this way has "a 30-day provisional period to release the device" (same source). It becomes locked only after that.
- **Eligibility is the open question.** Apple Business Manager used to require a legal organization with a D-U-N-S number ([Apple](https://support.apple.com/guide/apple-business-manager-m/aside/axm26e3e3366/web)). Whether an individual can sign up for the new Apple Business is **[unverified]**.
- **Who holds what.** The other person owns the Apple Business account. Your Mac is assigned to its built-in MDM, and the enrollment is set to non-removable.
- **What an admin can still do:**
  - **Erase the Mac.** Setup Assistant re-enrolls it through ADE. That costs hours and needs an internet connection to finish setup.
  - **Boot into Recovery and turn off SIP.** That's a reboot; whether it unlocks the profile store is **[test]**.
  - **Bypass with another device.** Nothing on the Mac stops a phone.
- **Self-hosted MDM is possible but heavier.** NanoMDM (MIT) is "a minimalist Apple MDM server". You must supply SCEP, TLS and enrollment profiles, and it has no DEP API client ([GitHub](https://github.com/micromdm/nanomdm)). It also needs an APNs MDM push certificate. The built-in Apple Business MDM avoids all of that.

## 3. Writing your own: Network Extension and the Screen Time API

### Deployment rules ([TN3134](https://developer.apple.com/documentation/technotes/tn3134-network-extension-provider-deployment))

| Provider | macOS | iOS |
|---|---|---|
| **Content filter** (`NEFilterDataProvider`) | System extension, 10.15+, **no supervision needed** | Supervised devices only, *or* a Screen Time API app on a **child** account (under 18, in an iCloud family, parent approves), *or* per-app on managed devices |
| **DNS proxy** (`NEDNSProxyProvider`) | System extension, 10.15+ | Supervised only (or per-app on managed devices) |
| **URL filter** (`NEURLFilterManager`) | App extension, 26.0+ | App extension, 26.0+ |

#### Content filter (`NEFilterDataProvider`)

- **Sees every app's flows**, and can block when a flow opens or after it sees some bytes ([Apple](https://developer.apple.com/documentation/networkextension/nefilterdataprovider)). There's no list cap: you keep the 12.5k domains in a `Set<String>`.
- **Hostnames are only given for some apps.** `remoteHostname` "is only populated for flows originating from create-by-name APIs like URLSession or Network" ([Apple](https://developer.apple.com/documentation/networkextension/nefiltersocketflow/remotehostname)). Chrome and Firefox use their own DNS, so you must read the TLS SNI from the first outbound bytes **[unverified]**.
- **Encrypted Client Hello (ECH) hides the SNI.** Chrome turned ECH on by default in Chrome 117 ([Chasers](https://chasersystems.com/blog/disabling-encrypted-clienthello-in-google-chrome-and-why/)). Turn it off with the `EncryptedClientHelloEnabled` policy (Chromium, [Microsoft Edge docs](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-browser-policies/encryptedclienthelloenabled)) and Firefox's `DisableEncryptedClientHello` ([Mozilla policy templates](https://mozilla.github.io/policy-templates/)).
- **Encrypted DNS switch.** `NEFilterManager.disableEncryptedDNSSettings` exists on macOS 15+ but is undocumented ([Apple](https://developer.apple.com/documentation/networkextension/nefiltermanager/disableencrypteddnssettings)) **[test]**.
- **Needs a paid account.** You need the `content-filter-provider-systemextension` entitlement, "when signed with a Developer ID profile" ([Apple](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.networking.networkextension)). Only the Account Holder in the Apple Developer Program can make a Developer ID certificate ([Apple](https://developer.apple.com/developer-id/)).
- **The free alternative breaks the design.** Without notarization you'd have to turn off SIP to load the extension ([Apple](https://developer.apple.com/documentation/driverkit/debugging-and-testing-system-extensions)). That removes the protection the whole design relies on.

#### DNS proxy (`NEDNSProxyProvider`)

- **Simpler than a content filter**, but browser DoH goes around it, because DoH is just HTTPS.

#### URL filter (`NEURLFilterManager`, OS 26+)

- **Built for huge lists.** It "supports filtering millions of URLs" with an on-device Bloom filter and a Private Information Retrieval (PIR) server you host ([Apple](https://developer.apple.com/documentation/networkextension/url-filters)).
- **It only covers WebKit and URLSession**, plus browsers that opt in (same source). So Chrome and Firefox on Mac aren't covered.
- **Too much work here.** It needs a PIR server and CloudKit registration.

### What `sudo` can do to a content filter system extension

| Bypass | Defence | Detectable? |
|---|---|---|
| Turn the filter off in System Settings, Network, Filters **[unverified]** | The `WebContentFilter` payload from MDM. `NonRemovableFromUISystemExtensions` (macOS 15+) blocks disabling it from System Settings or Finder ([Apple](https://developer.apple.com/documentation/devicemanagement/systemextensions)) | Yes. The daemon checks `NEFilterManager.isEnabled` |
| Uninstall the extension or delete the app | `NonRemovableSystemExtensions`: "can't be disabled or uninstalled when SIP is enabled" (same source) | Yes |
| `systemextensionsctl reset` ("removes all system extensions", `man systemextensionsctl`) | Expected to need SIP off **[test]** | Yes |
| Kill the extension process | launchd and the NE framework restart it **[unverified]** | Short gap |
| Turn off SIP (Recovery, reboot) | None. That is the built-in delay | Yes: `csrutil status` at boot, then ntfy |
| VPN or proxy app | The filter sees the VPN app's own flows. Block known VPN apps with `DeniedBinaries` (§2) | Partly |

### Screen Time API (FamilyControls, ManagedSettings)

- **iOS and iPadOS only.** `AuthorizationCenter` is iOS 15+ and iPadOS 15+, and `.individual` is iOS 16+ ([Apple](https://developer.apple.com/documentation/familycontrols/authorizationcenter), [Apple](https://developer.apple.com/documentation/familycontrols/familycontrolsmember/individual)). The docs list no native macOS support. The framework page lists Mac Catalyst, but `AuthorizationCenter` doesn't ([Apple](https://developer.apple.com/documentation/familycontrols)).
- **Hard caps of 50:**
  - `WebContentSettings.FilterPolicy.specific(_:)`: "Your app can block up to 50 web domains at once" ([Apple](https://developer.apple.com/documentation/managedsettings/webcontentsettings/filterpolicy/specific(_:))).
  - `ShieldSettings.webDomains`: up to 50 web domain tokens ([Apple](https://developer.apple.com/documentation/managedsettings/shieldsettings/webdomains-swift.property)).
  - `ShieldSettings.applications`: up to 50 app tokens ([Apple](https://developer.apple.com/documentation/managedsettings/shieldsettings/applications-swift.property)).
- **Named stores might raise the cap, untested.** `ManagedSettingsStore(named:)` exists ([Apple](https://developer.apple.com/documentation/managedsettings/managedsettingsstore)). Whether each store gets its own 50, and how many stores are allowed, is **[unverified]**. Even 50 × 50 = 2,500 is below 12.5k.
- **Tamper resistance depends on the account type.** Child authorization stops the child from deleting the app and from signing out of iCloud ([Apple](https://developer.apple.com/documentation/familycontrols)). The docs don't say an individual gets the same protection, so assume an adult can revoke it in Settings **[unverified]**.
- **Entitlement.** Development works with the capability. App Store or TestFlight distribution needs Apple's approval of the Family Controls entitlement ([Apple](https://developer.apple.com/documentation/familycontrols/requesting-the-family-controls-entitlement)).
- **Best fit:** apps, not the domain list. Shield the 5–10 reader apps by token.

## 4. DNS filtering across devices

| Service | Custom list size | Bulk import | Source |
|---|---|---|---|
| **Pi-hole** (you run it) | No practical cap. It already loads `combined-domains.txt` through gravity | Adlist URL | [domain-blocklist README](https://github.com/Fullchee/domain-blocklist) |
| **Control D** | "You can have up to 10,000 Custom Rules". Blocking `domain.com` also blocks its subdomains | Not documented on that page | [Control D](https://docs.controld.com/docs/custom-rules) |
| **AdGuard DNS** | "Personal — 1K, Team — 5K, Enterprise — 100K" rules. A custom list over the cap "will be disabled automatically" | Custom blocklist by URL | [AdGuard](https://adguard-dns.io/kb/private-dns/setting-up-filtering/blocklists/) |
| **NextDNS** | No published cap. Users suspect an unpublished enforcement cap above ~10k | API; the UI adds one at a time | [NextDNS forum](https://help.nextdns.io/t/g9ygk1n/denylist-maximum) **[unverified]** |

- **12,517 domains already exceeds** Control D (10k) and AdGuard Personal and Team. Collapsing to registrable domains might fit **[test]**.
- **Locking it on devices.** Install a `com.apple.dnsSettings.managed` profile pointing at the provider's DoH URL. Only supervised devices can stop the user disabling it (`ProhibitDisablement`). From MDM it applies only to managed Wi-Fi ([Apple](https://developer.apple.com/documentation/devicemanagement/dnssettings)).

### How a sudo user gets around DNS filtering

1. **Change DNS.** Use `networksetup -setdnsservers`, or remove the DNS profile (an admin can remove manual profiles; §2).
2. **Browser DoH.** Chrome or Firefox resolve through their own DoH provider. Block it with `DnsOverHttpsMode` set to `off` (Chrome) and `DNSOverHTTPS` with `Enabled: false, Locked: true` (Firefox: "`Locked` prevents the user from changing DNS over HTTPS preferences", [Mozilla](https://mozilla.github.io/policy-templates/)).
3. **iCloud Private Relay.** Your resolver can turn it off by returning NXDOMAIN for `mask.icloud.com` and `mask-h2.icloud.com` ([Apple](https://developer.apple.com/support/prepare-your-network-for-icloud-private-relay/)). Add both to the Pi-hole list.
4. **VPN.** NextDNS's "Block Bypass Methods" targets VPNs, proxies and DoH providers. Users report VPNs that use hard-coded IPs still get through ([NextDNS forum](https://help.nextdns.io/t/h7y8dwf/protonvpn-and-ipvanish-are-not-being-blocked-by-nextdns)).
5. **Leave home.** Pi-hole only covers the home network.

**Alert idea: a canary check.** Every 5 minutes, the root daemon resolves a domain from the list through the system resolver. If the domain is still blocked, it pings healthchecks.io; if not, it skips the ping. A changed DNS, a removed profile, a VPN or a dead daemon all produce the same missed ping. This reuses the Pomodoro alert setup.

## 5. Browser policies

| Browser | Block list policy | Cap | Other locks | Source |
|---|---|---|---|---|
| **Chrome** (and Edge) | `URLBlocklist`, with `[*.]example.com` matching subdomains | **1,000** entries historically. Raised to **1,500** in Chromium on 2024-12-27; extra entries are ignored | `DnsOverHttpsMode`, `EncryptedClientHelloEnabled`, `IncognitoModeAvailability` | [Chromium commit](https://chromium.googlesource.com/chromium/src/+/8e6a6ff244943f861837f6545871ab367033e8b9), [Chrome Enterprise](https://chromeenterprise.google/policies/url-patterns/), [Edge docs](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-browser-policies/encryptedclienthelloenabled) |
| **Firefox** | `WebsiteFilter` with match patterns | "The arrays are limited to 1000 entries each" | `DNSOverHTTPS` with `Locked`, `DisableEncryptedClientHello` | [Mozilla](https://mozilla.github.io/policy-templates/) |
| **Safari** | No URL block list policy. It relies on the system filter (§1–§3) | n/a | `SafariHistoryRetentionEnabled` turns off private browsing (OS 26+) | [Apple](https://developer.apple.com/documentation/devicemanagement/webcontentfilter) |

- **Where policies live on macOS.** A configuration profile, or for Firefox, `policies.json` in `Firefox.app/Contents/Resources/distribution` ([Mozilla](https://mozilla.github.io/policy-templates/)). An admin can edit either unless MDM installed the profile.
- **Browser lists can't hold 12.5k.** Use browser policies to close bypasses (DoH, ECH, incognito, extensions), not to hold the list. LeechBlock, already in your repo, stays a per-profile extra.
- **Uninstalling a browser is a bypass.** Deny unmanaged browsers with `DeniedBinaries` (§2).

## Comparison

| Mechanism | Max list | Blocks apps? | Devices | How a sudo user removes it | Delay or alert you can add |
|---|---|---|---|---|---|
| Screen Time UI and passcode | Undocumented, one at a time | Yes (limits) | Mac, iOS | Mac: admin overrides it, or uses another browser **[test]** | Passcode-use log shows on the family device |
| `familycontrols.contentfilter` profile with removal password | Undocumented **[test]** | No | Mac | Needs the password. Root may edit the profile store **[test]** | Daemon polls `profiles list`, then ntfy |
| `webcontent-filter` BuiltIn deny list | **500** | No | iOS | Supervised: can't. Unsupervised: delete profile | MDM inventory shows it missing |
| MDM profiles with ADE (Apple Business) | Per payload | Yes (`DeniedApps` and `DeniedBinaries`, OS 27) | Mac, iOS | Can't. Only an erase works, and it re-enrolls | Erase takes hours; the MDM owner sees check-ins stop |
| Own `NEFilterDataProvider` system extension | **None** (your code) | Yes (blocks their traffic) | Mac (iOS only if supervised or child) | Turn off SIP from Recovery, then remove. With MDM non-removable, nothing else works | Reboot to Recovery; daemon alerts on SIP off, filter disabled, or missed heartbeat |
| Screen Time API app (individual) | **50** per policy | Yes, 50 tokens | iOS | Revoke in Settings **[unverified]** | `DeviceActivityMonitor` callbacks **[unverified]** |
| URL filter (OS 26+) | Millions | No | Mac, iOS | Not documented **[unverified]** | Needs a PIR server; Chrome and Firefox aren't covered |
| Pi-hole | None | Only by domain | Home network | Change DNS, DoH, VPN, leave home | Canary ping to healthchecks.io |
| Control D, NextDNS, AdGuard with DNS profile | 10k, unclear, 1k–100k | Only by domain | All, anywhere | Delete the profile (unless supervised), DoH, VPN | Canary ping; provider logs show the device going quiet |
| Chrome or Firefox policies | 1,000–1,500 | No | Mac | Edit the plist or `policies.json`, or use another browser | Only if MDM installed them |

## Recommended stack

1. **Mac, filter:** an `NEFilterDataProvider` system extension holding the full list. Load it from the repo's raw URL, then cache it in a root-owned file. Ship it with the Pomodoro-style root daemon, password and alerts. Turn off QUIC and ECH in browsers so the SNI stays readable.
2. **Mac, lock:** enroll the Mac in Apple Business through ADE, with the other person as owner. Push a `WebContentFilter` Plugin payload, `SystemExtensions` with `NonRemovableSystemExtensions`, Chrome and Firefox policies (DoH off, ECH off, no incognito), and `DeniedBinaries` for other browsers and VPN apps. If Apple Business won't take an individual, fall back to a manual profile with a removal password the other person holds.
3. **iPhone and iPad:** supervise them through the same Apple Business account. Push the DNS settings with `ProhibitDisablement`, pointing at a resolver that holds the list. Use Screen Time app limits for the reader apps, with a passcode the other person holds.
4. **Alerts:** the daemon checks four things: SIP status, `NEFilterManager.isEnabled`, the profile's presence, and the canary DNS result. Each failure sends an ntfy push, and every check that passes sends a healthchecks.io ping.
