Every build of UMvC3 Ember is a **nightly** for now: a test build made from the newest code, named like `1.0.0-nightly.20261108.1200.abcdef0` (the date and time it was built, then its commit). The [releases](https://github.com/FRaccie/UMVC3-Ember/releases) keep the newest five. Nightlies are untested: they can crash or desync, and their reports help (see [Reports](Reports)).

## Updating from the game

When a newer nightly is out, Ember's Home says **Update available**<!--msg:updates.launch_heading-->:

- **Update now**<!--msg:updates.launch_now--> closes the game, downloads the new setup from GitHub, checks it, installs it over your copy and starts the game again. Your settings, team and Ember ID are kept.
- **Later**<!--msg:updates.launch_later--> asks again next time; **Skip this version**<!--msg:updates.launch_skip--> waits for the one after.

![An update on offer](images/menu-updates.png)

Ember looks for updates when the game starts (at most every 6 hours) and offers them only on Home, never in a room or a fight. Help & about > **Check for updates**<!--msg:updates.check--> looks straight away.

- **Zip install on Windows:** Ember cannot update a copy the setup did not install; **Update now**<!--msg:updates.launch_now--> opens the download page instead. Extract the new zip over the old folder with the game closed.
- **Steam Deck and Linux:** the update runs inside the game's Proton folder, the same way. The Steam Deck's own scripts are refreshed only by running the installer again (see [Install on the Steam Deck](Install-Steam-Deck)).
- The update's log is `umvc3-ember-update.log` in `%APPDATA%\umvc3e` (on Linux, in the game's Proton folder).

## Everyone in a room needs the same build

Players on different builds cannot share a room: an invitation from another build says "The host is on a different UMvC3 Ember Netplay package. Both players need the same version."<!--msg:runtime.invite_other_build--> and a public room on another build shows **Locked**<!--msg:public.locked-->. When a new nightly comes out, update together.

## When a build stops playing online

- **A nightly plays online for 7 days after it was built.** After that Ember says "This test build expired on (date). Get the latest nightly to play online." The date is checked against Ember's server, not your PC's clock, so changing the clock does not help.
- **An out-of-date build:** when a nightly is too old to meet the others (for example after a change to how rooms talk), Ember's server marks it out of date, and Ember says "This version (…) is out of date: update it to play online." Home then offers the update as **Update needed to play online**<!--msg:updates.required_heading-->.
- Until Ember's server has answered, a nightly waits: "Checking this test build with umvc3.ember.fraccie.be. Online play starts when it answers."

Offline play (Training, Versus, Arcade and the game's other modes) keeps working in every case: **Play offline**<!--msg:home.offline--> on Home.
