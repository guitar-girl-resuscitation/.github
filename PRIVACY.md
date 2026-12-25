# Privacy Policy

**Guitar Girl Fan Memorial Build** · Version 1.0 · Effective on publication

[Terms of Service](TERMS.md) · [Project home](https://guitar-girl.xuetao.host/) · [Web Patcher](https://ggm-patcher.xuetao.host/)

**You can play offline without a project account.** Your saves stay on your device unless you export or share them. When you are online, the launcher can check for updates and send usage counts. The optional Discord edition can also show what you are playing to other people.

This policy describes the memorial build and the Patcher operated by the [Guitar Girl Resuscitation maintainers](https://github.com/guitar-girl-resuscitation) at **ggm-patcher.xuetao.host**. If you use another Patcher, its operator may receive your files, update checks and usage reports. Check that operator’s policy before using it.

## Your controls

| Feature | Default | Where to change it |
| --- | --- | --- |
| Update checks | On when an update site is configured | Launcher → Settings |
| Launch and update counts | On when a reporting site is configured | Launcher → Settings, separately from update checks |
| Discord Rich Presence | Omitted from the standard APK. On by default in the optional RPC edition | Choose the edition on the Patcher. Turn sharing off in launcher settings before pressing Start |
| Diagnostic reports | Kept on your device | You decide whether to export, copy or share them |

An online update check or an upgrade report may happen when the launcher opens, before you press Start. Turning a setting off stops future requests for that feature. To avoid initial requests, open the launcher offline and change the settings before reconnecting.

## What happens to your game file

The browser checks the selected XAPK locally. What reaches the Patcher depends on how the site is configured.

- **Verified Patch Cache.** The browser sends the file’s SHA-256 digest and eight randomly selected 64 KiB portions of the file, 512 KiB in total. The service compares these with a compatible source file before granting access to a cached result. The verification challenge expires after three minutes.
- **Full upload.** The browser sends the complete compatible XAPK for verification and patching. The worker uses a temporary directory and normally removes the upload and intermediate files when the job ends. An interrupted job can leave temporary files pending cleanup.

The operator’s reference file and cached APKs are separate from temporary uploads. The Patcher keeps recent signed builds for reuse and recovery. Its cleanup routine protects the two newest distinct builds, builds less than seven days old and builds still in use. Cached builds may remain longer. Download grants expire after ten minutes. Cloudflare may cache encrypted download chunks.

Your browser may remember your language preference and use a service worker to verify downloads. You can clear these through your browser’s site settings. Downloaded files remain wherever you saved them.

## What stays on your device

The built-in server stores game progress, save slots, names you give them, inventory, messages and unlocks locally. The launcher also stores settings and recent diagnostic logs. It normally keeps the current session and up to five previous sessions. Logs can include timestamps, device information, file paths, in-game actions and errors.

The launcher does not automatically upload your save or diagnostic logs. Clearing app storage or uninstalling can erase your local progress. Export anything you want to keep first. Delete exported files and any copies you made separately.

## What the launcher sends

The launcher contacts the Patcher site recorded in your build for two independent purposes.

- **Update checks** request the latest build information. The launcher compares versions locally. Checking for an update does not count as a launch.
- **Usage counts** help us understand how many people still come back to play and how quickly updates reach them. When you press Start, the launcher tries to report a start once per installation per UTC day. On the first opening after an upgrade, it also tries to report the upgrade and the installed version number. Failed requests, reinstalls and offline play can affect the counts.

The reports contain no persistent device identifier, account name, save data or play time. The statistics store keeps daily and hourly totals, upgrade counts by version, and the first and last receipt times for each UTC day. These aggregates have no automatic expiry. They count events and cannot reliably identify individual players.

**Network logs are separate from these counts.** The site, hosting infrastructure and Cloudflare can process IP addresses, request times, browser or app headers, requested paths and response codes to deliver files, troubleshoot failures and limit abuse. Log retention depends on the operator and provider settings. See [Cloudflare’s privacy policy](https://www.cloudflare.com/privacypolicy/).

## Discord Rich Presence

If you select the RPC edition and sharing is enabled, the game uses the Discord Social SDK to send activity to the Discord app signed in on your device. Activity can include the game name and artwork, current chapter, Lily’s level, song or stage, and a start time used to show elapsed play time. **Other people may see this information** according to your Discord activity and privacy settings.

This feature does not ask for your Discord password or require you to link an account with the project. The game requests that Discord clear the activity when gameplay is paused. An abrupt exit may delay that update. The Patcher’s usage counts do not include your Discord activity. Discord handles the data it receives under its [Privacy Policy](https://discord.com/privacy).

## Help, access and deletion

For privacy questions or to request access, correction or deletion, [join the project Discord](https://ggm-patcher.xuetao.host/discord) and **send a maintainer a private message**. Tell us which service you used, roughly when and what you would like us to do. Please do not send passwords, tokens or a complete save. We may need more information to locate a record or confirm the request.

We can only act on information we control and can identify. We cannot remotely erase a save on your device or isolate your contribution to aggregate counts. For information held by Discord or GitHub, use the relevant provider’s privacy controls.

[GitHub issues](https://github.com/guitar-girl-resuscitation/.github/issues/new) are public. Use them only for general questions and bug reports. Remove personal information from screenshots and logs before sharing. Posts and attachments may remain visible until removed and are subject to the platform’s rules, including [GitHub’s Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

We will publish changes here and update the version above. You can review earlier versions in the [revision history](https://github.com/guitar-girl-resuscitation/.github/commits/main/PRIVACY.md).
