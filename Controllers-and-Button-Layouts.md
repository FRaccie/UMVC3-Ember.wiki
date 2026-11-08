Ember reads every controller itself (Xbox, PlayStation, Nintendo pads and arcade sticks) and hands it to the game as an Xbox pad, so the game's own menus and button table work with all of them. You choose which controller is yours; in a room, only that one plays.

## Choose your controller

**Settings** > **Player**<!--msg:settings.tab.player--> > **Change controller**<!--msg:player.change_controller--> (in a room: the room's **Controllers** row opens the same screen).

1. Let go of every button.
2. Press a button on the controller you want, then release it. Pressing one on your current controller keeps it; Esc cancels.

![Settings > Player](images/menu-player.png)

You cannot change controller during a fight. Until a controller is chosen, Home shows **Choose gameplay controller**<!--msg:home.choose_controller--> and rooms ask you to **Assign or reconnect your controller in Settings > Player & controller.**<!--msg:room.controller_required-->

If your chosen controller is unplugged, the first controller the game has plays instead, so Ready is not held up; yours stays in the list as **Not connected**<!--msg:controllers.value_absent--> and plays again once it is back.

## The controller list

**Settings** > **Player**<!--msg:settings.tab.player--> > **Controllers**<!--msg:player.controllers--> lists every connected controller with its picture. Press buttons to test them: they light up on screen. Select a controller for:

- **Play with this controller**<!--msg:controllers.choice_play-->: make it yours.
- **Button layout**<!--msg:controllers.choice_layout-->: choose what each button does in fights (below).
- **Set up buttons**<!--msg:controllers.choice_setup-->: for a controller Ember does not know (below).
- **Forget button setup**<!--msg:controllers.choice_forget-->: go back to how it worked before you set it up (from the next start).

![The controller list, with live input test](images/menu-controllers.png)

What a row can say:

- **Yours**<!--msg:controllers.value_yours-->: you play with it.
- **Steam Input**<!--msg:controllers.value_steam-->: Steam handles this controller, so its buttons follow your Steam settings. To let Ember handle it, turn off Steam Input for Ultimate Marvel vs. Capcom 3 in Steam (or start Ember outside Steam). On a Steam Deck the built-in controls show as **Steam Deck controls**<!--msg:controllers.steam_deck_name-->, which is expected.
- **Not set up**<!--msg:controllers.value_unmapped-->: Ember does not know its buttons yet, and it cannot play until it is set up.
- **Not in use**<!--msg:controllers.value_full-->: the game has room for four controllers; unplug another one.

## Set up an unknown controller or stick

When you press a button on a controller Ember does not know, at the main menu, Ember offers to set it up (**New controller**<!--msg:pad_setup.prompt_heading-->; it takes about a minute). Or choose **Set up buttons**<!--msg:controllers.choice_setup--> in the list. Setup runs from the main menu, outside a room.

The setup asks for each input in turn: the four directions, **L**, **M**, **H**, **S**, **A1**, **A2**, then optional ones (L, M and H together; A1 and A2 together; stick clicks and directions), then Start and Select. Press the button you want for each one and let go.

- **S** also selects in Ember's menus and **H** goes back.
- Skip an optional one with Space, or on the controller with the input you gave for Right; go back a step with Backspace, or the one you gave for Left.
- Hold any button for 3 seconds (or press Esc) to cancel. Nothing is saved until you choose **Save** on the last screen.

![The setup, mid-way](images/menu-pad-setup.png)

## Button layout

**Button layout**<!--msg:controllers.choice_layout--> sets which attack each button does in fights, per controller; it is offered at the end of a setup too. You can change it between games in a room, not during a fight.

- **Try your buttons**<!--msg:button_layout.test-->: press buttons and see which attacks they do.
- One row per attack (L, M, H, S, A1, A2, L+M+H, A1+A2): select it, then press the button you want. If another button had it, the two swap.
- **Menu confirm** and **Menu back**: the buttons that select and go back in Ember's menus.
- **Change one button**: choose exactly which attacks one button does, any mix, or none.
- **Preset**: **Default** (the game's own layout: A = S, B = H, X = L, Y = M, LB = A1, RB = A2, LT = A1+A2, RT = L+M+H) or **Triggers for A1 and A2** (for six-button pads).
- **Use the game's layout**: Ember stops changing this controller's buttons.

![A controller's button layout](images/menu-button-layout.png)

Your layout shows in the game's own Controls menu too. Changing a button there hands that controller to the game's own button table, until you save its layout in Ember again. Your layout only changes your own buttons: your opponent never sees it.

Layouts are saved in `%APPDATA%\umvc3e\umvc3-ember-preferences.json`, your chosen controller in `umvc3-ember-controller.txt`, and Ember's setups in `umvc3-ember-padmaps.txt`.

## Ember's own keys and buttons

| Key | Pad | What |
|---|---|---|
| F1 (or F10) | View + Start together | Show or hide Ember (during a fight: the room board over it) |
| F5 (or F3) | | Show or hide the netplay panel during a fight |
| Arrows, Enter, Esc | stick or d-pad, your confirm and back buttons | Move, select, go back |

There is no pause in a netplay fight: Start does nothing there.
