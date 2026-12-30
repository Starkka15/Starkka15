# Hey, I'm Starkka 👋

I build and port software for devices the industry gave up on, and bring console games stuck on old hardware to the PC.

## Keeping old systems alive

Most of my work targets platforms that stopped getting official support years ago: the HP TouchPad (webOS, 2011), Windows 10 Mobile Lumias, Windows Mobile PDAs, old x86 tablets, and other "dead" hardware that still works perfectly fine. These devices aren't e-waste — they're capable machines that just need someone willing to write software for them.

That means porting modern software to old OSes (Mullvad VPN and a current Warzone 2100 on a 2015 Lumia), writing new clients for modern services (Google Messages, Bluesky, YouTube Music, Discord, Jellyfin, Nextcloud, KDE Connect, Navidrome on platforms that never had them), putting new operating systems on old hardware (LuneOS on the Lumia 950, a webOS-style Android ROM for x86 tablets), and building the tooling to make development on these systems possible at all.

If a device still powers on, it deserves software.

## Why everything here is source-available

Old-platform development only survives through shared source. Every dead platform's homebrew scene runs on the code people published before they moved on — and dies a little every time a maintainer takes their work closed or disappears with it. SDKs vanish, download servers go dark, and the only thing that keeps a 15-year-old device usable is that somebody, somewhere, kept the source public.

So my originals are open, my ports respect and keep their upstream licenses, and my forks credit the people who did the foundation work. If I get hit by a bus, everything I've built stays buildable.

## How I use AI

