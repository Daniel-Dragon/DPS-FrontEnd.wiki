# User Management

|Type|Endpoint|Function|
|----|--------|--------|
|POST|/api/user/register|Check payload, ensure user isn't already registered. If successful return a token for session authentication.|
|GET|/api/user/authenticate|Checks payload to determine if user details are correct, if so return a token for session authentication and object with users info.|

# Events

|Type|Endpoint|Function|
|----|--------|--------|
|GET|/api/events|Returns all events as an array of Event objects|
|GET|/api/events/{id}|Returns all information for an even with volunteers obfuscated, if admin the usernames will be shown.|
|PUT|/api/events/new|If successfully created event, return the event.|

# Object Shapes

## Event
|Type|Code|
|----|----|
|Event|
export interface Event {
    id: Number;
    name: String;
    startTime: Date;
    endTime: Date;
    description: String;
    volunteerGroups: VolunteerGroup[];
}|
|Volunteer Group |
export interface VolunteerGroup {
    title: String;
    startTime: Date;
    endTime: Date;
    volunteers?: Volunteer[];
}|
|Volunteer|
export interface Volunteer {
    name: String;
    email: String;
    startTime: Date;
    endTime: Date;
}|