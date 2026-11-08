UMvC3 Ember sends reports by itself when something goes wrong, so problems get fixed without you having to write them up. They go to the developers' own error tracker (a Bugsink server at `bugsink.fraccie.be`), not to a third party, and are used only to fix Ember.

## What is sent

| When | What the report holds |
|---|---|
| The game crashes | A minidump of the crashed game (its memory around the crash: code, stacks and some of its data). On the next start, the crashed run's log and Ember's own dump of it follow. |
| A desync (both games stop agreeing) | The log, which side you were, the frame where the games first differed, both games' checks, and a dump of the game's state at that frame. |
| You play on the keyboard while a controller is plugged in, or a stick is not recognised | The log, with the controller's name and its ID (to teach Ember more controllers). |
| A room or a room's game fails, or an internal check of the netplay fails | The log and a one-line description. |

Every report is tagged with the Ember version, the game (`umvc3`) and whether it came from a player or from the developers' own test runs (`source=player` or `source=lab`). The crash reporter adds what any crash report has: the Windows (or Wine) version and the modules loaded.

## Your privacy

- **The log is sent whole** (`umvc3-ember.log`; its start and end when it is very long). It has your player name (your PC's name unless you set one under Settings > Player), the names of the people in your rooms, room names, your controller's name, and part of your Ember ID's public key. It has no passphrase and no private key.
- A minidump can hold paths on your PC, such as your Windows user folder (Ember is installed under it).
- Not sent: the launcher's and the update's logs, your settings, your Ember ID's key, or any other file.
- As with any connection, the server sees your IP address.
- There is no form: nothing you type is sent, apart from the names above as they appear in the log.

## Turning reports off

Create an empty file named `umvc3-ember-no-reports.txt` in `%APPDATA%\umvc3e` (type `%APPDATA%\umvc3e` in Explorer's address bar; on Linux and the Steam Deck the folder is `drive_c/users/steamuser/AppData/Roaming/umvc3e` in the game's Proton folder). Delete the file to turn reports on again. Crash dumps are still written to that folder, for you to send by hand if you like.

## Reporting a problem yourself

Crashes and desyncs reach the developers by themselves; for anything else, open an issue on [the public issue tracker](https://github.com/FRaccie/UMVC3-Ember/issues). Say what happened and roughly when, which build you have (Home's corner shows it), and attach `umvc3-ember.log` and `umvc3-ember-launcher.log` from `%APPDATA%\umvc3e`. Look at [Known issues](Known-Issues) first: those are tracked already. Ember's Help menu still shows **Report a problem**<!--msg:reports.problem-->, but it does nothing in this build ([issue 4](https://github.com/FRaccie/UMVC3-Ember/issues/4)).