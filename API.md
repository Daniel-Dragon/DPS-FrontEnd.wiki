#Endpoints

## User Management

|Type|Endpoint|Function|
|----|--------|--------|
|PUT|/api/user/register|Check payload, ensure user isn't already registered.(Uses register form object). If successful return a token for session authentication.
|GET|/api/user/authenticate|Checks payload to determine if user details are correct, if so return a token for session authentication and object with users info as well as a permissions object.|
|GET|/api/user| Returns all registered users.|
|PUT|/api/user| Gives user object, expect authentication token as response, permissions, and the updated user object returned|

## Events

|Type|Endpoint|Function|
|----|--------|--------|
|GET|/api/events|Returns all events as an array of Event objects|
|GET|/api/events/{id}|Returns all information for an event with volunteers obfuscated, if admin the usernames will be shown.|
|PUT|/api/events|If successfully created event, return the event. Body of the request contains the event.|
|PUT|/api/events/{eventId}/{jobId}| passing in UserId|
|PUT|/api/events/unregister/{eventId}/{jobId}| passing in UserId|
|DELETE|/api/events/{eventId}|If event is removed successfully, return null.|
|DELETE|/api/events/{eventId}/{jobId}|If job is removed successfully, return null.|

## Messages (DEPRECATED)

|Type|Endpoint|Function|
|----|--------|--------|
|GET|/api/message/all|Get array of conversations. Get all conversations and 100 messages per conversation. This will be called once when you log in|
|GET|/api/message|Get array of conversations. Get only unread messages from all conversations. We will integrate them client side.|
|PUT|/api/message/new/{convoID}|Body contains message. Put message in body into conversation specified.|
|PUT|/api/message/read/{convoID}|Body contains 'numNew' which is how many new messages client knows about and is acknowledging. That number of messages should be marked as read on server.|
|PUT|/api/message/new/convo|body contains object with 'with' property that contains email they want to start a conversation with. If successful, return a success response. If failed maybe we should return a reason?|



# Object Shapes

## Event
```javascript
{
    ID: number;
    name: string;
    startTime: Date;
    endTime: Date;
    description: string;
    jobs: jobs[];
}
```

## Job
```javascript
{
    ID: number;
    name: String;
    startTime: Date;
    endTime: Date;
    volunteer: Volunteer;
}
```

## Volunteer
```javascript
{
    ID: number;
    name: String;
    email?: String;
}
```

## User
```javascript
{
    ID: number;
    name: String;
    email: String;
    phoneNumber: String;
}
```

## Permissions
```javascript
{
    admin: Boolean;
    employee: Boolean;
    volunteer: Boolean;
    developer: Boolean;
}
```

## Conversation
```javascript
{
    ID: number;
    with: string;
    numNew: number;
    messages: Message[];
}
```

## Message
```javascript
{
    from: string;
    message: string;
    time: Date;
}
```