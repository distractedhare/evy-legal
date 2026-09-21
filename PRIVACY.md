# Privacy Policy — MultiverseOS (Evy)

**App name:** MultiverseOS  
**Bundle ID:** `personal.Evy`  
**Developer:** Branden Schulze (Apple Developer Team `YBW3K64C4K`)  
**Effective:** 21 September 2026  
**Last updated:** 21 September 2026

This policy is for the MultiverseOS / Evy apps on iPhone, iPad, and Mac. It describes what the software does on your devices. It is not a product pitch and it is not legal advice.

## Short version

MultiverseOS is a personal household operating layer. It is built to keep family papers, money notes, and wiki pages on devices you control. The developer does not run an ad network, does not sell personal data, does not use Plaid, and does not create a public social graph.

Most information the app can see never leaves the device unless you send it — for example by asking Talk to use a cloud model, by turning on iCloud for your own files, or by approving an Apple system sheet such as Wallet, Photos, or Calendar.

## Who this covers

- The signed apps using bundle ID `personal.Evy`
- The Today widget in App Group `group.com.brandenschulze.evy`
- Optional iCloud container `iCloud.personal.Evy` when you enable it on your Apple Account

It does not cover websites, banks, insurers, or AI companies you already have accounts with. Those keep their own policies.

## What the app can access

Apple shows a permission sheet before the app reads these sources. If you tap Don’t Allow, that source stays closed.

| Source | Why the app asks | Where it lives |
|---|---|---|
| Wallet / FinanceKit (when Apple grants the entitlement and you approve Connect) | Show Apple Card, Apple Cash, and Savings names, institutions, balances, and dated activity in the money room | On device, from Apple’s FinanceStore. Apple does not see the copy the app reads |
| Local money tape (`money-tape-v1.json`) | Household money room without importing PDF statements | On device in Application Support |
| Calendar and Reminders | Morning brief and household loops | On device; Apple Calendar/Reminders databases |
| Contacts | Names you already stored, for household context | On device |
| Location | Local weather and day-phase context via WeatherKit | Precise location is used for weather/place context, not sold |
| Photos, Camera, Microphone | Only when you start a capture or pick a file | On device unless you later attach that file to a cloud Talk turn |
| Face ID / Touch ID | Unlock sensitive local rooms | Biometric data stays in Secure Enclave. The app only receives unlock success/fail |
| Health (Mac entitlement present; used only if you approve a health sheet) | Optional wellbeing context | On device |
| Mail via Apple Events (Mac) | Inbox review or receipt scan you start | Subjects/senders locally; bodies only on an explicit receipt scan |
| Desktop, Documents, Downloads, removable and network volumes | Only folders you point at | Files stay where they are; the app stores bookmarks, not copies of the vault into git |
| Bluetooth / nearby devices | Presence and handoff with your other devices | On device |
| Speech recognition | Local transcription when you start voice capture | On device when using the local path |
| iCloud Drive / CloudKit | Optional sync of Wiki pages and small private snapshots you already own | Your Apple Account, not a developer server |
| Local network | Talk to LM Studio, Hermes, and other machines on your LAN | Stays on your network |

The money-room usage string already in the app:

> MultiverseOS reads cited Wallet account names, institutions, balances, and dated amounts only when you approve it. It does not dump Wallet stores.

## What the developer does not collect

The developer does not operate:

- advertising or measurement SDKs
- third-party analytics (no Firebase, no Mixpanel, no crash-reporter that phones home)
- Plaid or any bank-link aggregator
- a developer-side user account system
- data brokerage

Protected household sleeves (for example SoFi, Fidelity, X Money, Visa, mortgage servicing) are cited in the money room when you put them on the local tape. The app is not allowed to move money in those sleeves.

## Cloud models and “Talk”

Talk may use, in this order, engines already on your machines or accounts: Apple Intelligence, a local model (LM Studio / Hermes), then Grok as a dump-gated cloud fallback.

