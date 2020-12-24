# Documentation

## Chat
<details>
<summary>Content</summary>

### chatUserAction

### checkActiveChat 

### closeModal

### createRoom

### filter

### filterTab

### getClientInfo

### getRoomMembers

### handleInvite

### handleRoomAction_c

### handleSnackInteraction

### msgBuilder

### refreshRooms

### refreshUsers

### roomJoin

### roomTabAction


### scrollToBottom

### sendMessage_c

### sendRoom

### Socket.on
<details>
<summary>Content</summary>

#### invitation

#### joinRoomResponse

#### newmsg

#### room_action_response

#### roomalert

#### sendRoomResponse

#### updateClientList

#### updateClientNames

#### updateRooms

#### updateSubs

#### validateNameResponse
</details>

### switchChats

### updateActiveRoom

### updateRoomMembers

</details>

## Functions
<details>
<summary>Content</summary>

### acceptInvitation

### checkSub

If the client is subscribed to a room sends a message to socket.on handler corresponding to sockmsg and returns false, if not then it returns true.

### clearRoom

### disbandRoom

### genericRoomResponse

'response' specifies what socket.on handler the message belongs, 'success' is whether the request was successful or not, 'reason' is an empty string if
the request is successful,and if not, it will specify the cause.

### getClientList

sends the list of clients to requesting socket excluding itself

### getClientNames

Sends clientNames

### getKeyByValue

Gets the corresponding key from value in an object where values are unique.

### getRooms

Sends the list of rooms in a filtered fashion to protect fields such as room password

### getSocketID

It is a helper function that is an alternative to 'socket.id'.

### getSubscriptions

Sends the list of subscriptions

### getSyncInfo

### handleAutoRoomTransfer

### handleDisconnect

Removes client from clients, clientNames and subscriptions. Calls helper functions to update the room the user was associated with.

### handleConnection

Adds client to clients 

### handleInvitation

### handleMemberCount

### handleRoomAction

### joinRoom

Lets a client join a room only if the following conditions are met:

1- If the request is made for a valid room

2- If the user is not already subscribed to a room

3- If the target room has available space

4- If the room is password protected, does the supplied password field match

### kickUser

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

Emits either room or individual message depending on the supplied recipient properties

### sendRoomAlert

### setName

It takes in client names object, user name, and the socket id of the requesting socket.
Sets the name as socket id => name pair in the object.

### setSyncInfo

### transferOwner

### validateName

Checks whether clientNames have the name already or not and responds respectively

</details>

## Index
<details>
<summary>Content</summary>

### Express

### Helmet

### RateLimit

### SlowDown

### Socket.io
</details>

## Landing

## Mainvid
<details>
<summary>Content</summary>

### coolRound

### extractYTid

### getDesiredTime

### getPlayState

### initPlayer

### loadAll

### loadIndividual

### onPlayerError

### onPlayerReady

### onPlayerStateChange

### onYouTubeIframeAPIReady

### organizeVidDisplay

### resetVideoInputs

### setAllstates

### setPlayerTitle

### setState

### synchronizePlayers

### syncInfo

### validRoom

### Youtube

</details>

## Sidebar

## Snackbar
