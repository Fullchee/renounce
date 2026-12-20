# Which lock holds without an erase: research

Research for GitHub issue #2. Gathered 2026-12-20, against macOS 27 docs and this Mac (macOS 27.2.1, Apple silicon). Terms are defined in [GLOSSARY.md](../../GLOSSARY.md).

Tags: **[unverified]** means no primary source confirmed it. **[test]** means you must confirm it on the device.

This builds on [Tamper-resistant blocking](tamper-resistant-blocking.md). That doc covers the payloads that block, the filters, and the alert setup. This one only answers the open question in its §2: which lock makes "undo needs the holder" real. Three hard limits apply. The Mac is never erased. The user keeps admin and sudo. Nobody pays for the Apple Developer Program.

## Answer

- **No lock inside the hard limits stops a local admin outright.** Apple offers "prevent unenrollment" only with Automated Device Enrollment (ADE) ([Apple](https://support.apple.com/guide/deployment/dep73069dd57/web)). ADE on a Mac that is already set up needs an erase ([Apple](https://support.apple.com/guide/business/axm200a54d59/web)).
- **The strongest lock inside the limits is a manually installed profile with a removal password that the holder keeps.** `profiles remove` fails without the password (`man profiles`). The profile store is SIP-protected on this Mac (see [Local checks](#local-checks)). The known way around it is Recovery plus `csrutil disable` **[test]**, which takes a reboot and can raise a tamper alert.
- **Device management without ADE is a weaker lock but a better alarm.** The user cannot remove single profiles, but can remove the whole enrollment with an admin password ([Apple](https://support.apple.com/guide/deployment/depc0aadd3fe)). The device then tries to tell the server ([Apple](https://developer.apple.com/documentation/devicemanagement/check-out)).
- **Apple Business is a poor fit for the holder.** It accepts a sole proprietorship but not a private person, needs two business verifications, and its terms bar supervised management of a personally-owned device ([Apple](https://www.apple.com/legal/platform-services/apple-business/abls.pdf)).
- **This Mac is already enrolled in another device management service** (see [Local checks](#local-checks)). A Mac holds one enrollment profile at a time ([Apple](https://support.apple.com/guide/deployment/depc0aadd3fe)). So the holder's service cannot enroll it unless the current one is removed first.

## 1. Can the holder sign up for Apple Business as an individual

Apple Business Manager and Apple Business Essentials are now "Apple Business". Its user guide is at [support.apple.com/guide/business](https://support.apple.com/guide/business/welcome/web).

- **A private person with no business is not a listed entity type.** The terms define the Organization as "any entity, sole proprietorship, partnership, company, organization, institution, or agency, instrumentality, or department of a federal, state, or local government" ([Apple Business Terms of Service, LYL252, 9 September 2026](https://www.apple.com/legal/platform-services/apple-business/abls.pdf)). A sole proprietorship counts. The holder must read the terms copy for their own country **[unverified]** that it matches.
- **The sign-up form itself asks for little.** It takes an organization name, an email, an optional website, an address, the signer's legal name, a phone number and a password ([Apple](https://support.apple.com/guide/business/axm402206497/web)). The email "Can be from a public email provider" ([Apple](https://support.apple.com/guide/business/axm6d9dc7acf/web)).
- **Verification is where a person without a business fails.** "you have 60 days to verify your organization with Apple. This requires two methods of verification" ([Apple](https://support.apple.com/guide/business/axm402206497/web)). The methods are:
  - **Business ID.** "A D-U-N-S Number or Employer Identification Number (EIN)", or the country's own ID. For Canada the page lists the Federal Corporation Number ([Apple](https://support.apple.com/guide/business/abcb1481ddf2/web)).
  - **Domain validation.** A TXT record on a domain the holder owns.
  - **App Store Connect.** An app tied to the organization.
  - **An official document.** "Business license", "Sales tax permit", "Food, health or alcohol permit", "Lease or property agreement", "Utility bill" or "Other".
- **A D-U-N-S number is no longer the only route.** Two of the four methods are enough. Whether Apple accepts a domain plus a home utility bill from a person with no registered business is **[unverified]**.
- **Without verification the account is useless for a lock.** "Users with Managed Apple Accounts can sign in on devices only after the organization is verified." If Apple does not approve it in time, "your organization, data, and Managed Apple Accounts are deleted" (same source).
- **The terms limit who and what the holder can manage.**
  - Managed Apple Accounts go "only to Your Authorized Users", which "means employees, Contract Employees, and Service Providers" of the Organization (Additional Terms for Managed Services, §1 and §2, [Apple](https://www.apple.com/legal/platform-services/apple-business/abls.pdf)). The user is none of these.
  - "devices that are personally-owned by an individual (e.g., "BYOD" devices) are not permitted to be enrolled in supervised device management (e.g., configured with Device Enrollment Settings) as part of the Managed Services, unless otherwise agreed by Apple in writing" (same source, §1 "Authorized Devices").
- **Cost.** The earlier doc cites Apple Newsroom for "free" ([tamper-resistant-blocking.md §2](tamper-resistant-blocking.md#ade-on-your-own-mac)). The enrollment page mentions a "device subscription" for a Blueprint assigned to a device ([Apple](https://support.apple.com/guide/business/axma9a72e8a5/web)). What that subscription costs is **[unverified]**.

## 2. Enrollment without an erase

### Enrollment types

| Enrollment type | Erase needed on a set-up Mac | Supervised on Mac | In the Apple Business built-in service | What it allows |
|---|---|---|---|---|
| Account-driven User Enrollment | No | No | Yes | A "Curated list" of restrictions. Meant for personal devices |
| Account-driven Device Enrollment | No: "without requiring it to be erased" | Yes | Yes | The Device Enrollment payload list. The user signs in with a Managed Apple Account in System Settings |
| Profile-based Device Enrollment | No. The user installs an enrollment profile | Yes | Not documented | The same payload list. Needs an external device management service |
| Automated Device Enrollment (ADE) | Yes | Yes | Yes | "all the available Apple-defined payloads and restrictions", plus "Prevent unenrollment" |

Sources: enrollment and supervision table ([Apple](https://support.apple.com/guide/deployment/dep08f54fcf6)); built-in service methods ([Apple](https://support.apple.com/guide/business/axma9a72e8a5/web)); Device Enrollment ([Apple](https://support.apple.com/guide/deployment/depd1c27dfe6/web)); ADE ([Apple](https://support.apple.com/guide/deployment/dep73069dd57/web)).

- **The built-in service documents three methods only.** They are Account-driven User Enrollment, Account-driven Device Enrollment and ADE ([Apple](https://support.apple.com/guide/business/axma9a72e8a5/web)). It shows no enrollment profile to download. Profile-based Device Enrollment in the built-in service is **[unverified]**.
- **Account-driven Device Enrollment is the no-erase route in Apple Business.** It "is designed for organization-owned devices already in use by the user. It allows users to manually enroll the device without requiring it to be erased." It needs macOS 14.1 or later and a Managed Apple Account (same source).
- **It needs a verified organization, and likely a verified domain.** Managed Apple Accounts sign in only after verification (§1). Service discovery falls back to Apple Business only when Apple Business "verifies the domain within the identifier" ([Apple](https://support.apple.com/guide/deployment/dep4d9e9cd26/web)). Whether the built-in service works with no verified domain is **[test]**.
- **Adding the Mac with Apple Configurator for iPhone needs an erase.** "Before you can add a Mac that's already been set up, you need to first erase all content and settings" ([Apple](https://support.apple.com/guide/business/axm200a54d59/web)). This is the only way to get ADE for a Mac not bought through a linked supplier.

### Is a Mac supervised without ADE

Yes. "Mac computers are also supervised if they: Have macOS 11 or later and enroll in a device management service using account-driven Device Enrollment or profile-based Device Enrollment" ([Apple](https://support.apple.com/guide/deployment/dep1d89f0bff)). "On a Mac with macOS 11 or later, Device Enrollment also supervises the Mac" ([Apple](https://support.apple.com/guide/deployment/depd1c27dfe6/web)).

The cross-platform table says "Enforceable restrictions: Unsupervised only" for both Device Enrollment types ([Apple](https://support.apple.com/guide/deployment/dep08f54fcf6)). That row is not split by platform. For a Mac, the two pages above say the device is supervised.

### What still needs ADE

- **A non-removable enrollment.** "Prevent unenrollment" is an ADE enrollment option: "A supervised device can't be unenrolled by the user. On Mac computers, this prevents unenrollment from System Settings as well as from the profiles command-line tool" ([Apple](https://support.apple.com/guide/deployment/dep73069dd57/web)).
- **Re-enrollment after an erase.** Only a Mac whose serial number is in Apple Business gets the enrollment at Setup Assistant (same source).
- **`profiles renew -type enrollment`.** It re-requests the enrollment only for "Mac computers enrolled in an assigned device management service whose serial numbers appear in Apple School Manager or Apple Business" ([Apple](https://support.apple.com/guide/deployment/dep1d89f0bff)). It does nothing useful for this Mac. It cannot remove a profile (`man profiles`).

### One enrollment at a time

"There can be only one enrollment profile on a device at a time" ([Apple](https://support.apple.com/guide/deployment/depc0aadd3fe)). This Mac already reports "MDM enrollment: Yes (User Approved)" with "Enrolled via DEP: No" (see [Local checks](#local-checks)). Who owns that enrollment decides whether the holder can use device management at all.

## 3. Removal and payloads, per no-erase enrollment type

### Who can remove what

| Enrollment type | Remove one installed profile | Remove the enrollment | Source |
|---|---|---|---|
| Account-driven User Enrollment | No | Yes, the user unenrolls | [Apple](https://developer.apple.com/documentation/devicemanagement/toplevel), [Apple](https://support.apple.com/guide/deployment/depc0aadd3fe) |
| Account-driven Device Enrollment | No | Yes, the user unenrolls | same |
| Profile-based Device Enrollment | No | Yes, the user removes the enrollment profile | same |

- **Single profiles are locked.** "as of macOS 10.15, users can never remove MDM profiles, not even the admin" ([Apple](https://developer.apple.com/documentation/devicemanagement/toplevel)).
- **The enrollment is not locked.** "The device management service can remove configurations or legacy configuration profiles it installs. The user can remove them by unenrolling from the service" ([Apple](https://support.apple.com/guide/deployment/depc0aadd3fe)).
- **Removing the enrollment removes everything.** "when a user removes an enrollment profile, all configuration profiles, their settings, and managed apps based on that enrollment profile are removed with it" ([Apple](https://support.apple.com/guide/deployment/depd1c27dfe6/web)).
- **System Settings and `profiles remove` both work.** Apple says the ADE option is what "prevents unenrollment from System Settings as well as from the profiles command-line tool" ([Apple](https://support.apple.com/guide/deployment/dep73069dd57/web)). Without that option both paths stay open. The exact clicks, and the command for an account-driven enrollment, are **[test]**.
- **`PayloadRemovalDisallowed` does not help.** "On macOS 10.15 and later, this key only affects removal of *manually* installed profiles" ([Apple](https://developer.apple.com/documentation/devicemanagement/toplevel)).
- **An enrollment profile with a removal password is an open idea.** A profile-based enrollment profile is installed by hand. Whether a `com.apple.profileRemovalPassword` payload inside it makes macOS ask for the password before unenrolling is **[unverified]** and **[test]**. It needs an external service that lets you edit the enrollment profile.

### Payloads

All of these are in Apple's Device Enrollment payload list unless noted ([Apple](https://support.apple.com/guide/deployment/depf24d1e80f/web)). None needs ADE.

| Payload | Works with Device Enrollment (supervised Mac) | Works with User Enrollment on Mac | Manual install on Mac | Source |
|---|---|---|---|---|
| `com.apple.webcontent-filter` | Yes. On macOS only `FilterType = Plugin` | No: "Allowed in user enrollment: iOS, visionOS" | Yes | [Apple](https://developer.apple.com/documentation/devicemanagement/webcontentfilter) |
| `com.apple.dnsSettings.managed` | Yes | No: "Allowed in user enrollment: N/A" | Yes | [Apple](https://developer.apple.com/documentation/devicemanagement/dnssettings) |
| `ProhibitDisablement` in DNS settings | Yes: "only available on supervised devices" | No | No effect on an unsupervised Mac | same |
| `com.apple.configuration.network.dns-settings` (declarative, replaces the above in OS 27) | Yes. "For supervised enrollments, the settings apply to all networks" | No | Yes: "For local installs, the settings apply to all networks" | [Apple](https://developer.apple.com/documentation/devicemanagement/networkdnssettings) |
| `com.apple.dnsProxy.managed` | Not in Apple's Device Enrollment list **[unverified]** | Not stated | Yes: "Allow manual install: macOS" | [Apple](https://developer.apple.com/documentation/devicemanagement/dnsproxy) |
| `com.apple.ManagedClient.preferences` (Chrome and Firefox settings) | Yes | Not stated | Yes | [Apple](https://developer.apple.com/documentation/devicemanagement/managedpreferences) |
| `com.apple.system-extension-policy` (`NonRemovableSystemExtensions`) | Yes. "Requires user-approved MDM: macOS" | **[unverified]** | No. "Requires a device management service to install" | [Apple](https://developer.apple.com/documentation/devicemanagement/systemextensions), [Apple](https://support.apple.com/guide/deployment/depf24d1e80f/web) |
| `com.apple.familycontrols.contentfilter` | Yes | Not stated | Yes | [Apple](https://developer.apple.com/documentation/devicemanagement/parentalcontrolscontentfilter) |

- **The old DNS payload has a network limit from a device management service.** "When installed from an MDM, the setting only applies to managed Wi-Fi networks" ([Apple](https://developer.apple.com/documentation/devicemanagement/dnssettings)). The declarative version says a supervised enrollment covers all networks. Which rule a supervised Mac follows with the old payload is **[test]**.
- **A web content filter or DNS proxy payload needs an app that provides the filter.** Writing one needs the paid Developer Program ([tamper-resistant-blocking.md §3](tamper-resistant-blocking.md#3-writing-your-own-network-extension-and-the-screen-time-api)). A third-party app signed by someone else can fill that role.
- **The Apple Business built-in Web Filter does not cover a Mac.** It supports iOS, iPadOS and visionOS, and "up to 100 website addresses" ([Apple](https://support.apple.com/guide/business/axmb90f8493c/web), [Apple](https://support.apple.com/guide/business/axmd03047928/web)).
- **On a Mac the built-in service takes custom profiles.** A Custom configuration is a `.mobileconfig` under 1 MB, for macOS among others ([Apple](https://support.apple.com/guide/business/axmcf4de99c4/web)). Whether it accepts every payload above is **[test]**.
- **Whether Chrome and Firefox honour a manually installed managed-preferences profile is [unverified].** That belongs to Google's and Mozilla's docs, not Apple's.

## 4. A manual profile with a removal password

### Does macOS honour it for a local admin

Apple's sources agree for a supervised Mac and disagree for an unsupervised one.

| Source | What it says |
|---|---|
| `man profiles` on this Mac | "Attempting to remove a configuration profile requring a removal password without the correct password will fail." Option `-password`: "An optional password used when removing a configuration profile which requires the password removal option." |
| [Payload reference](https://developer.apple.com/documentation/devicemanagement/profileremovalpassword) | "the device asks for the password when the user taps a profile's Remove button." "Allow manual install: iOS, macOS, tvOS". "Requires supervision: iOS, tvOS". macOS is not in the supervision row |
| [TopLevel reference](https://developer.apple.com/documentation/devicemanagement/toplevel) | With `PayloadRemovalDisallowed`, "the user can't delete the profile unless the profile has a removal password and the user provides it." With no removal payload, "removing the profile requires admin auth" |
| [Deployment guide](https://support.apple.com/guide/deployment/depc0aadd3fe) | "If Apple Configurator installs the legacy configuration profile or you install it manually on a supervised device and the profile has a removal password payload, the user needs to enter the removal password to remove the profile." Then: "The user can remove all other legacy configuration profiles." |

- **On a supervised Mac every source says the password is needed.** This Mac is supervised while its current enrollment lasts (§2).
- **On an unsupervised Mac the deployment guide implies an admin can remove it.** The payload reference and `man profiles` say the opposite. This **contradicts** the earlier doc, which states the macOS behaviour as settled ([tamper-resistant-blocking.md §2](tamper-resistant-blocking.md#who-can-remove-a-profile)). Treat it as **[test]**: install a harmless profile with a removal password, then try System Settings and `sudo profiles remove -identifier <id>` with no password.
- **Whether `sudo` changes the answer is [test].** `man profiles` gives no exception for root.
- **Without a removal password, admin is enough.** "Users on Mac can do the same thing only if the user knows a local administrator's user name and password. They can do this using System Settings or the profiles command-line tool" ([Apple](https://support.apple.com/guide/deployment/depc0aadd3fe)).

### Can root edit the profile store with SIP on

- **Apple states the rule, not the path.** SIP "restricts the root user account and limits the actions that the root user can perform on protected parts of the Mac operating system", and `/var` is in its list ([Apple](https://support.apple.com/en-us/102149)). The policy applies "regardless of whether that process is running sandboxed or with administrative privileges" ([Apple Platform Security](https://support.apple.com/guide/security/secb7ea06b49/web)). No Apple page names `/var/db/ConfigurationProfiles` **[unverified]**.
- **This Mac shows the protection.** `Settings` carries the `restricted` flag and the `com.apple.rootless` attribute. `Store` refuses even a listing with "Operation not permitted" (see [Local checks](#local-checks)).
- **This corrects the earlier doc.** It read the parent folder's `sunlnk` flag and concluded that root can perhaps edit stored profiles ([tamper-resistant-blocking.md §2](tamper-resistant-blocking.md#who-can-remove-a-profile)). The children are the protected part.
- **Whether root is also refused is [test].** These checks ran without sudo. Run `sudo ls -lO@e /var/db/ConfigurationProfiles/Store` to confirm.

### Bypass through Recovery

- **Turning SIP off needs no erase.** On Apple silicon, users "can downgrade only by running command-line tools in recoveryOS, such as csrutil (to turn off SIP)" ([Apple Platform Security](https://support.apple.com/guide/security/sec7d92dc49f/web)).
- **It needs a person at the Mac and an admin password.** Users "need to enter into recoveryOS by holding the power button (so that malware can't initiate the signal, only a human with physical access can)". "a user that's in possession of an administrator user name and password for the Mac can always choose the security policy" (same source).
- **It lowers the whole Mac's security.** "to turn off SIP on a Mac with Apple silicon, a user needs to acknowledge that they're putting the system into Permissive Security" (same source).
- **Whether root can then delete the stored profile is [test].** No Apple source describes it.
- **Verdict: acceptable as tamper that takes effort.** It costs a shutdown, a boot into Recovery, a command, a second boot and a file edit. `csrutil status` shows it afterwards, so a root daemon can alert the holder ([tamper-resistant-blocking.md, Recommended stack](tamper-resistant-blocking.md#recommended-stack)). The user can also remove that daemon, so the missed heartbeat is the real signal.

## 5. What the holder sees on removal

| Lock | What the holder sees | Source |
|---|---|---|
| Any device management enrollment | With `CheckOutWhenRemoved` set in the enrollment profile, the Mac "attempts to send a Check Out message". "The system sends this message on a best-effort basis", with no retry | [Apple](https://developer.apple.com/documentation/devicemanagement/mdm), [Apple](https://developer.apple.com/documentation/devicemanagement/check-out) |
| Apple Business built-in service | The device page shows "Enrollment status" and "Last seen: When the device last successfully communicated with Apple Business". The Activity list has no unenroll event | [Apple](https://support.apple.com/guide/business/axm02774ff54/web), [Apple](https://support.apple.com/guide/business/axmf7d043c03/web) |
| Apple Business built-in service, push or email alert on unenroll | Not documented **[unverified]** | |
| Manual profile with removal password | Nothing. No server knows the profile exists | |

- **The holder must look, or the blocker must tell them.** No Apple source describes an alert pushed to the holder. The status values after a user unenrolls are **[test]**.
- **For a manual profile the alert is the blocker's job.** A root daemon checks that the profile identifier is still listed and sends a heartbeat. See [tamper-resistant-blocking.md](tamper-resistant-blocking.md#who-can-remove-a-profile).

## Local checks

Read-only commands run on this Mac on 2026-12-20, without sudo. The device management tenant ID is redacted.

```
$ sw_vers
ProductName:		macOS
ProductVersion:		27.2.1
BuildVersion:		26B131

$ csrutil status
System Integrity Protection status: enabled.

$ profiles status -type enrollment
Enrolled via DEP: No
MDM enrollment: Yes (User Approved)
MDM server: https://<tenant>.web-api.kandji.io/mdm/commands

$ ls -lO@ed /var/db/ConfigurationProfiles /private/var/db/ConfigurationProfiles
drwxr-xr-x  6 root  wheel  sunlnk 192 Dec 11 16:54 /private/var/db/ConfigurationProfiles
drwxr-xr-x  6 root  wheel  sunlnk 192 Dec 11 16:54 /var/db/ConfigurationProfiles

$ ls -lO@e /var/db/ConfigurationProfiles/
ls: Store: Operation not permitted
ls: fts_read: Operation not permitted
total 8
drwxr-xr-x@ 10 root  wheel  restricted 320 Dec 20 16:36 Settings
	com.apple.rootless	 28
-rw-------   1 root  wheel  -          513 Dec 11 16:54 fdesetup.plist

$ ls -lO@e /var/db/ConfigurationProfiles/Store
ls: /var/db/ConfigurationProfiles/Store: Operation not permitted
```

`man profiles` (dated March 24, 2022) and `profiles help`, the lines that matter:

```
Starting with macOS 11.0 (profiles tool 8.0 or later), this tool cannot be
used to install configuration profiles.

remove  -type profile_type -user user_name -identifier identifier
        -uuid uuid -path file_path -forced -all
        Remove profiles. Attempting to remove a configuration profile
        requring a removal password without the correct password will fail.

renew   -type profile_type -identifier identifier -output output_path
        For configuration profiles, renews any certificates for the
        specified profile.  For Device Enrollment Program (DEP)
        enrollments, retry to obtain the device enrollment configuration,
        and re-enable the user notification if enrollment wasn't completed.

-password password
        An optional password used when removing a configuration profile
        which requires the password removal option.

-forced This will prevent confirmation requests, and when trying to remove
        all configuration profles for a user, it will ignore any errors
        during removal.
```

What the checks show:

- **The Mac is enrolled in a third-party device management service, not through ADE.** By Apple's rule in §2 it is supervised now.
- **SIP is on.**
- **The profile store's children are SIP-protected.** The parent folder is not.

## Locks that work inside the hard limits

None of these is unbreakable by a local admin. Each makes undoing the block cost effort, and some make it visible.

| Lock | What it needs from the holder | Who can remove it and how | What the holder sees on removal |
|---|---|---|---|
| Manual profile with `com.apple.profileRemovalPassword` and `PayloadRemovalDisallowed` | Choose the removal password and keep it. Type it on the Mac once to remove or replace the profile | The holder, with the password. The user, by Recovery, `csrutil disable`, then editing the profile store **[test]**. On an unsupervised Mac, maybe any admin **[test]** (§4) | Nothing from Apple. Only the blocker's own alert and missed heartbeat |
| Profile-based Device Enrollment in an external device management service the holder runs, with locked profiles | Run or rent a service, hold its admin login, and push the profiles. No Apple Business account needed **[unverified]** | The holder, from the server. The user, by removing the enrollment profile with an admin password | A best-effort Check Out message. The device then stops checking in |
| Account-driven Device Enrollment in the Apple Business built-in service | A verified Apple Business organization (sole proprietorship or other entity, two verifications), likely a verified domain, and a Managed Apple Account for the user. The terms bar a personally-owned device here (§1) | The holder, with Unenroll or Sign Out User. The user, by unenrolling with an admin password **[test]** | "Enrollment status" and "Last seen" on the device page. The holder must look. No documented alert |
| Either enrollment plus `NonRemovableSystemExtensions` for a third-party filter app | The same as the enrollment row, plus a filter app signed by its vendor | While enrolled: nobody with SIP on. The user, by unenrolling first | The same as the enrollment row |

Both enrollment rows are blocked on this Mac while its current enrollment stays (§2).

### Ruled out

| Lock | Limit it breaks |
|---|---|
| ADE with "Prevent unenrollment" | Needs an erase to add a set-up Mac to the organization |
| Adding the Mac with Apple Configurator for iPhone | Needs an erase |
| Own `NEFilterDataProvider` or DNS proxy system extension made non-removable | Needs the paid Apple Developer Program |
| Account-driven User Enrollment | Unsupervised. The filter and DNS payloads are not allowed in user enrollment on a Mac |
| Manual profile with `PayloadRemovalDisallowed` and no removal password | Any admin removes it. No holder is needed |
| A second enrollment next to the current one | A Mac holds one enrollment profile at a time |
| Making the user a standard account | The user keeps admin and sudo |
