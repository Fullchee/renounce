# Does Cold Turkey Blocker survive sudo and hold the list: research

Research for [issue #13](https://github.com/Fullchee/renounce/issues/13). Gathered 2026-12-20, against macOS 27.2.1 on Apple silicon. Terms are in [GLOSSARY.md](../../GLOSSARY.md).

Tags: **[unverified]** means no primary source confirmed it. **[test]** means only a test on the device can settle it.

This extends [filter-without-developer-id.md](https://github.com/Fullchee/renounce/blob/research/filter-without-developer-id/docs/research/filter-without-developer-id.md).

## TL;DR

- **It is not built to survive sudo.** The vendor publishes four Terminal commands that remove it, one with `sudo`. They sit behind a 70-second wait on the [reinstall instructions page](https://getcoldturkey.com/support/reinstall-instructions/). Their effect on a locked block is **[test]**.
- **It reports no tamper to anyone.** Settings and statistics stay on the Mac. The vendor says "We can't access them, even if we try" ([home](https://getcoldturkey.com/)).
- **The password lock fits the holder.** Pro has a password lock "for parents or with an accountability partner" ([features](https://getcoldturkey.com/features/)).
- **The ratchet looks possible from the command line.** `-add "Block Name" -web "URL"` has no "unlocked" condition, unlike the exception flag ([user guide](https://getcoldturkey.com/support/user-guide/#part-commands)). **[test]**
- **No list cap is stated for version 4.** Version 3.10 capped imports at 1,000 entries "to prevent crashing" ([release notes](https://getcoldturkey.com/news/)). 12,517 entries is **[test]**.
- **It covers browsers only.** Each supported browser needs its extension. A locked block closes a browser whose extension is off, after a grace period.
- **macOS 27 is not on the supported list.** The list stops at "macOS 26 (Tahoe) Intel/Apple" ([system requirements](https://getcoldturkey.com/support/system-requirements/)).
- **Verdict: not the whole blocker.** It can be a browser-layer second lock beside a DNS filter. Another tool must watch it and alert the holder.

## 1. List cap and import

### Cap

| Claim | Source |
| --- | --- |
| **Old cap**: "Maximum list import is now 1000 entries to prevent crashing" (Blocker 3.10, 2019). | [Release notes](https://getcoldturkey.com/news/) |
| **Version 4**: no page states a cap or says the 1,000 cap went away. **[unverified]** | [User guide](https://getcoldturkey.com/support/user-guide/), [release notes](https://getcoldturkey.com/news/) |
| **Number of blocks**: "Removed max limit on number of block lists" (3.5). Splitting the domain list across blocks is allowed. | [Release notes](https://getcoldturkey.com/news/) |
| **Matching cost**: the Chrome extension 4.9.7 loops over every entry and builds one regular expression per entry, on each check. | Package from the [Chrome Web Store listing](https://chromewebstore.google.com/detail/cold-turkey-blocker/pganeibhckoanndahmnfggfoeofncnii), file `ctBackground.js` |
| **Speed with 12,517 entries**: no vendor figure and no user report found. **[test]** | none |

A third-party review says the built-in categories "will only block a few hundred websites that are well-known" ([Tech Lockdown](https://www.techlockdown.com/blog/cold-turkey-blocker), 2026-12-10). That is about the bundled lists, not a cap.

### Import paths

| Path | Works? | Source |
| --- | --- | --- |
| **File** | Yes. Plain `.txt`, one entry per line (already settled). | [User guide](https://getcoldturkey.com/support/user-guide/#part-websites-faq) |
| **Whole-app export and import** | Yes. "This button lets you import and export all blocks from another installation." | [User guide](https://getcoldturkey.com/support/user-guide/#part-blocks) |
| **From another block** | Yes. "Added feature to import sites from other blocks" (4.4). | [Release notes](https://getcoldturkey.com/news/) |
| **URL sync** | No page mentions it. | [User guide](https://getcoldturkey.com/support/user-guide/), [features](https://getcoldturkey.com/features/) |
| **Command line** | Yes, one URL per call. See below. | [User guide](https://getcoldturkey.com/support/user-guide/#part-commands) |
| **Editing the data store** | Not a vendor path. User scripts edit a SQLite file. See section 5. | [GitHub](https://github.com/arv-anshul/ColdTurkeyBlocker-Disable) |

### Command line

The binary is `"/Applications/Cold Turkey Blocker.app/Contents/MacOS/Cold Turkey Blocker"` ([user guide](https://getcoldturkey.com/support/user-guide/#part-commands)). The guide lists these options, quoted:

| Option | Vendor wording |
| --- | --- |
| `-add "Block Name" -web "URL"` | "Adds a URL to the website tab of a block with the specified name. The block must already exist." |
| `-add "Block Name" -exception "URL"` | "Adds a URL to the exception tab of an unlocked block with the specified name." |
| `-start "Block Name"` | "Starts an unlocked block with the specified name if the block is disabled or unlocked already." |
| `-start "Block Name" -password X` | "Starts a locked block with X as the password (X must not contain any quotes or spaces). Pro only." |
| `-stop "Block Name" -password X` | "Stops a locked block with X as the password. Pro only." |
| `-toggle "Block Name"` | "Starts or stops an unlocked block with the specified name." |

- **Newer options**: 4.9(0) added "new CLI features (-list-blocks, -add-block, -status)" and "command line output on macOS" ([release notes](https://getcoldturkey.com/news/)). The user guide does not document them. Their output format is **[test]**.
- **Vendor intent**: "This lets you automate your blocks using third party apps" ([features](https://getcoldturkey.com/features/)).
- **In use**: a [Raycast extension](https://www.raycast.com/nabecite/cold-turkey-blocker) says "The extension uses Cold Turkey's command-line interface."

### Appending while locked (the ratchet)

- **Command line**: the `-web` line has no "unlocked" condition. The `-exception` line has one. This suggests adding works on a locked block. **[test]**
- **Interface**: the guide is silent on the Add button for a locked block. **[test]**
- **Removal while locked**: 3.7 "Fixed bug which allowed block list edits during locked block (mac)" ([release notes](https://getcoldturkey.com/news/)). Removal is meant to be blocked.
- **Exceptions while locked**: 3.5 "Exceptions can't be added while a locked block is active" ([release notes](https://getcoldturkey.com/news/)).
- **Monthly growth**: a few hundred `-add` calls per month is small. Put the first 12,517 entries in by file import before the lock.

### Wildcard and subdomain rules

| Rule | Source |
| --- | --- |
| **Domain**: "Add reddit.com to the block list to block all Reddit pages and subdomains." | [Features](https://getcoldturkey.com/features/) |
| **Wildcard**: "The * character represents any text." | [User guide](https://getcoldturkey.com/support/user-guide/#part-websites-faq) |
| **Page or subdomain**: add `facebook.com/example` or `example.site.com`. | [User guide](https://getcoldturkey.com/support/user-guide/#part-websites-faq) |
| **Everything**: "simply add *.* to the block list." | [User guide](https://getcoldturkey.com/support/user-guide/#part-websites-faq) |
| **Exceptions**: they win over the block list, and "only apply to the current block." | [User guide](https://getcoldturkey.com/support/user-guide/#part-exceptions) |

The extension source matches this. Each entry becomes `^([^\/]*\.)?` + entry + an end or `/`, `?`, `#`. A plain hostname entry covers the host, every subdomain and every path (Chrome extension 4.9.7, `ctBackground.js`).

## 2. Browsers covered and how

### Supported on macOS

The [system requirements page](https://getcoldturkey.com/support/system-requirements/) lists 28 browsers. The main ones:

- **Chromium family**: Chrome, Edge, Brave, Arc, Vivaldi, Opera, plus beta and dev builds.
- **Firefox family**: Firefox, Zen, Librewolf, Floorp, Mullvad.
- **Safari**: listed as "Safari (no block page features)".
- **Orion**: listed as "Orion (no usage based breaks)".
- **AI browsers**: Atlas, Comet, Dia.

### Extension listings

| Store | Users | Version | Updated | Source |
| --- | --- | --- | --- | --- |
| **Chrome Web Store** | "200K users", 2.4K ratings | 4.9.7 | August 11, 2026 | [Listing](https://chromewebstore.google.com/detail/cold-turkey-blocker/pganeibhckoanndahmnfggfoeofncnii) |
| **Edge Add-ons** | 118,565 installs, 238 ratings | 4.9.7 | 2026-08-11 | [Listing](https://microsoftedge.microsoft.com/addons/detail/cold-turkey-blocker/jfphahkinplobmabmgjmjgflbhjjddeb), read through its [details endpoint](https://microsoftedge.microsoft.com/addons/getproductdetailsbycrxid/jfphahkinplobmabmgjmjgflbhjjddeb) |
| **Firefox** | Not on addons.mozilla.org in my search. The vendor hosts the `.xpi` itself. | none | none | [Install page, Wayback copy of 2026-10-28](https://web.archive.org/web/20261028174904/https://getcoldturkey.com/support/extensions/firefox/) |
| **Safari** | Ships with the app. No store listing found. **[unverified]** | none | none | none |

**Chrome permissions** (manifest of 4.9.7): `nativeMessaging`, `tabs`, `idle`, `storage`, `notifications`, `alarms`. A content script runs on `<all_urls>`, in all frames, at `document_start`. The store says it handles "Web history", "User activity" and "Website content" ([privacy tab](https://chromewebstore.google.com/detail/cold-turkey-blocker/pganeibhckoanndahmnfggfoeofncnii/privacy)).

### How it blocks

- **Extension plus app**: the extension talks to the app over native messaging, host name `com.coldturkey.coldturkey` (Chrome extension 4.9.7, `ctBackground.js`).
- **In the page**: the content script stops the page and swaps in a block page. It does not use a network-level rule (manifest has no `declarativeNetRequest`).
- **Hosts file, pf, network extension**: no vendor page mentions any of them for website blocking. **[test]**
- **Outside browsers**: website blocking does not reach `curl`, native apps or reader apps. App blocking is a separate list ([user guide](https://getcoldturkey.com/support/user-guide/#part-applications)).
- **VPN**: "Blocks now work when using a VPN" (3.1, [release notes](https://getcoldturkey.com/news/)).

### Unsupported browsers

- **Setting**: "Blocker tries it's best to detect and block unsupported browsers" ([user guide](https://getcoldturkey.com/support/user-guide/#part-settings)).
- **Gap admitted**: "If you find an unsupported browser that isn't blocked during a locked block, please feel free to contact me."
- **A renamed or self-built browser**: no vendor statement. **[test]**

### Extension removed or disabled

- **Locked block**: it will "Require the browser extension to be enabled when using browsers" ([user guide](https://getcoldturkey.com/support/user-guide/#part-locking)).
- **Grace period**: "60 seconds is the default". "Blocker only checks extensions in intervals of 10 seconds" ([user guide](https://getcoldturkey.com/support/user-guide/#part-settings)). The setting can be shortened.
- **Extension killed**: "Block browsers if extension crashes" closes the browser if you stop the extension from the browser's task manager ([user guide](https://getcoldturkey.com/support/user-guide/#part-settings)).
- **Extension pages**: you can block `chrome://extensions` or `about:addons` as list entries ([how-to, Wayback copy of 2026-12-06](https://web.archive.org/web/20261206182742/https://getcoldturkey.com/support/how-to/block-chrome-urls/)).
- **User report** (2024-09-09, Windows, Edge): "i noticed i can disable the extention in microsoft edge , When i did this for a start it would close the browser , But now it no longer does it" ([Reddit, Wayback copy](https://web.archive.org/web/20250804220734/https://www.reddit.com/r/coldturkeyblocker/comments/1fcmhi2/cold_turkey_can_be_disabled_on_microsoft_edge/)).

### Private windows and Safari

- **Private windows**: the extension needs incognito permission. "Don't forget to enable incognito permissions for the extension!" ([user guide](https://getcoldturkey.com/support/user-guide/#part-install)).
- **Other escapes**: a locked block will "Prevent you from using Brave Tor windows, guest browsing and other common ways of circumventing a block" ([user guide](https://getcoldturkey.com/support/user-guide/#part-locking)).
- **Safari**: "Safari 17.0+ requires Blocker to have full disk access to check if the Safari extension is enabled properly" ([vendor page, Wayback copy of 2026-07-31](https://web.archive.org/web/20260731223921/https://getcoldturkey.com/support/extensions/mac/safari/full-disk-access/)).
- **Safari private windows and profiles**: 4.5 "Added support for latest Safari features (incognito, profiles)" ([release notes](https://getcoldturkey.com/news/)).

## 3. Price

| Item | Finding | Source |
| --- | --- | --- |
| **Model** | One-time. "Pay once, own forever". "Blocker Pro - Lifetime Access". | [Pricing](https://getcoldturkey.com/pricing/) |
| **Price in Canada** | CAD 49.00, tax included (net 46.67). | Paddle price endpoint the [pricing page](https://getcoldturkey.com/pricing/) calls: [product 598305, CA](https://checkout.paddle.com/api/2.0/prices?product_ids=598305&customer_country=CA) |
| **Price in the US** | USD 45.00. | [Same endpoint, US](https://checkout.paddle.com/api/2.0/prices?product_ids=598305&customer_country=US) |
| **Machines** | "Only one purchase needed for all computers you personally use." | [Pricing](https://getcoldturkey.com/pricing/) |
| **Platforms** | "your product key will work for both macOS and Windows you own." | [Pricing](https://getcoldturkey.com/pricing/) |
| **Refund** | "a full refund can be provided within 30 days of purchase." | [Pricing](https://getcoldturkey.com/pricing/) |
| **Trial** | "a free 7 day trial is included in the free version." | [Pricing](https://getcoldturkey.com/pricing/) |
| **Student discount** | 20% off on request. | [Pricing](https://getcoldturkey.com/pricing/) |

### Free or Pro

| Feature | Tier | Source |
| --- | --- | --- |
| **Password lock** | Pro. "In the pro version, a password can be used to lock the block." | [User guide](https://getcoldturkey.com/support/user-guide/#part-locking) |
| **`-password` on the command line** | "Pro only." | [User guide](https://getcoldturkey.com/support/user-guide/#part-commands) |
| **Settings password** | Pro ("Application password"). | [Pricing](https://getcoldturkey.com/pricing/) |
| **"All locking features"** | Listed under Pro. Timer and random text locks appear in the free CLI lines. | [Pricing](https://getcoldturkey.com/pricing/), [user guide](https://getcoldturkey.com/support/user-guide/#part-commands) |
| **Website blocking, exceptions, wildcards, statistics** | Free. | [Pricing](https://getcoldturkey.com/pricing/), [release notes](https://getcoldturkey.com/news/) (4.0) |
| **File import** | Not listed as Pro. **[unverified]** | [Pricing](https://getcoldturkey.com/pricing/) |

## 4. Password lock

### Lock types

| Lock | How it works (vendor wording) | Source |
| --- | --- | --- |
| **Timer** | "Prevents changes until a specified time in the future. You can always extend the end time." | [Features](https://getcoldturkey.com/features/) |
| **Time range** | "Prevents (or only allows) changes to the block between certain times of day for the days selected." | [Features](https://getcoldturkey.com/features/) |
| **Random and custom text** | "Requires you to type out a series of randomized characters, words, or custom text to unlock the block." | [Features](https://getcoldturkey.com/features/) |
| **Delay** | "Requires you to wait for a countdown to finish before unlocking the block. The delay can be set from 1 minute to 40 days." | [Features](https://getcoldturkey.com/features/) |
| **Schedule** | "Prevents changes during scheduled blocks or up to a day before a scheduled block is set to start." | [Features](https://getcoldturkey.com/features/) |
| **Restart** | "Requires you to restart your computer to unlock the block." | [Features](https://getcoldturkey.com/features/) |
| **Password** | "Requires a password to unlock the block." | [Features](https://getcoldturkey.com/features/) |

The user guide lags the features page. It still says random text runs "between 1 and 999 characters" and omits the delay lock.

### What a locked block protects

A locked block will also ([user guide](https://getcoldturkey.com/support/user-guide/#part-locking)):

- "Prevent the uninstaller from working (fails when you click Next)"
- "Require the browser extension to be enabled when using browsers"
- "Disable some changes under Settings > Blocking"
- "Prevent you from using Brave Tor windows, guest browsing and other common ways of circumventing a block"

Also: "you can't delete locked blocks" ([user guide](https://getcoldturkey.com/support/user-guide/#part-blocks)).

### Password details

- **Who sets it**: whoever starts the lock, in the app or with `-start "Block Name" -password X`. The holder must type it on the Mac.
- **Command line exposure**: `-password X` puts the password in the process arguments and shell history. Use the interface for the holder's entry.
- **How to unlock**: "Password and random text toggles can be clicked for authentication before editing the lock again" ([user guide](https://getcoldturkey.com/support/user-guide/#part-blocks)). Or `-stop "Block Name" -password X`.
- **Tab unlock**: 4.4 "Added ability to unblock browser tabs temporarily (unlocked, random text or password)" ([release notes](https://getcoldturkey.com/news/)).
- **Password reaches the extension**: the extension receives a `block.password` field for each block (Chrome extension 4.9.7, `ctBackground.js`). Whether it is the plain password or a hash is **[test]**.
- **Adding entries while locked**: see section 1. **[test]**

### The settings password is a different thing

- **Purpose**: "This password is meant to be used for privacy and won't lock a block" ([user guide](https://getcoldturkey.com/support/user-guide/#part-settings)).
- **Scope**: it gates "certain parts of the interface" and can stop "starting a block outside of the interface".
- **Loss**: "It can't be removed without a full reinstall, so be carefull not to lose it!"

### Forgotten lock password

- **Vendor reset policy for a block password**: no page states one. **[unverified]**
- **Vendor way out**: the [reinstall instructions](https://getcoldturkey.com/support/reinstall-instructions/). They delete "all your settings and statistics".
- **Support limits**: "Support requests related to uninstalling or reinstalling our Software may be discarded if you have explicitly requested us to discard requests of that nature in the past" ([terms](https://getcoldturkey.com/terms/), effective 15 October 2026).
- **User report** (Trustpilot, 2026-12-01): "the guy stopped to provide me support because I exceeded the amout of times i can ask for support" ([Trustpilot](https://www.trustpilot.com/review/getcoldturkey.com)).

### Settings that open a door past the holder

Set these before the lock. They "can't be disabled during locked blocks" ([user guide](https://getcoldturkey.com/support/user-guide/#part-settings)).

- **Pause for a Cause**: the block page lets you "donate to the World Wildlife Fund for a 10 minute break" ([features](https://getcoldturkey.com/features/)). Turn on "Block Pause for a Cause".
- **Breaks**: set "No breaks". Pomodoro and allowance breaks lift the block on a timer.
- **Block the installer**: it blocks "the installer from running (because of a known workaround to the block)". It also blocks updates.
- **Block inactive browser tabs** and **Block embedded content**: off by default.

## 5. What a user with sudo can undo on macOS

### Vendor statements

**The vendor publishes the removal.** The support page says: "I've made a terrible mistake. How can I reinstall completely? Here are the reinstall instructions. If you don't want to access this page, you can block this URL: getcoldturkey.com/support/reinstall-instructions" ([support](https://getcoldturkey.com/support/)).

The [reinstall page](https://getcoldturkey.com/support/reinstall-instructions/) shows its steps after a wait: "Please wait 70 seconds in this tab to view instructions. The delay is meant to prevent you from disabling the extension to view the instructions if you blocked this page." The steps sit in the page source, base64-encoded. The macOS commands, verbatim:

```sh
launchctl unload ~/Library/LaunchAgents/launchkeep.cold-turkey.plist
launchctl bootout gui/501 /Library/LaunchAgents/com.getcoldturkey.blocker.agent.plist
pkill -9 "Cold Turkey Blocker"
sudo rm -rf "/Library/Application Support/Cold Turkey"
```

Then: "Drag the Cold Turkey Blocker.app file from your Applications folder to the Trash."

| Tamper | Vendor says | Source |
| --- | --- | --- |
| **Run the removal commands** | Published by the vendor. The page does not limit them to unlocked blocks. Result on a locked block: **[test]** | [Reinstall page](https://getcoldturkey.com/support/reinstall-instructions/) |
| **Block the reinstall page** | Suggested by the vendor. It only hides the page in browsers the extension covers. | [Support](https://getcoldturkey.com/support/) |
| **Uninstaller** | "The uninstaller will always be blocked during a locked block" (already settled). | [User guide](https://getcoldturkey.com/support/user-guide/#part-settings) |
| **Kill the process** | "The block will still work if you end the processes. However, you can block the task manager to avoid a small delay in blocking if you do this." | [Features](https://getcoldturkey.com/features/) |
| **Activity Monitor** | "Block task manager" blocks it. Terminal `kill` is not mentioned. | [User guide](https://getcoldturkey.com/support/user-guide/#part-settings) |
| **System clock** | "Block time changes" works "by blocking ... System Preferences (on macOS) if you go to change the time." Terminal is not mentioned. | [User guide](https://getcoldturkey.com/support/user-guide/#part-settings) |
| **Login items** | 4.4 "Added feature to block login item settings on macOS". | [Release notes](https://getcoldturkey.com/news/) |
| **User account and Screen Time settings** | Optional blocks exist for both. | [Release notes](https://getcoldturkey.com/news/), [features](https://getcoldturkey.com/features/) |
| **Admin rights** | The app needs them to install. No page claims it resists an admin. | [User guide](https://getcoldturkey.com/support/user-guide/#part-install-faq) |

**A password lock does not depend on the clock.** A clock change matters for timer, time range, delay and schedule locks only.

### Vendor stance on circumvention

- **Marketing**: "Cold Turkey Blocker makes it almost impossible to stop the block once you lock it. No, you can't just uninstall it" ([home](https://getcoldturkey.com/)).
- **Terms**: the software "can be similar to a commitment device" and "may intentionally prevent you from changing Software settings, uninstalling our Software, or otherwise circumventing restrictions" ([terms](https://getcoldturkey.com/terms/)).
- **Arms race**: 4.7 "Added more anti-tampering mechanisms" ([release notes](https://getcoldturkey.com/news/)). The notes do not say which.
- **Mobile**: "Limitations in the operating system prevent apps like Blocker from being hard to delete" ([support](https://getcoldturkey.com/support/)). The vendor treats hard-to-delete as the design goal, not tamper-proof.

### Processes, labels and paths

| Artefact | Value | Source |
| --- | --- | --- |
| **App** | `/Applications/Cold Turkey Blocker.app` | [User guide](https://getcoldturkey.com/support/user-guide/#part-commands) |
| **Data folder** | `/Library/Application Support/Cold Turkey` | [Reinstall page](https://getcoldturkey.com/support/reinstall-instructions/) |
| **Per-user launch agent** | `~/Library/LaunchAgents/launchkeep.cold-turkey.plist` | [Reinstall page](https://getcoldturkey.com/support/reinstall-instructions/) |
| **System-wide launch agent** | `/Library/LaunchAgents/com.getcoldturkey.blocker.agent.plist` | [Reinstall page](https://getcoldturkey.com/support/reinstall-instructions/) |
| **launchd labels** | `com.getcoldturkey.blocker.agent`, `launchkeep.cold-turkey`, `launchkeep.cold-turkey-all-users` | [Homebrew cask](https://formulae.brew.sh/cask/cold-turkey-blocker), third party |
| **Package ids** | `com.getcoldturkey.coldturkeyblocker`, plus `-chrome-ext`, `-edge-ext`, `-firefox-ext` | [Homebrew cask](https://formulae.brew.sh/cask/cold-turkey-blocker), third party |
| **Settings file** | `data-app.db`, SQLite, inside the data folder | **User report**: [gist](https://gist.github.com/kard8/e318c9a8d9e79f3056ab6d2fcbdfa186), [GitHub](https://github.com/arv-anshul/ColdTurkeyBlocker-Disable) |

- **Agents, not daemons**: both vendor paths are LaunchAgents. They run in the user's session, so the user can unload them.
- **Respawn**: the name `launchkeep` suggests a keep-alive job. No source confirms the plist keys. **[test]**
- **A root LaunchDaemon**: no source shows one. **[test]**

### User reports

| Date | Report | Source |
| --- | --- | --- |
| 2022-10-14, updated 2024-01-03 | A script sets every block to disabled in `data-app.db`, then kills the app. It says "Supports: (v4.5)". Not confirmed on 4.9. **[test]** | [GitHub](https://github.com/arv-anshul/ColdTurkeyBlocker-Disable) |
| 2022-08-25 | A gist edits the same file. A comment of 2026-04-18 says "ts doesnt work". | [Gist](https://gist.github.com/kard8/e318c9a8d9e79f3056ab6d2fcbdfa186) |
| 2024-09-09 | Edge on Windows stopped closing after the extension was disabled. See section 2. | [Reddit, Wayback copy](https://web.archive.org/web/20250804220734/https://www.reddit.com/r/coldturkeyblocker/comments/1fcmhi2/cold_turkey_can_be_disabled_on_microsoft_edge/) |
| 2026-11-20 | Review titled "bypass simply through bios time changing". Platform not stated. | [Trustpilot](https://www.trustpilot.com/review/getcoldturkey.com) |
| 2026-10-04 | "making it impossible to undo if you uninstall it without the official remover". | [Trustpilot](https://www.trustpilot.com/review/getcoldturkey.com) |
| 2025-08-23 | "I am unable to uninstall cold turkey clocker apk in my mac" (macOS 15.6, 7 "Me too"). | [Apple Community, Wayback copy](https://web.archive.org/web/20261119150543/https://discussions.apple.com/thread/256122413) |
| 2026-12-10 | "there are a few known ways to bypass Cold Turkey's enforcement mechanism." The article suggests a managed device as the fix. | [Tech Lockdown](https://www.techlockdown.com/blog/cold-turkey-blocker) |

### Tamper by tamper

| Tamper | Finding | Confidence |
| --- | --- | --- |
| **Quit or kill the app** | Vendor says the block "will still work" after a small delay. | Vendor claim, **[test]** |
| **`launchctl bootout` the agents** | The vendor's own removal step. | Verified as published, **[test]** on a locked block |
| **Delete the data folder with `sudo`** | The vendor's own removal step. | Verified as published, **[test]** on a locked block |
| **Edit `data-app.db`** | User scripts did this on 4.5. | User report, **[test]** on 4.9 |
| **Trash the app** | The vendor's own last removal step. | Verified as published |
| **Remove or disable the extension** | Browser closes after the grace period. | Vendor claim |
| **Another browser** | Supported ones need the extension. Unsupported ones are blocked on a best effort. | Vendor claim |
| **A non-browser client** | Not covered by website blocking. | Verified by design |
| **Clock change** | No effect on a password lock. | Verified by design |
| **Safe mode or recovery** | No vendor statement. No user report found. | **[test]** |
| **A second macOS user account** | "Block affects all newly created users on macOS" (4.2). | Vendor claim, **[test]** |

## 6. Tamper reporting

**It notifies no one.** No vendor page describes an email, webhook or remote log.

- **No data leaves the Mac**: "Your settings and statistics are locally stored on your computer" ([features](https://getcoldturkey.com/features/)).
- **Privacy policy**: "We do not collect your app settings, web history, search history or which websites and apps were blocked" ([privacy](https://getcoldturkey.com/privacy/)).
- **Notifications are local only**: timer end, schedule start and end, break status, allowance, blocked apps ([user guide](https://getcoldturkey.com/support/user-guide/#part-settings)).
- **Statistics**: they count blocks and time on sites. You can export them as JSON ([features](https://getcoldturkey.com/features/)). No page says they record a tamper.
- **A tamper log**: no source shows one. **[unverified]**

### Local artefacts another tool could watch

| Artefact | Signal | Source |
| --- | --- | --- |
| `/Library/Application Support/Cold Turkey` | Folder missing, or `data-app.db` changed outside the app | [Reinstall page](https://getcoldturkey.com/support/reinstall-instructions/), user reports |
| `/Applications/Cold Turkey Blocker.app` | App missing or moved | [User guide](https://getcoldturkey.com/support/user-guide/#part-commands) |
| The two LaunchAgent plists | File missing, or label not loaded | [Reinstall page](https://getcoldturkey.com/support/reinstall-instructions/) |
| Process "Cold Turkey Blocker" | Not running | [Reinstall page](https://getcoldturkey.com/support/reinstall-instructions/) |
| `-status` and `-list-blocks` | Block not locked, or entry count dropped | [Release notes](https://getcoldturkey.com/news/) (4.9(0)). Output is **[test]** |
| Browser extension folders | Extension missing in a browser profile | **[test]** |

A watcher must run as root and send its alerts off the Mac. A missing heartbeat must alert the holder. The sibling research covers that pattern ([tamper-resistant-blocking.md](tamper-resistant-blocking.md)).

## 7. macOS version support

| Item | Finding | Source |
| --- | --- | --- |
| **Latest app version** | "Blocker 4.9(2) (1 Mar 2026)" | [Release notes](https://getcoldturkey.com/news/) |
| **Latest extension** | 4.9.7, August 11, 2026 | [Chrome Web Store](https://chromewebstore.google.com/detail/cold-turkey-blocker/pganeibhckoanndahmnfggfoeofncnii) |
| **Newest macOS listed** | "macOS 26 (Tahoe) Intel/Apple". macOS 27 is absent. | [System requirements](https://getcoldturkey.com/support/system-requirements/) |
| **Apple silicon** | "Apple M1/Big Sur natively supported" (4.2). | [Release notes](https://getcoldturkey.com/news/) |
| **arm64 gap** | 4.9(1): "Added arm64 native support for everything except the interface". | [Release notes](https://getcoldturkey.com/news/) |
| **Rosetta 2 need for the interface** | Implied by the line above. **[unverified]** | none |
| **Works on macOS 27.2.1** | No vendor statement. No user report found. **[test]** | none |
| **Vendor posts on macOS 27** | None in the last 40 posts. | [Bluesky](https://bsky.app/profile/getcoldturkey.com) |
| **Homebrew** | Cask version 4.9, not deprecated. | [Homebrew cask](https://formulae.brew.sh/cask/cold-turkey-blocker) |

No release has shipped since macOS 27 came out. Support can lapse: the terms allow the vendor to "discontinue support for ... unsupported operating systems" ([terms](https://getcoldturkey.com/terms/)).

## Fit: whole blocker, part of it, or neither

**Not the whole blocker.** Three gaps rule it out:

- **Sudo removes it.** The vendor publishes the commands.
- **No tamper alert.** Nothing reaches the holder.
- **Browsers only.** A non-browser client reaches blocked content.

**Possible part: a browser-layer second lock** beside a DNS filter such as Cloudflare Zero Trust Gateway.

| It would add | It would not add |
| --- | --- |
| **A holder password** for removals, at CAD 49 once. | **Any tamper alert.** A separate watcher must do that. |
| **A block that survives a DNS change.** It matches the URL in the browser, so DoH, a VPN or a changed resolver does not lift it. | **Resistance to sudo.** It raises the effort, not the bar. |
| **Path and page-level rules**, which DNS cannot do. | **Cover outside browsers.** The DNS filter still carries that. |
| **Friction**: a closed browser, a blocked uninstaller, a 70-second wait. | **Proven scale.** 12,517 entries is untested. |
| **A second list copy**, kept current by `-add`. | **Confirmed macOS 27 support.** |

**Costs of adding it:**

- **Two lists to keep in step.** Each new hostname needs a DNS update and an `-add` call.
- **Every browser needs its extension**, with private-window permission, in every profile.
- **Updates need the holder** if "Block the installer" is on.
- **The password may sit in extension memory.** See section 4. **[test]**

**Recommendation:** run tests 1 to 4 below on the free 7-day Pro trial before buying. If the list loads and `-add` works while locked, use it as the second lock. If either fails, skip it.

## Tests that decide the open points

1. **[test] Install on macOS 27.2.1.** Does the installer run, and does the interface open on Apple silicon?
2. **[test] Import 12,517 entries.** Does the file import finish? Time it. Try one block, then several smaller blocks.
3. **[test] Browsing speed.** With the full list loaded, measure page load in Chrome, Firefox and Safari.
4. **[test] Ratchet.** Lock a block with a password. Run `-add "Block Name" -web "example.org"`. Does the entry appear and block? Try the Add button too.
5. **[test] Removal while locked.** Try to remove an entry, add an exception, delete the block and stop it. Each must ask for the password.
6. **[test] Vendor removal commands on a locked block.** Run them one at a time. Note which one ends the block, and what respawns.
7. **[test] Kill and bootout.** `pkill` the app and `launchctl bootout` each agent. Does the block hold, and for how long?
8. **[test] Data store.** Check for `data-app.db`. Check owner and mode. Does an edit by root change a locked block on 4.9?
9. **[test] Root daemon.** List `/Library/LaunchDaemons` and `launchctl print system` for a Cold Turkey job.
10. **[test] Network layer.** Check `/etc/hosts`, `pfctl -sr` and `systemextensionsctl list` for changes after a block starts.
11. **[test] Extension off.** Disable it in each browser. Time the gap until the browser closes. Repeat in Safari.
12. **[test] Other browsers.** Try an unsupported browser, a renamed copy of Chromium and a private window.
13. **[test] Password exposure.** Inspect the extension's service worker during a password lock. Is `block.password` the plain password?
14. **[test] Safe mode and recovery.** Boot to safe mode. Does the block hold? Can you delete the data folder from recovery?
15. **[test] Second user account.** Create a new macOS user. Is the domain list blocked there?
16. **[test] Watch points.** Run `-status` and `-list-blocks`. Record the output a watcher could parse.
17. **[test] Pause for a Cause and breaks.** With both off and the block locked, confirm no break option shows on the block page.

## Verdict

| Question | Finding | Confidence |
| --- | --- | --- |
| List cap and import | No cap stated for version 4. Version 3.10 capped imports at 1,000. It imports a `.txt` file and adds one URL per CLI call. It has no URL sync. 12,517 entries and adding while locked are untested. | test |
| Browsers covered | 28 browsers on macOS by extension, Safari included with a reduced block page. Unsupported browsers are blocked on a best effort. Nothing outside browsers. macOS 27 is not on the supported list. | verified |
| Password lock | Pro only. The holder types it on the Mac. It guards stop, removal, deletion and the uninstaller. No stated reset policy. | verified |
| What sudo can undo | Full removal, by the vendor's own steps. The vendor publishes four removal commands behind a 70-second wait. User scripts edited the settings file on 4.5. | verified (published), test (on a locked 4.9 block) |
| Tamper reporting | None. No email, webhook or remote log. Local files, launchd jobs and `-status` are the watch points. | verified |
| Price | One-time: CAD 49.00 with tax in Canada, USD 45.00 in the US. All computers you personally use. 30-day refund, 7-day trial. | verified |
