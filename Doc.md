# Documentation

## safeSanitize

It is intended for especially the removal of script tags from user inputs.

It takes an object if it is not a string returns empty string and if it is, it uses sanitizeHtml module to clean up.

## getSocketID

It is a helper function that is an alternative to 'socket.id'.

## getKeyByValue

Gets the corresponding key from value in an object where values are unique.

## removeArrayElem

Removes an element with given index from the given array.

## setName

It takes in client names object, user name, and the socket id of the requesting socket.
Sets the name as socket id => name pair in the object.



