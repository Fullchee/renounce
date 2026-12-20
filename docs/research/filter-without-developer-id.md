# Which filter enforces the domain list without a Developer ID: research

Research for [issue #3](https://github.com/Fullchee/renounce/issues/3). Gathered 2026-12-20, against macOS 27.2.1 on Apple silicon. Terms are in [GLOSSARY.md](../../GLOSSARY.md).

Tags: **[unverified]** means no primary source confirmed it. **[test]** means you must confirm it on the device.

This extends [tamper-resistant-blocking.md](tamper-resistant-blocking.md). That file covers DNS services (§4), browser policies (§5) and Apple's payloads (§2). This file adds the filters that someone else already signs, and corrects three points in that file (see [Corrections](#corrections-to-the-earlier-research)).

Hard limits: no Apple Developer Program fee, no erase of the Mac, the user keeps admin and sudo.

## TL;DR

- **No filter inside the hard limits stops a user with sudo.** Each one can hold the list. None can hold itself in place. The lock is a separate decision, and the best one available is "holder-gated profile plus tamper alert".
- **Filter that fits best: Cloudflare Zero Trust Gateway, free plan.** It takes 100 lists of 1,000 hostnames (100,000 total), loads by API, costs $0, and the holder can own the account. It needs no app: a DNS profile points the Mac at its DNS over HTTPS (DoH) address.
- **Runner-up: a root DNS daemon on the Mac** (dnscrypt-proxy, AdGuard Home or blocky). No cap, free, and two of them load the list from a URL. `sudo launchctl bootout` stops it, and nothing documented prevents that.
- **Capped services fail.** NextDNS now publishes a cap of 5,000. Control D caps at 10,000. AdGuard DNS needs the $89.97 per month tier.
- **Collapsing to registrable domains does not rescue them.** The list shrinks from 12,517 to 11,999. That is still over 10,000, and the collapsed list blocks shared hosts such as `free.fr` and `wordpress.com`.
- **Signed Network Extension filters do not help.** LuLu cannot match hostnames in Chrome. Little Snitch can, but its lock is the Mac admin password, which the user has.
- **Best lock without an erase:** a manually installed profile with a removal password that the holder sets. It carries the DNS settings and the browser policies. Whether root can edit the profile store is **[test]**.
- **New fact that changes the lock options:** a Mac enrolled without an erase (Device Enrollment) counts as supervised from macOS 11. Supervised-only keys then apply. The admin can still unenroll in one step, and that removes everything.

## 1. What "fits" means here

A filter must pass four checks:

1. **Signed by someone else**, or needs no Apple entitlement at all.
2. **Holds 12,517 hostnames today**, plus a few hundred more each month.
3. **Covers every browser**, not only Safari.
4. **Can be locked** so that undoing it needs the holder, or at least alerts the holder.

Checks 1 to 3 have clear winners. Check 4 has none: see [§5](#5-locks-without-supervision-by-erase).

## 2. Does collapsing the list help?

I counted the live list on 2026-12-20 against the [Public Suffix List](https://publicsuffix.org/list/public_suffix_list.dat).

| Collapse rule | Entries | Fits 10,000? | Fits 5,000? |
|---|---|---|---|
| None (the list as shipped) | 12,517 | No | No |
| Drop hosts whose parent is also listed (no new blocking) | 12,456 | No | No |
| Registrable domain, full Public Suffix List | 11,999 | No | No |
| Registrable domain, ICANN suffixes only | 11,924 | No | No |

- **The list is already close to one host per site.** Collapsing saves 518 entries, about 4%.
- **Collapsing widens the block.** 971 registrable domains are on the list only through a subdomain. The collapsed list blocks the whole of `free.fr` (177 hosts listed), `tripod.com` (33), `forumactif.com` (26), `sourceforge.net` (12), `wordpress.com` (9) and `yahoo.com` (6).
- **The ICANN-only rule is worse.** It blocks all of `blogspot.com` (51 hosts listed), `altervista.org`, `appspot.com` and `github.io`.
- **Growth removes the last margin.** At a few hundred hosts per month, a 10,000 cap falls further behind every month.

**Verdict:** collapsing does not make any capped service fit. Keep the list as shipped.

## 3. Hosted DNS services

Each one filters by DNS, so it covers every app that uses the system resolver. Browsers with their own DoH go around it until a browser policy turns that off (see [§6](#6-bypasses-and-the-policy-that-closes-each)).

| Service | Custom deny cap | Fits 12,517? | List loading | Subdomains and patterns | Cost for a fitting tier |
|---|---|---|---|---|---|
| **Cloudflare Zero Trust Gateway** (Free) | 100 lists × 1,000 entries, 500 DNS policies | **Yes**, 13 lists | API or CSV. No URL subscription | No wildcards in hostname lists. Regex operator in policies | **$0**, 50 users |
| **Control D** | 10,000 custom rules | No | API bulk add, folder JSON import. No URL subscription | `domain.com` blocks subdomains. `*` wildcards. No regex | $3 per month, does not fit |
| **NextDNS** | 5,000 entries per list per profile | No | API only | An entry blocks its subdomains. No wildcards or regex | CA$2.79 per month, does not fit |
| **AdGuard DNS** | Personal 1,000. Team 5,000, sold in multiples up to 50,000 | Only Team ×3 (15,000) | Blocklist by URL, or API | `\|\|example.org^`, `*` and `/regex/` | $89.97 per month |
| **CleanBrowsing** | 500 to 1,500 per profile | No | n/a | n/a | Fails |
| **Mullvad DNS** | Preset lists only | No | n/a | n/a | Fails |

### Cloudflare Zero Trust Gateway (Free)

- **Cap.** "Lists | 100", "Entries per list (Standard users) | 1,000", "DNS policies per account | 500" ([Cloudflare](https://developers.cloudflare.com/cloudflare-one/account-limits/)). The ceiling is 100,000 hostnames, about 24 years of growth at 300 per month.
- **Loading.** Create and append lists through `POST /accounts/$ACCOUNT_ID/gateway/lists`. "You can send 600 requests to the Gateway Lists endpoint per minute." A CSV "must be smaller than 2 MB" ([Cloudflare](https://developers.cloudflare.com/cloudflare-one/reusable-components/lists/)). There is no URL subscription, so a script must push the list.
- **Patterns.** "Hostname lists do not support wildcard entries (`*.example.com`). You will need to add domains as exact matches" (same page). Whether a list entry also blocks its subdomains is **[test]**. The list is hostnames already, so exact matching is enough.
- **One policy covers many lists.** A DNS policy can match `any(dns.domains[*] in $<LIST_UUID>)` for several lists. A "matches regex" operator exists ([Cloudflare](https://developers.cloudflare.com/cloudflare-one/traffic-policies/dns-policies/)).
- **Cost.** "$0 forever", "50 user limit". Logs are kept "up to 24 hours" ([Cloudflare](https://www.cloudflare.com/plans/zero-trust-services/)).
- **No app needed.** `https://<YOUR_DOH_SUBDOMAIN>.cloudflare-gateway.com/dns-query` works "without needing to install the Cloudflare One Client" ([Cloudflare](https://developers.cloudflare.com/cloudflare-one/networks/resolvers-and-proxies/dns/dns-over-https/)). An Apple DNS profile can point at it.
- **App lock is weak.** The client has "Lock device client switch" and hourly admin override codes ([Cloudflare](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/warp/configure-warp/warp-settings/)). The local file wins, though: "the Cloudflare One Client will always give precedence to settings on the local device" ([Cloudflare](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/warp/deployment/mdm-deployment/)). A user with sudo can edit `/Library/Application Support/Cloudflare/mdm.xml`.
- **Ratchet.** The holder owns the Cloudflare account. The user gets an API token that can only append to lists **[unverified]**: token scopes at that grain were not checked.
- **Bypass help.** "Anonymizer" and "DNS Tunneling" categories exist ([Cloudflare](https://developers.cloudflare.com/cloudflare-one/traffic-policies/domain-categories/)). No documented recipe for DoH endpoints or the Firefox canary domain **[unverified]**.

### Control D

- **Cap.** "You can have up to 10,000 Custom Rules" ([Control D](https://docs.controld.com/docs/custom-rules.md)). Per profile or per account is not stated **[unverified]**.
- **Loading.** `POST /profiles/{profile_id}/rules` takes a `hostnames[]` array ([Control D](https://docs.controld.com/reference/post_profiles-profile-id-rules.md)).
- **Mac client.** `ctrld` is a root service that redirects DNS with `pf`, not a Network Extension ([Control D](https://docs.controld.com/docs/dns-intercept.md)). System extension payloads cannot pin it.
- **Lock.** A deactivation PIN exists. The vendor adds: "if they have admin privileges, they can remove the app from their device. You should prevent this using your MDM/RMM tool" ([Control D](https://docs.controld.com/docs/prevent-deactivation.md)).
- **Bypass help.** "By default, Control D will block `mask.icloud.com` and `mask-h2.icloud.com`" ([Control D](https://docs.controld.com/docs/icloud-private-relay.md)).
- **Verdict:** fails on the cap, even after collapsing.

### NextDNS

- **Cap, now published.** "Each profile can store **5,000 entries per list**, including inactive entries." A write over the cap returns HTTP 400 with `listLimitExceeded` ([NextDNS API](https://docs.nextdns.io/api-reference/profiles/domain-lists.md)).
- **Ratchet.** Sharing roles exist: a Viewer cannot change settings ([NextDNS API](https://docs.nextdns.io/api-reference/profiles/sharing.md)).
- **Lock.** The profile generator offers "Prohibit Disablement", which needs a supervised device ([NextDNS](https://apple.nextdns.io/)).
- **Verdict:** fails on the cap.

### AdGuard DNS

- **Cap.** "Personal — 1K, Team — 5K, Enterprise — 100K" ([AdGuard](https://adguard-dns.io/kb/private-dns/setting-up-filtering/blocklists/)). The pricing page sells Team in multiples of 5,000 ([AdGuard](https://adguard-dns.io/en/license.html)).
- **Loading.** It is the only hosted service that subscribes to a list URL: "you can add custom blocklists via URL" ([AdGuard](https://adguard-dns.io/en/blog/adguard-dns-v2-20.html)). A list over the cap "will be disabled automatically".
- **Verdict:** fits only at $89.97 per month. Fails on cost.

## 4. Filters that run on the Mac

### Signed Network Extension apps

| App | Takes our list? | Hostname match in Chrome? | Lock | Cost | Verdict |
|---|---|---|---|---|---|
| **LuLu** 4.6 (Objective-See) | Yes, file or URL, reloaded daily | **No**, IP only | Admin password | Free | Fails on Chrome |
| **Little Snitch** 6 and 7 | Yes, by URL, hourly to weekly | Yes, through DNS and SNI | Admin password | Paid **[unverified]** price | Fails on the lock |
| **AdGuard for Mac** | User rules, filter lists | Yes **[unverified]** | None documented | CA$47.40 per year **[unverified]** | Not enough documented |
| **Cold Turkey Blocker** | Text file import, `*` wildcard | Through its browser extensions | Password lock (Pro) | One payment **[unverified]** price | Extension-based, see below |
| **Freedom** | 50 sites per paste | n/a | n/a | n/a | Fails on import |
| **SelfControl** | hosts file and `pf` | Yes | Timer, 24 h maximum | Free | Timer only, no holder |
| **Radio Silence, Murus** | No | n/a | n/a | n/a | Per-app or IP only |

#### LuLu

- **List.** "The list can be a local file, or remote url" and "remote files will be (re)loaded once a day" ([Objective-See](https://objective-see.org/products/lulu.html)).
- **Exact match only.** The code checks set membership on the URL, the host and the host without `www.`. It has no subdomain or wildcard match ([BlockOrAllowList.m](https://raw.githubusercontent.com/objective-see/LuLu/master/LuLu/Extension/BlockOrAllowList.m)).
- **Chrome is not covered.** "for browsers (such as Chrome), that do not leverage these frameworks, only ip address based blocking is supported" (product page).
- **IDs.** Team `VBG97UB4TA`, extension `com.objective-see.lulu.extension` (repo).

#### Little Snitch

- **List.** "you can add it manually by providing its URL." A domain entry blocks "the domains themselves and all computer names in the domains" ([Objective Development](https://help.obdev.at/littlesnitch6/concepts-blocklists)). No cap is published **[unverified]**.
- **Matching.** It uses the Network Extension hostname, sniffed DNS answers and the TLS Server Name Indication (SNI). With no unique name it "uses the Internet address for rule matching" ([Objective Development](https://help.obdev.at/littlesnitch6/adv-server-names)). Encrypted Client Hello (ECH) hides the SNI **[test]**.
- **Lock.** Settings unlock with "an administrator password" ([Objective Development](https://help.obdev.at/littlesnitch6/pref-security)). The user is an admin, so this is no lock.
- **Removal.** Trash the app, or delete the extension in System Settings ([Objective Development](https://help.obdev.at/littlesnitch6/adv-enterprise-deployment)).
- **IDs.** Team `MLZF7K7B5R`, extension `at.obdev.littlesnitch.networkextension` ([Objective Development](https://obdev.at/support/littlesnitch/x0swo)). A device management service can name these in `NonRemovableSystemExtensions`.

#### Cold Turkey Blocker

- **List.** Imports a "plain text file (.txt) with one entry per line" ([Cold Turkey](https://getcoldturkey.com/support/user-guide/)). No cap is published **[unverified]**.
- **Lock.** "a password can be used… useful… for parents or someone with an accountability partner". "The uninstaller will always be blocked during a locked block" (same page).
- **Coverage.** It works through browser extensions, and blocks browsers it does not support after a 60 second grace period (same page).
- **Gap.** How it resists root on macOS is not documented **[test]**. It is the only product here with a holder password built in.

### Root DNS daemons (no Apple entitlement needed)

| Daemon | Loads a URL? | Patterns | Capacity statement | Reload |
|---|---|---|---|---|
| **dnscrypt-proxy** | No, a helper script builds the file | A name blocks its subdomains. Globs and regex | "extremely fast at matching prefixes" | `enable_hot_reload` |
| **AdGuard Home** | **Yes**, `filters` → `url` | Adblock syntax, hosts, regex | None stated **[unverified]** | Hourly setting |
| **blocky** | **Yes**, "external link (http/https) or local file" | Hosts, wildcards, regex | "multi-million entry lists… roughly 10 bytes per entry" | Every 4 h by default |
| **dnsmasq** | No | `address=/example.com/` blocks subdomains | Lookup time grows "as log-to-base-2 of the number of domains" | `hostsdir` auto-reads |
| **unbound** | RPZ zone by URL | `local-zone … always_nxdomain`, RPZ wildcards | None stated **[unverified]** | Zone refresh |
| **Pi-hole** | n/a | n/a | n/a | macOS is not supported |

Sources: [dnscrypt-proxy filters](https://github.com/DNSCrypt/dnscrypt-proxy/wiki/Filters), [AdGuard Home configuration](https://github.com/AdguardTeam/AdGuardHome/wiki/Configuration), [blocky configuration](https://0xerr0r.github.io/blocky/latest/configuration/), [dnsmasq man page](https://thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html) and [changelog](https://thekelleys.org.uk/dnsmasq/CHANGELOG), [unbound RPZ](https://unbound.docs.nlnetlabs.nl/en/latest/topics/filtering/rpz.html), [Pi-hole prerequisites](https://docs.pi-hole.net/main/prerequisites/).

- **All are free and have no list cap.** 12,517 names is small for each of them.
- **Running as root.** The Homebrew formula for dnscrypt-proxy sets `require_root true` and `keep_alive true`, and listens on `127.0.0.1:53` ([Homebrew](https://raw.githubusercontent.com/Homebrew/homebrew-core/HEAD/Formula/d/dnscrypt-proxy.rb)).
- **Port 53 clash.** "`mDNSResponder` listens to port 53 when applications using the native hypervisor run", such as Docker ([dnscrypt-proxy](https://github.com/DNSCrypt/dnscrypt-proxy/wiki/Installation-macOS)) **[test]**.
- **Pointing the Mac at it is the weak step.** `networksetup -setdnsservers` sets it, and the same command unsets it.
- **A DNS profile needs encrypted DNS.** `DNSProtocol` takes only `HTTPS` or `TLS` ([Apple](https://developer.apple.com/documentation/devicemanagement/dnssettings/dnssettings-data.dictionary)). The daemon must then serve DoH on localhost with a trusted certificate. dnscrypt-proxy has `[local_doh]` for this: "the certificate has to be trusted" ([dnscrypt-proxy](https://github.com/DNSCrypt/dnscrypt-proxy/wiki/Local-DoH)). Whether macOS 27 accepts `https://127.0.0.1…` as `ServerURL` is **[test]**.
- **Stopping it.** `sudo launchctl bootout` stops any LaunchDaemon. No payload was found that prevents this **[unverified]**.

### Built into macOS

- **`/etc/hosts`.** "The hosts file is read by mDNSResponder(8) and used to supply results for calls to getaddrinfo(3)" (`man 5 hosts`). It has no wildcards. It is what the user already undoes alone.
- **`pf`.** It filters by IP address only: names resolve "at ruleset load-time" (`man pf.conf`). It can still block outbound port 53 and 853 to every resolver except the chosen one **[test]**.
- **`com.apple.familycontrols.contentfilter`.** Not deprecated, manual install allowed, `filterDenyList` available from macOS 15.2 ([Apple](https://developer.apple.com/documentation/devicemanagement/parentalcontrolscontentfilter)). No cap is documented **[test]**. Coverage outside Safari is not stated **[test]**.

## 5. Locks without supervision by erase

### What Apple documents

| Lock | Needs an erase? | Who can undo it | What it can carry |
|---|---|---|---|
| **Manual profile with `com.apple.profileRemovalPassword`** | No | Only someone with the password | DNS settings, DNS proxy, content filter plugin, browser policies, `familycontrols.contentfilter` |
| **Device Enrollment in a device management service** | No | The Mac admin, by unenrolling | Everything above, plus supervised-only keys |
| **Automated Device Enrollment** | **Yes** | Nobody on the Mac | Ruled out by the hard limits |

### Manual profile with a removal password

- **Still supported on macOS 27.** "Allow manual install: iOS, macOS, tvOS". Supervision is needed only on iOS and tvOS ([Apple](https://developer.apple.com/documentation/devicemanagement/profileremovalpassword)).
- **The command line honours it.** "Attempting to remove a configuration profile requring a removal password without the correct password will fail" (`man profiles`, macOS 27.2.1).
- **Root and the profile store.** Apple says nothing about System Integrity Protection covering `/var/db/ConfigurationProfiles` **[unverified]**. Whether root can delete or edit a stored profile is **[test]**.
- **DNS settings stay switchable.** `ProhibitDisablement` is "Allowed enrollments: supervised" ([Apple](https://developer.apple.com/documentation/devicemanagement/networkdnssettings)). Without it the user can turn the DNS settings off in System Settings **[test]** for the exact control.
- **Browser policies become mandatory.** Chrome treats a policy as mandatory only when the preference is forced by a profile ([Chromium](https://github.com/chromium/chromium/blob/main/components/policy/core/common/policy_loader_mac.mm)). `defaults write` only sets "the recommended level, not mandatory" ([Chromium](https://www.chromium.org/administrators/mac-quick-start/)). A profile that the user cannot remove therefore locks the browser settings.

### Device Enrollment (no erase) makes the Mac supervised

- **No erase.** Account-driven Device Enrollment "allows users to manually enroll the device without requiring it to be erased" ([Apple Business](https://support.apple.com/guide/business/enrollment-methods-axma9a72e8a5/web)). It needs macOS 14.1 and a Managed Apple Account.
- **Free.** "Apple Business includes a built-in device management service for all organizations and their devices at no cost" ([Apple](https://support.apple.com/guide/deployment/depd3a5dd518/web)).
- **Supervised.** Mac computers are supervised if they "have macOS 11 or later and enroll … using account-driven Device Enrollment … or profile-based Device Enrollment" ([Apple](https://support.apple.com/guide/deployment/about-device-supervision-dep1d89f0bff/web)).
- **So these keys become usable [test]:**
  - `ProhibitDisablement` on the DNS settings.
  - `DeniedBinaries`, to deny other browsers and VPN apps ([Apple](https://developer.apple.com/documentation/devicemanagement/appsettings)).
  - `NonRemovableSystemExtensions`, to pin a signed filter such as Little Snitch ([Apple](https://developer.apple.com/documentation/devicemanagement/systemextensions)).
- **The admin can unenroll.** "When a user removes an enrollment profile, all configuration profiles, their settings, and managed apps" go with it ([Apple](https://support.apple.com/guide/deployment/device-enrollment-and-device-management-depd1c27dfe6/web)). Blocking that is an Automated Device Enrollment option only ([Apple](https://support.apple.com/guide/deployment/automated-device-enrollment-management-dep73069dd57/web)).
- **Unenrolling is loud.** The holder's console shows the Mac leaving. That is a tamper alert, not a lock.
- **Open points.** Whether an individual can open an Apple Business account is **[unverified]**. Whether its built-in service accepts custom declarations is **[unverified]**.

### Service-side locks

- **Holder-owned account.** The holder owns the Cloudflare, Control D or NextDNS account. The user cannot remove a rule. This gives the ratchet for list content.
- **No service alerts when a device goes quiet.** None documents it. Keep the canary check from the earlier research.

## 6. Bypasses and the policy that closes each

ECH and QUIC do not weaken a DNS-level block. The browser must still resolve the name first ([RFC 9849](https://www.rfc-editor.org/rfc/rfc9849.html): the name "may also be visible through other channels, such as plaintext client DNS queries"). They matter only for an SNI-level filter such as Little Snitch.

| Bypass | Chrome and Chromium browsers | Firefox | System |
|---|---|---|---|
| **Changed DNS** | n/a | n/a | DNS profile wins over `networksetup` **[test]**. `ProhibitDisablement` needs supervision |
| **Browser DoH** | `DnsOverHttpsMode` = `off`, `BuiltInDnsClientEnabled` = false | `DNSOverHTTPS`: `Enabled` false, `Locked` true | n/a |
| **ECH** (SNI filters only) | `EncryptedClientHelloEnabled` = false, still supported, "a temporary measure" | `DisableEncryptedClientHello` | n/a |
| **QUIC** (SNI filters only) | `QuicAllowed` = false | `Preferences` policy on an HTTP/3 pref **[unverified]** name | n/a |
| **Proxy** | `ProxySettings` = `{"ProxyMode":"direct"}` | `Proxy` with `Locked` | n/a |
| **Built-in VPN** | Brave: `BraveVPNDisabled`, `TorDisabled`. Edge: no policy found **[unverified]** | `IPProtectionAvailable` = false | Private Relay: resolver returns NXDOMAIN for `mask.icloud.com` and `mask-h2.icloud.com` |
| **Proxy extensions** | `ExtensionInstallBlocklist` = `["*"]` | `ExtensionSettings` | n/a |
| **Private mode, guest, new profile** | `IncognitoModeAvailability` = 1, `BrowserGuestModeEnabled` = false, `BrowserAddPersonEnabled` = false | `PrivateBrowsingModeAvailability`, `BlockAboutProfiles`, `BlockAboutConfig` | Safari: `allowSafariPrivateBrowsing` = false (macOS 26+) |
| **VPN app** | n/a | n/a | `DeniedBinaries`, supervised only. Else detect with the canary |
| **Another browser** | n/a | n/a | `DeniedBinaries`, supervised only. `pathDenyList` is deprecated in macOS 27 **[test]** |

Sources: [Chromium policy definitions](https://github.com/chromium/chromium/tree/main/components/policy/resources/templates/policy_definitions), [Chromium DNS README](https://github.com/chromium/chromium/blob/main/net/dns/README.md), [Mozilla policy templates](https://mozilla.github.io/policy-templates/), [Brave policies](https://github.com/brave/brave-core/tree/master/components/policy/resources/templates/policy_definitions/BraveSoftware), [Apple restrictions](https://developer.apple.com/documentation/devicemanagement/restrictions), [Apple Private Relay](https://developer.apple.com/support/prepare-your-network-for-icloud-private-relay/).

- **Why both Chrome DNS policies.** "Secure DNS requests cannot be made using the system resolver" (Chromium DNS README). With both policies set, Chrome calls `getaddrinfo()`, which follows the system DNS settings.
- **Policy domains.** Chrome reads `com.google.Chrome`. Edge reads `com.microsoft.Edge` ([Microsoft](https://learn.microsoft.com/en-us/deployedge/configure-microsoft-edge-on-mac)). Brave, Vivaldi, Arc and Opera domains are **[unverified]**: deny those browsers instead.
- **Firefox `policies.json` is not a lock.** It sits inside the app bundle, and a user with sudo can delete it. Put Firefox policies in the profile.
- **What stays open for a user with sudo, whatever the filter:**
  - Unenroll, or attack the profile store **[test]**.
  - Stop a root daemon with `launchctl bootout`.
  - Install a browser or VPN app that no policy covers, when `DeniedBinaries` is not in force.
  - Use another device.

## 7. Corrections to the earlier research

- **NextDNS has a published cap.** The earlier file says "No published cap". The API reference now states 5,000 entries per list.
- **Supervision does not need an erase on a Mac.** The earlier file ties supervised-only keys to Automated Device Enrollment. Device Enrollment on macOS 11 or later also supervises the Mac.
- **Collapsing was marked [test].** It is now measured: 11,999 entries, which fits no capped service.

## 8. Shortlist

| Filter | List cap | List loading | Lock | Open bypasses | Cost |
|---|---|---|---|---|---|
| **Cloudflare Gateway (Free)** through a DoH DNS profile | 100,000 (100 lists × 1,000) | API push by script. No URL subscription | Holder owns the account. Profile with removal password. `ProhibitDisablement` only if enrolled | DNS settings switched off **[test]**, profile store edit **[test]**, VPN app, unmanaged browser | $0 |
| **Root DNS daemon** (blocky or AdGuard Home, or dnscrypt-proxy with a fetch script) | None | URL, on a timer | None. Alert on a stopped daemon | `launchctl bootout`, changed DNS, VPN app, unmanaged browser | $0 |
| **Little Snitch** with a URL blocklist | None published **[unverified]** | URL, hourly to weekly | Admin password only. `NonRemovableSystemExtensions` only if enrolled | Admin unlock, trash the app, ECH **[test]**, VPN app | Paid, price **[unverified]** |
| **Cold Turkey Blocker** | None published **[unverified]** | Text file import | Holder password, uninstaller blocked | Root on macOS **[test]**, browsers it does not know | One payment, price **[unverified]** |
| **`familycontrols.contentfilter`** in a removal-password profile | Not documented **[test]** | Rebuild and reinstall the profile | Removal password | Non-Safari browsers **[test]**, profile store edit **[test]** | $0 |
| **Control D** | 10,000 | API | Deactivation PIN, holder-owned account | Does not fit the list | $3 per month |
| **NextDNS** | 5,000 | API | Holder-owned account | Does not fit the list | CA$2.79 per month |
| **AdGuard DNS** Team ×3 | 15,000 | URL or API | None documented | Fails on cost | $89.97 per month |
| **LuLu** | None published **[unverified]** | URL, daily | Admin password | Chrome is not filtered by hostname | $0 |

**Recommendation:** Cloudflare Gateway (Free) as the filter, held by the holder's account. Deliver it with one profile that has a removal password and carries the DNS settings plus the Chrome and Firefox policies from §6. Add the canary alert. A root DNS daemon is the fallback if a hosted resolver is not wanted.

## 9. Tests that decide the open points

1. **[test]** Can root delete or edit a removal-password profile in `/var/db/ConfigurationProfiles` with System Integrity Protection on?
2. **[test]** Can the user switch off a manually installed DNS settings profile in System Settings?
3. **[test]** After Device Enrollment with no erase, does `ProhibitDisablement` hold, and does `DeniedBinaries` apply?
4. **[test]** Does a Cloudflare hostname list entry also block its subdomains?
5. **[test]** With `DnsOverHttpsMode` off and `BuiltInDnsClientEnabled` false, does Chrome follow the profile's DoH resolver?
6. **[test]** Does macOS 27 accept `https://127.0.0.1…` as `ServerURL`, for the local daemon route?
7. **[test]** Does Cold Turkey's locked block survive `sudo` on macOS?
