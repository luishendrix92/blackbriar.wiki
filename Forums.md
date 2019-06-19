One of the tools a study group has, is a lightweight gamified forum activity where the activity is just one question or debate topic which group members are invited to participate and comment on. A forum topic only belongs to a particular group and has incentive mechanics such as extra points and roles for different acts (participating more then the rest, being the first responder, even for not participating at all!).

Forums have a plethora of validations on the backend and many errors can be thrown back to the endpoint callers if they try to send erroneous data or perform destructive requests on resources that are not owned by them.

![Sequence Diagram](https://blackbriarfiles.s3.amazonaws.com/Diagrama+de+secuencia+del+sistema.jpeg)

# Table of Contents

- [GET Requests](#get-requests)
  * [x] [List forums that belong to a group](#list-forums-that-belong-to-a-group)
  * [x] [Forum details](#forum-details)
- [POST Requests](#post-requests)
  * [x] [Create a forum activity](#create-a-forum-activity)
- [PUT Requests](#put-requests)
  * [x] [Publish a drafted forum](#publish-a-drafted-forum)
- [DELETE Requests](#delete-requests)
  * [x] [Remove a forum activity](#remove-a-forum-activity)

# GET Requests

## List Forums that belong to a Group

This method fetches all the groups that are part of a particular group. If you call this method as a student (regardless of whether you are a member of the group or not) you will not see the **forums that haven't been published yet**; only the **owner** of the group can see those groups (`published` set to `true`). This will not only be reflected in the `published` property but also the `startDate` settings property, which will also appear **`null`** if the forum hasn't yet been published.

### Endpoint

**URL**: `/api/groups/{groupId}/forums`

**Method**: `GET`

### Headers

| Key             | Value              |
| --------------- | ------------------ |
| `Authorization` | `Bearer ${TOKEN}`  |

### Paramters

| Key       | Category      | JS Type       | Java Type | Value                    |
| --------- | ------------- | ------------- | --------- | ------------------------ |
| `groupId` | Path variable | string/number | long      | The primary key of the group whom the forums you wish to retrieve belong to. |

### Request flow

**Response (Forum Resource List):**

```json
[
    {
        "id": 6,
        "title": "What's the square root of 25",
        "description": "Calculate the answer and reply with the number",
        "published": true,
        "created": "2019-06-10T00:44:44.767+0000",
        "settings": {
            "startDate": "2019-06-11T07:47:44.565+0000",
            "endDate": "2019-01-15T06:35:37.659+0000",
            "warriorPoints": 20,
            "healerPoints": 5,
            "warlockPoints": 10,
            "validResponsePoints": 10
        }
    }
]
```

## Forum details

Shows detailed information about a forum entity, including the current scoreboard (points and roles) of all the members inside this group. You can choose to hide this scoreboard from the response using a query-string (example: `?scoreboard=false`, **not required**) parameter as documented in the **parameters table**. Only group owners can retrieve this information, but if you are a student, you can see the scoreboard **only if the forum activity has ended**.

### Endpoint

**URL**: `/api/forums/{forumId}`

**Method**: `GET`

### Headers

| Key             | Value              |
| --------------- | ------------------ |
| `Authorization` | `Bearer ${TOKEN}`  |

### Parameters

| Key       | Category      | JS Type       | Java Type | Value                    |
| --------- | ------------- | ------------- | --------- | ------------------------ |
| `forumId` | Path variable | string/number | long      | The forum's primary key. |
| `scoreboard` | Query | string/boolean | boolean | Whether or not you want to include the scoreboard in the response body as an array of forum members with score and role information. |

### Request flow

**Response (Forum Resource)**:

```json
{
    "id": 6,
    "groupId": 1,
    "title": "What's the square root of 25",
    "description": "Calculate the answer and reply with the number",
    "content": "You can use a calculator or any tool you wish",
    "published": true,
    "created": "2019-06-10T00:44:44.767+0000",
    "settings": {
        "startDate": "2019-06-11T07:52:40.793+0000",
        "endDate": "2019-08-15T05:35:37.659+0000",
        "warriorPoints": 20,
        "healerPoints": 5,
        "warlockPoints": 10,
        "validResponsePoints": 10
    },
    "scoreboard": [
        {
            "groupMembershipId": 1,
            "firstName": "Alumno",
            "lastName": "McAlumnado",
            "photo": "alumno.jpg",
            "warrior": false,
            "healer": false,
            "warlock": false,
            "score": 0
        }
    ]
}
```

# POST Requests

## Create a Forum activity

### Endpoint

**URL**: `/api/groups/{groupId}/forums`

**Method**: `POST`

### Headers

| Key             | Value              |
| --------------- | ------------------ |
| `Authorization` | `Bearer ${TOKEN}`  |
| `Content-Type`  | `application/json` |

### Parameters

| Key                   | Category      | JS Type       | Java Type | Value                                                        |
| --------------------- | ------------- | ------------- | --------- | ------------------------------------------------------------ |
| `groupId`             | Path variable | string/number | long      | Primary key of the group where the forum activity will be inserted. This group must belong to you. |
| `title`               | JSON          | string        | String    | The title of the forum activity, must not have a length greater than 200 characters and must also be unique (group-wise). |
| `description`         | JSON          | string        | String    | A brief description of the forum activity's goal.            |
| `content`             | JSON          | string        | String    | The displayed forum content which fully instructs the students what they have to answer or debate about. Supports *Markdown* syntax and no *HTML*. |
| `published`             | JSON          | boolean       | boolean   | Instructors can set the activity to published (**set to `false` in case it's not provided**) so that students can start commenting on it. Or it can be left unpublished; students can't view or comment on it while it's unpublished. |
| `endDate`             | JSON          | Date          | Date      | When the activity stops and no replies are allowed anymore. Score assignment and public role reveal will happen when the instructor officially finishes the activity through another endpoint (refer to [this](#)). |
| `warriorPoints`       | JSON          | number        | int       | Extra points assigned to the first responder role.           |
| `healerPoints`        | JSON          | number        | int       | Extra points assigned to the chatty ones.                    |
| `warlockPoints`     | JSON          | number        | int       | Points subtracted to all members when someone doesn't reply at all. |
| `validResponsePoints` | JSON          | number        | int       | Extra points when the instructor approves your response to a forum or comment as valid. These points are only assigned once per forum membership. |

### Request flow

**Body example (Group as JSON)**:

```json
{
    "title": "Random Forum",
    "description": "This forum activity is visible!!",
    "content": "And this forum belongs to a private group, so, in order to participate, you have to be a member of the group.",
    "published": true,
    "endDate": "2019-08-15T05:35:37.659Z",
    "warriorPoints": 10,
    "healerPoints": 10,
    "warlockPoints": 5,
    "validResponsePoints": 20
}
```

**Response (Created Group as JSON)**:

```json
{
    "id": 2,
    "title": "Random Forum",
    "description": "This forum activity is visible!!",
    "content": "And this forum belongs to a private group, so, in order to participate, you have to be a member of the group.",
    "published": true,
    "created": "2019-06-01T06:29:15.000+0000",
    "settings": {
        "startDate": null,
        "endDate": "2019-08-15T05:35:38.000+0000",
        "warriorPoints": 10,
        "healerPoints": 10,
        "warlockPoints": 5,
        "validResponsePoints": 20
    },
    "group": {
        "id": 1,
        "title": "This is a private group",
        "description": "Only a select few can join.",
        "image": "private.jpg",
        "publicGroup": false
    }
}
```

# PUT Requests

## Publish a drafted Forum

### Endpoint

**URL**: `/api/forums/{forumId}/publish`

### Headers

| Key             | Value              |
| --------------- | ------------------ |
| `Authorization` | `Bearer ${TOKEN}`  |

### Parameters

| Key                   | Category      | JS Type       | Java Type | Value                                                        |
| --------------------- | ------------- | ------------- | --------- | ------------------------------------------------------------ |
| `forumId`             | Path variable | string/number | long      | Primary key of the forum draft that you wish to publish. |

### Request Flow

Once the response is received by the server, it performs the following validations:

- The forum should be in a state of "draft", meaning, the `published` property is set to `false`.
- The requesting user is the owner of the group.
- The request's current date and time should be less than the date and time set in the `endDate` property.
- The forum's corresponding group should have at least 1 member.

Once the validations pass, roles are assigned and notifications are sent, yielding the following response:

```json
{
    "id": 29,
    "groupId": 2,
    "title": "Math 101",
    "description": "Test forum",
    "content": "<p>test forum</p>\n<p>&nbsp;</p>\n<p><strong>test forum</strong></p>",
    "published": true,
    "created": "2019-06-18T17:30:38.989+0000",
    "settings": {
        "startDate": "2019-06-19T03:44:47.999+0000",
        "endDate": "2019-06-30T13:24:00.000+0000",
        "warriorPoints": 20,
        "healerPoints": 10,
        "warlockPoints": 5,
        "validResponsePoints": 10
    },
    "scoreboard": [
        {
            "groupMembershipId": 11,
            "firstName": "Bill",
            "lastName": "Perez",
            "photo": "https://www.signmyemails.com/images/avatar.png",
            "warrior": false,
            "healer": false,
            "warlock": false,
            "score": 0
        }
    ]
}
```

# DELETE Requests

## Remove a Forum activity

### Endpoint

**URL**: `/api/forums/{forumId}`

**Method**: `DELETE`

### Headers

| Key             | Value              |
| --------------- | ------------------ |
| `Authorization` | `Bearer ${TOKEN}`  |

### Parameters

| Key       | Category      | JS Type       | Java Type | Value                                                        |
| --------- | ------------- | ------------- | --------- | ------------------------------------------------------------ |
| `forumId` | Path variable | string/number | long      | The forum's primary key. You must be the owner of this forum's group if you want to remove it. |

### Request flow

This method does not respond with any content but you will know the deletion was successful if your **response status** was `200`.