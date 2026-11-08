A room is where you meet: up to 16 people, four battle tables, a queue at each table, and spectators. Rooms connect directly between players (or through a relay when that fails): no port forwarding. Everyone in a room needs the same Ember build.

Open Ember with **F1** (or **View + Start** together on a pad). From Home, **Online play**<!--msg:home.online--> has everything below.

![A room: its tables, members and your team](images/menu-room.png)

## Make a private room

1. **Online play**<!--msg:home.online--> > **Create room**<!--msg:online.create-->, leave **Visibility**<!--msg:public.visibility--> on **Private**<!--msg:public.visibility.private-->, then **Create room**<!--msg:online.create--> again.
2. The invitation goes to your clipboard straight away. Send it to the people you want to play (it is also saved as `invitation.txt` in `%APPDATA%\umvc3e`).
3. Later, in the room: **More…**<!--msg:room.v2.more--> > **Copy invitation**<!--msg:room.copy_invitation--> copies it again, and **Copy short link**<!--msg:room.copy_short_invitation--> makes a short link for chat, such as `umvc3.ember.fraccie.be/j#ABCD-EFGH-JKMN`. If the link service does not answer, the full invitation is copied instead.

## Join a room

- **From a link:** open the short link in your browser. It starts Ember (or brings it to the front) and joins. This needs the setup's install on Windows: the zip does not register links.
- **From an invitation:** copy it, then **Online play**<!--msg:home.online--> > **Join room**<!--msg:online.join--> > **Paste invitation**<!--msg:room.paste_invitation--> and **Join room**<!--msg:online.join-->. A short link or its bare 12-letter code works here too.

## Play at a table

- Choose a table and **Play as P1**<!--msg:room.take_p1_seat--> or **Play as P2**<!--msg:room.take_p2_seat-->. When both seats are taken, **Join queue**<!--msg:room.join_queue-->.
- Pick your team (the room's **Fighter** row, or **F** / **X**): see [Rematch and changing team](Rematch-and-Changing-Team) for changing it between games.
- **Ready up**<!--msg:room.ready_up-->. When both fighters are ready, the game starts by itself. Once your opponent is ready you have 90 seconds; the countdown shows for the last 30, then the seat goes to the next player.
- A set is first to 2 and the winner stays: the loser goes to the back of the queue. The host can change this per table under **Table options**<!--msg:room.table_options-->.
- **Leave seat**<!--msg:room.leave_seat--> gives your seat to the next player in the queue; in the middle of a set Ember asks first, since it ends your set. **Leave room**<!--msg:room.leave--> takes you back to Home; hiding Ember (F1) keeps you in the room.

If your opponent's game never starts the fight, the match is called off after 30 seconds: "Your opponent's game never started the fight, so the match was called off."<!--msg:match.opponent_never_started-->

## Public rooms

A public room is listed for every UMvC3 Ember player, who can join it without an invitation.

![The public rooms list](images/menu-public-rooms.png)

- **Set up once:** **Online play**<!--msg:home.online--> > **Public rooms**<!--msg:screen.public_rooms--> asks you to **Set up public rooms**<!--msg:public.setup-->. Public rooms need an Ember ID: Ember creates one on this PC if you have none, and trusts Ember's room service (`bridge.embernetplay.link`). You can remove that any time under Ember ID > Linked accounts.
- **On Linux and the Steam Deck** the setup says **Create your Ember ID first**<!--msg:public.setup_create_id-->: choose **Create Ember ID**<!--msg:identity.enable--> and a **Passphrase for this PC**<!--msg:identity.local_passphrase-->, then set up public rooms again. Ember asks for the passphrase once each time the game starts.
- **Join:** pick a room in the list, or **Quick join**<!--msg:public.quick--> takes the open room near you with the most free seats. **Paste room link**<!--msg:public.paste_link--> joins a public room from its link.
- **Host:** **Create room**<!--msg:public.create_room--> in the list, or **Create room**<!--msg:online.create--> with **Visibility**<!--msg:public.visibility--> set to **Public**<!--msg:public.visibility.public-->. Its name is the room name you give (your player name's room by default). Inside, the room says **Listed in Public rooms**<!--msg:room.v2.listed-->.
- A room on another Ember build shows **Locked**<!--msg:public.locked--> and cannot be joined; update first (see [Updates and nightlies](Updates-and-Nightlies)).
- The host's game keeps the listing alive. When the host leaves, the room goes on as a private room and drops off the list within a minute and a half.

![Public rooms setup](images/menu-public-setup.png)

## When joining fails

| The menu says | What to do |
|---|---|
| "The host is on a different UMvC3 Ember Netplay package. Both players need the same version."<!--msg:runtime.invite_other_build--> | Both of you update to the same build. |
| "This invitation has expired. Ask the host to copy a new one."<!--msg:runtime.invite_expired--> | Ask for a fresh invitation. |
| "Could not reach the host, directly or through a relay. …"<!--msg:runtime.host_unreachable--> | The room may have closed; otherwise a firewall or VPN is in the way. See [Troubleshooting](Troubleshooting). |
| "Could not reach the relay server. …"<!--msg:runtime.relay_unreachable--> | Check your connection, firewall or VPN. |
| "No room was found for this short link. …"<!--msg:runtime.invite_short_unknown--> | The room has closed, or the code is mistyped. |
