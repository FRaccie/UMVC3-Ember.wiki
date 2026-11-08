First check that everyone has the same, current nightly (see [Updates and nightlies](Updates-and-Nightlies)), and look at [Known issues](Known-Issues). The install guides have their own troubleshooting: [Windows](Install-Windows#troubleshooting), [Steam Deck](Install-Steam-Deck#troubleshooting).

## Starting

- **The game starts without Ember.** It was started from Steam. Start **UMvC3 Ember Netplay** from the Start menu (on the Steam Deck: its own library tile).
- **"UMvC3 was not found in your Steam libraries."** Start the launcher with the game's folder: `umvc3-ember-launcher.exe --game "D:\SteamLibrary\steamapps\common\ULTIMATE MARVEL VS. CAPCOM 3"`.
- **"An older UMvC3 Ember (dinput8.dll) is in the game's folder"** Delete `dinput8.dll` (and `umvc3-net.exe`, `crashpad_handler.exe` if they are there) from the game's folder: the launcher does not need them.
- **The game will not start, or Ember's files disappear.** Antivirus programs can flag unsigned mods: add an exception for Ember's folder, `%LOCALAPPDATA%\Programs\UMvC3 Ember Netplay`.
- **Ember does not show.** Press F1 (or View + Start together on a pad) with the game's window in front.

## Rooms

- **"Could not reach the host, directly or through a relay. …"**<!--msg:runtime.host_unreachable--> or **"Could not reach the relay server. …"**<!--msg:runtime.relay_unreachable--> On Windows this is usually the firewall: Ember's network helper, `umvc3-net.exe`, needs to take connections. Run the setup again with **Allow Ember's network helper through Windows Firewall** on, or allow `umvc3-net.exe` in Windows Security > Firewall & network protection > Allow an app through firewall. A VPN can block it too. The room may also simply have closed.
- **Networking is unavailable. Offline is available.**<!--msg:runtime.networking_unavailable--> The network helper is missing or would not start, often because an antivirus took `umvc3-net.exe`: restore it or reinstall.
- **"The host is on a different UMvC3 Ember Netplay package. …"**<!--msg:runtime.invite_other_build--> Update to the same build.
- **Create room and Join room are greyed out.** Choose your controller first (Settings > Player > Change controller), or the build has expired: see [Updates and nightlies](Updates-and-Nightlies#when-a-build-stops-playing-online).
- **Public rooms ask for an Ember ID.** See [Rooms and public rooms](Rooms-and-Public-Rooms#public-rooms). On Linux and the Steam Deck the Ember ID has a passphrase, asked once each time the game starts: **Unlock your Ember ID first**<!--msg:public.setup_needs_id--> means it has not been entered yet.
- **"Your opponent's game never started the fight, so the match was called off."**<!--msg:match.opponent_never_started--> The other game did not get to the fight within 30 seconds (it may have been in a menu or loading). Ready up again.

## Fights

- **It feels laggy.** Press F5 for the netplay panel: **Ping**, the **Link** (`direct`, or `relay` when a direct connection failed), **Input delay** and **Rollbacks**. A relay link and a long ping mean more rollbacks. If the other player minimised the game, that slows you down too ([issue 2](https://github.com/FRaccie/UMVC3-Ember/issues/2)). Wired connections help.
- **The panel says DESYNC.** The two games stopped agreeing on the fight; Ember has sent a report by itself ([issue 1](https://github.com/FRaccie/UMVC3-Ember/issues/1)). Go back to the room and play the next game.
- **My controller does nothing.** Check Settings > Player > Controllers: it must be **Yours**<!--msg:controllers.value_yours-->, and a controller **Not set up**<!--msg:controllers.value_unmapped--> needs its setup first. See [Controllers and button layouts](Controllers-and-Button-Layouts).

## Logs

Your logs are in `%APPDATA%\umvc3e` (type it in Explorer's address bar); on Linux and the Steam Deck in `drive_c/users/steamuser/AppData/Roaming/umvc3e` inside the game's Proton folder (`steamapps/compatdata/357190/pfx`).

| File | What |
|---|---|
| `umvc3-ember.log` | The game's log; `umvc3-ember.prev.log` is the run before |
| `umvc3-ember-launcher.log` | The launcher's |
| `umvc3-ember-update.log` | The last in-game update's |

Crashes and desyncs reach the developers by themselves (see [Reports](Reports)). For anything else, open an issue on [the public issue tracker](https://github.com/FRaccie/UMVC3-Ember/issues) with these logs attached, your build, and roughly when it happened.
