# Guitar Girl Fan Memorial Build
Published by AirisuTek

English · [简体中文](https://github.com/guitar-girl-resuscitation/.github/blob/main/profile/README.zh-CN.md)

**[Project Website](https://guitar-girl.xuetao.host/)** · [Terms of Service](https://github.com/guitar-girl-resuscitation/.github/blob/main/TERMS.md) · [Privacy Policy](https://github.com/guitar-girl-resuscitation/.github/blob/main/PRIVACY.md)

> Welcome home, Lily!

A fan-made memorial edition of **Guitar Girl**, created so that its little room, music, stories, Lily and Navi can remain a place to come back to after the original service has ended.

**This is an unofficial fan project. It is not affiliated with, endorsed by, or operated by NEOWIZ.** The original game, characters, music and artwork belong to their respective rights holders.

## Install it. Open it. Come home.

The memorial build has a **fully built-in Rust server**. Once you have installed a compatible patched package, the game runs with its server on your own device. You do not need to rent a server, configure a remote address, keep a patching website online, or install Root / LSPosed.

Your saves live locally. Closing the game also closes its server; offline gains, timers and daily rotation are calculated from device time when you return.

We aim to preserve the original game's behavior as faithfully as possible—stories, chapters, followers, gifts, affection, mail, achievements and live-stage scoring—while deliberately removing much of the grind and dependence on retired services. This is a memorial adaptation, not a claim that every historical server-only value has been recovered.

## What's different in the memorial edition?

### Less waiting, more time with Lily

- **0.1× progression requirements** for the core upgrade and fan-growth curves.
- CH1/CH2 like production and CH2 note production remain unchanged.
- Candy/chocolate upgrade costs rise gently, with final caps between 10 and 20 according to the original cost category.
- Faster skill cooldowns, a five-minute skill reset, and an encore base cooldown of one hour.
- Accelerated CH3 rewards, 200 energy capacity and one energy recovered per second.

Not every number is divided by ten: affection thresholds, login-day counts, skill unlock levels and the first fan level retain their original requirements. Only the fan-club and accumulated-likes achievements have reduced thresholds.

### Choose the look you love

Non-default CH1 outfits share a 30% bonus and guitars a 20% bonus; CH2 uses the original maximum for each category. Choose your favorite combination without sacrificing that category's bonus.

Purchasable chocolate/candy outfits and guitars cost 10 in their original currency. Like-priced unlocks follow the reduced progression curve. Chapter, pass and event rewards retain their original sources.

### A dedicated menu in game settings

Open **Memorial Features** in the game's settings to:

- Send eligible discontinued outfits and guitars through the **mailbox**, one item per mail.
- See which unique items you already own; owned or already-pending items cannot be sent again.
- Replenish resources through mail: likes, notes and fans use the game's reward multipliers; chocolate and candy use exact counts.
- Select a star-pass season. It becomes the new rotation starting point, and the following local day advances to the next season.
- Manage separate local save slots. Changing the active slot requires a restart/login boundary to keep saves isolated.

### No real purchases, no required ad watching

Shop purchase flows are handled locally without real-money payments. Former paid packs and ad-reward flows are adapted for direct local acquisition. Normal in-game currency costs, unlock conditions and reward-source restrictions still apply where intended; this does not turn every story reward into a shop item.

Star-pass entitlement is enabled, with ordinary and star-tier reward claims tracked separately. Seasons rotate daily, and you can choose a different starting season from the memorial menu.

### Made to stay on your device

- A diagnostic startup screen, with an optional fast-start mode.
- Local save import/export and USN-isolated save slots.
- Memorial announcements and menus localized for the client's existing languages.
- No dependence on the original game's retired login, billing or advertising services.

Import replaces the current database; export anything you want to keep first. Old official or experimental save formats are not guaranteed compatible.

## Getting started

1. Choose an original **Guitar Girl 8.0.0 XAPK** you’re entitled to use. The [Web Patcher](https://ggm-patcher.xuetao.host/) checks the file and its components before patching. You can also [host the Patcher yourself](https://github.com/guitar-girl-resuscitation/guitar-girl-memorial-patcher#for-players).
2. Leave the architecture set to **Standard · Automatic** and click **Build memorial edition**. The standard APK supports both ARMv7 and ARM64.
3. Download the **single APK**, open it on your Android device and follow the installation prompts. No separate installer is needed.

**Updating?** Export your saves first. Use the same Patcher site and install the new APK over the existing app without uninstalling it.

**The public repositories and Releases do not include the original game or a prepatched game package.** Releases contain our server, client integration and packaging tools. The resulting game package contains original resources and is not covered by our code license.

## Behind the project

| Repository | What it does |
| --- | --- |
| [Memorial Server](https://github.com/guitar-girl-resuscitation/guitar-girl-memorial-server) | Built-in Rust gameplay server, local persistence and save isolation |
| [Memorial Patch](https://github.com/guitar-girl-resuscitation/guitar-girl-memorial-patch) | Client integration, memorial menus and verified balance changes |
| [Memorial Patcher](https://github.com/guitar-girl-resuscitation/guitar-girl-memorial-patcher) | Web/CLI tools for verifying and patching a user-supplied original package |

Each repository has English and Chinese setup documentation. Developers can start with its README; players do not need to build all three components themselves.

## Help this little home endure

Bug reports, localization improvements and reproducible behavior tests are welcome. Please report your build version, chapter and steps, with redacted logs where useful. Do not post game packages, extracted resources, decompiler exports, private saves or signing keys.

The project code uses AGPL-3.0-or-later; third-party components and original game content retain their own rights and licenses.

We cannot bring back the original service. We can try to keep the door to this little room open.

**Welcome home, Lily!**
