# User Management

|Type|Endpoint|Function|
|----|--------|--------|
|POST|/api/user/register|Check payload, ensure user isn't already registered. If successful return a token for session authentication.|
|GET|/api/user/authenticate|Checks payload to determine if user details are correct, if so return a token for session authentication.|


# Events

|Type|Endpoint|Function|
|----|--------|--------|
|GET|/api/events|Returns all events as an array of objects with Event Name, Event Location, When, Duration, and Description|
|GET|/api/events/{id}|Returns all information for an even with volunteers obfuscated, if admin the usernames will be shown.|
|PUT|/api/events/new|If successfully created event, return the event.|
