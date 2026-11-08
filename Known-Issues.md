These are open problems players can run into with the current nightly, each with its issue on [the public issue tracker](https://github.com/FRaccie/UMVC3-Ember/issues) (labelled `known-issue`). There is no need to report them again; a comment on the issue with what you saw, and your logs, helps. Crashes and desyncs reach the developers by themselves (see [Reports](Reports)).

## Netplay

- **Some online matches desync** ([issue 1](https://github.com/FRaccie/UMVC3-Ember/issues/1)). Now and then the two games stop agreeing on the fight, so the two players see different fights: the netplay panel (F5) shows **DESYNC** after the state checks differ three times in a row, and the other player may then leave the match. Causes found so far are fixed in nightly `20261108.1804`; update if yours is older. Go back to the room and start the next game. Ember reports each desync by itself. A single check that differs and then matches again is harmless: the fight stays in sync.
- **Minimising the game lags both players** ([issue 2](https://github.com/FRaccie/UMVC3-Ember/issues/2)). If one player minimises the game during a fight, that game drops to about 22 frames a second and the other side stalls and rolls back to keep pace. Alt+Tab without minimising is fine. Keep the game visible during a fight.

## Menus

- **The keyboard can't be chosen in Ember's menu** ([issue 3](https://github.com/FRaccie/UMVC3-Ember/issues/3)). The Player screen has no Use keyboard row in this build. The keyboard plays when no controller is connected; see [Keyboard players](Keyboard-Players).
- **Help > Report a problem does nothing** ([issue 4](https://github.com/FRaccie/UMVC3-Ember/issues/4)). Report on [the issue tracker](https://github.com/FRaccie/UMVC3-Ember/issues) instead; see [Reports](Reports#reporting-a-problem-yourself).
- **Some help texts still describe SF4 Ember.** Ember's Help > Controls says Start opens Ember (it is View + Start together, or F1) and names kick buttons. A few messages name the log `umvc3e.log`: it is `umvc3-ember.log`, in `%APPDATA%\umvc3e`.

## Platforms

- **The Steam Deck and Linux install are new** and have been tried on few machines, not yet with Flatpak Steam. See [Install on the Steam Deck](Install-Steam-Deck), and please [report](https://github.com/FRaccie/UMVC3-Ember/issues) how it went.
