# Documentation

## Chat
<details>
<summary>Content</summary>

### chatUserAction

When a chat user is clicked initiates switch chat and sets the active object.

### checkActiveChat 

Checks whether an active object is present and displays/hides chat input respectively.

### closeModal

Closes modal when an outside click is made (out of modal content).

### createRoom

Displays createRoom modal.

### filter

Calls filterTab on user input in search bars.

### filterTab

Depending on the search input id it filters users/rooms that includes the input text.

### getClientInfo

The backbone of the chatting system, it updates everything on an interval.

### getRoomMembers

Returns an array of members who are currently in the same room as user.

### handleInvite

Gathers required info and emits an invitation.

### handleRoomAction_c

Sends the intent to server when a room action button is clicked.

### handleSnackInteraction

Currently used for handling of accepting incoming invitations.

### msgBuilder

Builds a html string to be appended to chat panel. 

### refreshRooms

Refreshes visual presentation of rooms in the following order:

1- Active/Subscribed Room
2- Message Alert Room
3- Room 

### refreshUsers

Refreshes visual presentation of users in the following order:

1- Active User (In chat panel)
2- Message Alert User
3- User

### roomJoin

Called when a subscribed room is clicked sets the active object to a room.

### roomTabAction

If subscribed calls roomJoin, if not and already subscribed to another room alerts the user, and if else it will open up a join modal for room.

### scrollToBottom

Scrolls down to bottom of the element(s) with given class name.

### sendMessage_c

Sends the user message to server and updates the visual interface as well.

### sendRoom

Sends a room entry request to server.

### Socket.on
<details>
<summary>Content</summary>

#### invitation

Displays an invitation snackbar on invitation request to user.

#### joinRoomResponse

Informs the user about user's join request for a room.

#### newmsg

Handles new messages from rooms and users

#### room_action_response

Informs the user about user's room action result.

#### roomalert

Informs the user about a room event.

#### sendRoomResponse

Informs the user about user's room creation request.

#### updateClientList

Updates client list.

#### updateClientNames

Updates client names.

#### updateRooms

Updates rooms.

#### updateSubs

Updates subscriptions.

#### validateNameResponse

Validates username.

</details>

### switchChats

Switches the chat panel to a new or existing one.

### updateActiveRoom

Updates active room information panel.

### updateRoomMembers

Updates active room member information.

</details>

## Functions
<details>
<summary>Content</summary>

### acceptInvitation

Accepts an invitation to a room if the socket is not subscribed and the room is valid and available.

### checkSub

If the client is subscribed to a room sends a message to socket.on handler corresponding to sockmsg and returns false, if not then it returns true.

### clearRoom

Unsubscribes all sockets from a room.

### disbandRoom

Deletes a room and updates the affected systems.

### genericRoomResponse

'response' specifies what socket.on handler the message belongs, 'success' is whether the request was successful or not, 'reason' is an empty string if
the request is successful,and if not, it will specify the cause.

### getClientList

sends the list of clients to requesting socket excluding itself.

### getClientNames

Sends clientNames.

### getKeyByValue

Gets the corresponding key from value in an object where values are unique.

### getRooms

Sends the list of rooms in a filtered fashion to protect fields such as room password.

### getSocketID

It is a helper function that is an alternative to 'socket.id'.

### getSubscriptions

Sends the list of subscriptions.

### getSyncInfo

Gets the information on a room owner's players and sends it to client.

### handleAutoRoomTransfer

In an event where a room owner disconnects or leaves willingly, it decides whether to shut down the room or transfer the ownership.

### handleDisconnect

Removes client from clients, clientNames and subscriptions. Calls helper functions to update the room the user was associated with.

### handleConnection

Adds client to clients.

### handleInvitation

Sends the invitation to its recipient.

### handleMemberCount

When a user leaves the room it decrements the room member count.

### handleRoomAction

Checks whether the intended action is valid or not and proceeds accordingly.

### joinRoom

Lets a client join a room only if the following conditions are met:

1- If the request is made for a valid room

2- If the user is not already subscribed to a room

3- If the target room has available space

4- If the room is password protected, does the supplied password field match

### kickUser

Forcefully removes a user from a room.

### processRoom

Creates room if the following conditions are met:

1- If the room name is a non-empty string and its length does not exceed 50 characters

2- If the room description is a non-empty string and its length does not exceed 50 characters

3- If the capacity is an integer greater than zero and less than or equal to 100

4- If the room name does not already exists 

### removeArrayElem

Removes an element with given index from the given array.

### safeSanitize

It is intended for especially the removal of script tags from user inputs.

It takes an object if it is not a string returns empty string and if it is, it uses sanitizeHtml module to clean up.

### searchRoom

In an array of room objects 'compare' defines the property to be used in comparison and
'to' is the value that will be compared returns the resulting index, -1 if not found.

### sendMessage

Emits either room or individual message depending on the supplied recipient properties.

### sendRoomAlert

Sends a message to subscribed sockets.

### setName

It takes in client names object, user name, and the socket id of the requesting socket.
Sets the name as socket id => name pair in the object.

### setSyncInfo

Sets the state of a room owner client's players in server to inform subscribers when they turn sync on.

### transferOwner

Transfers the ownership of a room to another user on request.

### validateName

Checks whether clientNames have the name already or not and responds respectively.

</details>

## Index
<details>
<summary>Content</summary>

### Express

https://expressjs.com/

### Helmet

https://helmetjs.github.io/

### RateLimit

https://www.npmjs.com/package/express-rate-limit

### SlowDown

https://www.npmjs.com/package/express-slow-down

### Socket.io

https://socket.io/

</details>

## Mainvid
<details>
<summary>Content</summary>

### coolRound

Rounds a number to two decimal places and prevents faulty rounding.

### extractYTid

Extracts the youtube video id from a given youtube video url.

### getDesiredTime

Currently returns the second argument but the process can change due to optimizations.

### getPlayState

Returns the corresponding string of a state signal.

### initPlayer

Initializes a Youtube player.

### loadAll

Loads a single youtube video to all players.

### loadIndividual

Loads non-empty url fields to their respective players.

### onPlayerError

Handles 150 error which is simply a video that does not allow embeds.

### onPlayerReady

Mutes players on ready and runs helper functions.

### onPlayerStateChange

Calls helper functions and if the player is playing a video for the first time pauses it and rewinds to start.

### onYouTubeIframeAPIReady

Initializes all players.

### organizeVidDisplay

Resizes video players based on the current shown count.

### resetVideoInputs

Resets the url fields.

### setAllstates

Sets all control states.

### setPlayerTitle

Sets player title visually.

### setState

Sets a state of a player.

### synchronizePlayers

Synchronization functions only when the player state is one of 'PLAYING','ENDED','PAUSED' and it matches the target player.

### syncInfo

If the user is an owner then it will send the player statuses and if the user is only subscribed it will receive the owner's player statuses.

### validRoom

Returns false if the user is not subscribed or an owner and returns true if the user is not an owner.


</details>
