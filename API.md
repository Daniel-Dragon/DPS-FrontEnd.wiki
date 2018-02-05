# User Management

|Type|Endpoint|Function|
|----|--------|--------|
|POST|/user/register|Check payload, ensure user isn't already registered. If successful return a token for session authentication.|
|GET|/user/authenticate|Checks payload to determine if user details are correct, if so return a token for session authentication.|


# Events

|Type|Endpoint|Function|
|----|--------|--------|
|GET|/events|Returns all events as an array of objects with Event Name, Event Location, When, Duration, and Description|
|GET|/events/{id}|Returns all information for an even with volunteers obfuscated, if admin the usernames will be shown.|