When a cloud model is used, the app is supposed to send a reviewed packet — the minimum text needed for that turn — not the raw vault, not Library PDFs, and not Wallet stores. Wiki learning is supposed to happen only through Remember (a review gate). Sessions with Gemini or ChatGPT are not auto-piped household packets.

Those cloud providers process whatever you send them under their own policies:

- Apple Intelligence / Apple services: [https://www.apple.com/privacy/](https://www.apple.com/privacy/)
- xAI / Grok: [https://x.ai/legal/privacy-policy](https://x.ai/legal/privacy-policy)
- Any local model you install stays on the machine you installed it on

If a packet is blocked by the on-device privacy gate, it is not sent.

## iCloud

If you turn on iCloud for MultiverseOS, Wiki markdown and small private records can land in `iCloud.personal.Evy` and in iCloud Drive folders you choose (for example `MultiverseOS/Wiki`). That is Apple’s iCloud, tied to your Apple Account. The developer cannot open that container from a website.

## FinanceKit status

As of this policy date:

- iOS entitlements do **not** include `com.apple.developer.financekit`
- Mac entitlements include FinanceKit Transaction Picker only
- Wallet Connect stays off until Apple assigns the financial-data entitlement and you approve the system sheet

Until then, the money room reads the local tape file you maintain. After a grant, FinanceKit still requires your authorization and is limited to Apple Card, Apple Cash, and Savings already in Wallet. The app does not replace Wallet and does not prohibit you from sharing the same Wallet data with other FinanceKit apps.

## Tracking

The app does not track you across other companies’ apps or websites. It does not share device data with data brokers. The App Tracking Transparency string exists only because the system can show the prompt; the intended answer is that tracking is not used.

## Children

The app is a household tool for adults who own the devices. It is not directed at children under 13.

## Retention and deletion

- Local files last until you delete them or delete the app.
- Deleting the app removes the sandbox copy on that device.
- To remove optional iCloud copies: delete the MultiverseOS / Wiki folders in iCloud Drive and sign the app out of iCloud.
- To revoke Wallet access after a FinanceKit grant: Settings → Privacy & Security → Wallet (or the FinanceKit authorization sheet).
- There is no developer-hosted account to delete. Apple’s account-deletion rule applies only if an app creates its own account. This app does not.

## Sharing

The developer does not sell or rent personal information. The only third parties that may see data are:

1. Apple, for system services you enable (iCloud, WeatherKit, Wallet / FinanceKit, CloudKit).
2. A cloud model provider you explicitly invoke in Talk.
3. A person you yourself send a file or screenshot to.

## Security

On-device files use Apple Data Protection (`NSFileProtectionComplete` on the Mac target). Sensitive rooms can require Face ID / Touch ID. Credentials belong in Keychain, not in wiki pages.

## Your choices

- Deny any permission sheet.
- Leave FinanceKit disconnected.
- Keep Talk on Apple Intelligence or a local model.
- Keep Wiki and Library as local files only.
- Delete the app and the iCloud folder.

## App Store privacy labels

The public nutrition labels must match this policy. Intended answers for App Store Connect as of 21 September 2026:

**Data used to track you:** none.

**Data linked to you (on device, for app functionality, not used for tracking):**

- Financial Info → Other Financial Info — only if you approve Wallet / tape
- Location → Precise Location — weather and day-phase, optional
- Contacts — optional
- User Content → Emails or Text Messages, Photos or Videos, Audio Data — only when you start those features
- Health & Fitness → Health — only if you approve a health sheet
- Identifiers — none collected by the developer

**Data not collected by the developer’s servers:** contact info for an account, payment card numbers typed into the app, advertising data, crash analytics SDKs.

If a future build adds a developer-operated service, this policy will be updated before that build ships.

## Contact

Privacy questions for this app: the Account Holder for Apple Developer Team `YBW3K64C4K`, Branden Schulze.

- GitHub: [https://github.com/distractedhare](https://github.com/distractedhare)
- X: [https://x.com/SchulzeBranden](https://x.com/SchulzeBranden)

Do not email household documents to a public form. Ask first.

## Changes

Updates will be dated at the top of this page. Continued use of a new app version after the date means that version is covered by the updated policy.
