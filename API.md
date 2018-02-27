# User Management

|Type|Endpoint|Function|
|----|--------|--------|
|POST|/api/user/register|Check payload, ensure user isn't already registered. If successful return a token for session authentication.|
|GET|/api/user/authenticate|Checks payload to determine if user details are correct, if so return a token for session authentication.|
|GET|/api/user/this|Check payload for auth token, give back object containing all information about user associated with token.|


# Events

|Type|Endpoint|Function|
|----|--------|--------|
|GET|/api/events|Returns all events as an array of Event objects|
|GET|/api/events/{id}|Returns all information for an even with volunteers obfuscated, if admin the usernames will be shown.|
|PUT|/api/events/new|If successfully created event, return the event.|

# Object Shapes

## Event
export interface Event {
    id: Number;
    name: String;
    startTime: Date;
    endTime: Date;
    description: String;
    volunteerGroups: VolunteerGroup[];
}

export interface VolunteerGroup {
    title: String;
    startTime: Date;
    endTime: Date;
    volunteers?: Volunteer[];
}

export interface Volunteer {
    name: String;
    email: String;
    startTime: Date;
    endTime: Date;
}