I develop with heavy AI assistance ([Claude Code](https://claude.com/claude-code)), and I'd rather say so plainly than pretend otherwise. What that means in practice:

- **A human directs the work.** I decide what gets built and make the architecture calls. The AI is a tool I drive, not an autopilot.
- **Nothing ships until it works on real hardware.** Code isn't done because it compiles — it's done when the feature runs on the actual device. I test on the real TouchPad, the real Lumia, the real Deck. A green build is not the finish line.
- **I read and own every change.** Bugs and design decisions here are mine, whatever wrote the code.
- **Licensing and credit are my responsibility.** I build from open source, respect upstream licenses, and don't use AI to launder anyone's work or strip attribution.

Most of my repos carry a full [AI disclosure](https://github.com/Starkka15) explaining this per-project, so you can make an informed call about using them.

## Featured projects

### 📱 [PocketTavern](https://github.com/Starkka15/PocketTavern)
The best source-available AI chat app for Android. SillyTavern-compatible — character cards, group chats, lorebooks — with on-device inference so your conversations can stay entirely on your phone. Also ported to [Windows 10 Mobile / UWP](https://github.com/Starkka15/PocketTavern.UWP) and [iOS](https://github.com/Starkka15/PocketTavern.iOS), with [CardVault](https://github.com/Starkka15/cardvault) as its character card index, because a chat client is exactly the kind of app an old phone can still do well.

### 🎮 [GameVault](https://github.com/Starkka15/GameVault)
Multi-store game launcher for the Steam Deck — Epic, GOG, Amazon, itch.io, EA, Ubisoft, ZOOM, and RPG Maker titles, some through optional [extensions](https://github.com/Starkka15/GameVault-Extensions) — installed and launched from Game Mode like native games. Community fork of Junk-Store, kept open and kept moving.

## Console games, natively on PC

Statically recompiled ports of console games that never got a PC version: the game's own code turned into a native executable, no emulator. Bring your own copy of the game; no game files are included. Each port is a starting point, and anyone is welcome to continue the work.

| Game | Original platform | Runs on |
|---|---|---|
| [The Legend of Spyro: A New Beginning](https://github.com/Starkka15/spyro-anb-pc) | Xbox | Windows |
| [Spyro: A Hero's Tail](https://github.com/Starkka15/spyro-aht-pc) | Xbox | Windows |
| [The Legend of Spyro: Dawn of the Dragon](https://github.com/Starkka15/spyro-dotd-pc) | Xbox 360 | Windows |
| [Skylanders: Spyro's Adventure](https://github.com/Starkka15/skylanders-sa-pc) | Xbox 360 | Linux / Steam Deck, Windows |

[SkyPortal](https://github.com/Starkka15/SkyPortal) is the Portal of Power for the Skylanders port, as a Windows app and a Decky plugin: it passes a real Wii/PS3 portal through to the game, places figures from your own dumps on a virtual one, and dumps your figures. The Xbox 360 ports are built on my fork of the [ReXGlue SDK](https://github.com/Starkka15/rexglue-sdk), the Xbox ones on [xboxrecomp](https://github.com/Starkka15/xboxrecomp).

## The rest of the fleet

| Platform | Projects |
|---|---|
| **webOS apps (HP TouchPad)** | [Google Messages](https://github.com/Starkka15/gmessages-webos) (SMS + RCS in the stock Messaging app) · [TouchSky](https://github.com/Starkka15/TouchSky) (Bluesky) · [Topaz Explorer](https://github.com/Starkka15/topaz-explorer-webos) (file manager) · [Jellyfin](https://github.com/Starkka15/jellyfin-webos) · [Nextcloud](https://github.com/Starkka15/nextcloud-webos) · [Comic Reader](https://github.com/Starkka15/comic-reader-webos) (with OPDS downloads) · [Moonlight](https://github.com/Starkka15/moonlight-webos) · [Cockpit](https://github.com/Starkka15/cockpit-webos) · [Papers](https://github.com/Starkka15/papers-webos) (documents, in progress) |
| **webOS games** | [OpenTTD](https://github.com/Starkka15/OpenTTD-WebOS-Port) · [Bos Wars](https://github.com/Starkka15/boswars-webos) · [Abuse](https://github.com/Starkka15/abuse-webos) · [Cave Story (NXEngine-evo)](https://github.com/Starkka15/nxengine-evo-webos) · [Sopwith](https://github.com/Starkka15/sdl-sopwith-webos) · [Warzone 2100](https://github.com/Starkka15/Warzone-2100-v2-for-WebOS-Touchpad) |
| **webOS tooling** | [SDL2 shim](https://github.com/Starkka15/sdl2-compat-webos) · [webOS PDK runner](https://github.com/Starkka15/webos-pdk-runner) and its [X11 variant](https://github.com/Starkka15/webos-pdk-runner-x11) (run ARM webOS games on x86 Linux) |
| **Windows 10 Mobile** | [YMusic](https://github.com/Starkka15/ymusic-w10m) (YouTube Music) · [Mullvad VPN](https://github.com/Starkka15/mullvadvpn-app/tree/w10m) (unofficial port) · [Unicord](https://github.com/Starkka15/Unicord) (Discord, by [WamWooWam](https://github.com/UnicordDev/Unicord); my fork adds QR login and a redesign) · [Jellyfin](https://github.com/Starkka15/Jellyfin.W10M) · [Konnect](https://github.com/Starkka15/konnect-uwp) (KDE Connect) · [Nextcloud](https://github.com/Starkka15/nextcloud-uwp) · [NokiDrome](https://github.com/Starkka15/NokiDrome) (Subsonic/Navidrome) · [Baconit](https://github.com/Starkka15/Baconit) (Reddit, by [Quinn Damerell](https://github.com/QuinnDamerell/Baconit)) · [Seeneva](https://github.com/Starkka15/Seeneva.UWP) (comics, with OPDS) · [Warzone 2100 4.7.0](https://github.com/Starkka15/warzone2100-w10m) · [Revenant](https://github.com/Starkka15/revenant-browser-w10m) (WebKit engine, archived; use [Gecko-w10m](https://github.com/Computershik73/gecko-w10m) or [Venetium](https://github.com/Computershik73/venetium-w10m), both by [Computershik73](https://github.com/Computershik73)) |
| **WebDroid x86** | [WebDroid x86](https://github.com/Starkka15/webdroid-x86) (BlissOS Android 15 for x86 tablets with webOS as the whole interface, alpha) · [Lunacy fork](https://github.com/Starkka15/Lunacy/tree/webdroid-x86) (the webOS environment it runs) · [driver feed](https://github.com/Starkka15/webdroid-x86-drivers) (per-device driver packages through Preware) |
| **LuneOS on Lumia** | Bringing LuneOS to the Lumia 950 on a mainline kernel (in progress): [firmware](https://github.com/Starkka15/talkman-firmware) · [meta-webos-ports](https://github.com/Starkka15/meta-webos-ports) · [IMS daemon](https://github.com/Starkka15/luneos-imsd) |
| **Windows Mobile** | [SynCE, modernized](https://github.com/Starkka15/synce-modernized) (sync Windows Mobile/CE devices with current Linux) |
| **Linux / Steam Deck** | [Optima](https://github.com/Starkka15/Optima) (Ubisoft client) · [Maxima](https://github.com/Starkka15/Maxima) (EA client) · [PadPilot](https://github.com/Starkka15/padpilot-linux) and its [Decky plugin](https://github.com/Starkka15/padpilot-decky) (Controller Companion profiles) · [Vortex](https://github.com/Starkka15/Vortex) (mod manager, Linux port) · [Wallpaper Engine for GNOME](https://github.com/Starkka15/wallpaperengine-gnome) |
| **PC games & media** | [EmergeNYC Livery Studio](https://github.com/Starkka15/emergenyc-livery-studio) (see textures on the vehicles in 3D, save UV templates, make livery mods) · [TV Show Organizer](https://github.com/Starkka15/tv-show-organizer) (sorts messy TV folders into a Plex/Jellyfin library) |

---

*If it still powers on, it deserves software.*
