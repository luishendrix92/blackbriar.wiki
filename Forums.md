One of the tools a study group has, is a lightweight gamified forum activity where the activity is just one question or debate topic which group members are invited to participate and comment on. A forum topic only belongs to a particular group and has incentive mechanics such as extra points and roles for different acts (participating more then the rest, being the first responder, even for not participating at all!).

Forums have a plethora of validations on the backend and many errors can be thrown back to the endpoint callers if they try to send erroneous data or perform destructive requests on resources that are not owned by them.

# Table of Contents

- [GET Requests](#get-requests)
  * [x] [List forums that belong to a group](#list-forums-that-belong-to-a-group)
  * [x] [Forum details](#forum-details)
- [POST Requests](#post-requests)
  * [x] [Create a forum activity](#create-a-forum-activity)
- [DELETE Requests](#delete-requests)
  * [x] [Remove a forum activity](#remove-a-forum-activity)

# GET Requests

## List Forums that belong to a Group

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
        "id": 2,
        "title": "Random Forum",
        "description": "This forum activity is visible!!",
        "content": "And this forum belongs to a private group, so, in order to participate, you have to be a member of the group.",
        "published": true,
        "created": "2019-06-01T06:29:15.000+0000",
        "settings": {
            "startDate": "2019-07-21T09:22:43.000+0000",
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
]
```

## Forum details

### Endpoint

**URL**: `/api/forums/{forumId}`

**Method**: `GET`

### Headers

| Key             | Value              |
| --------------- | ------------------ |
| `Authorization` | `Bearer ${TOKEN}`  |

### Paramters

| Key       | Category      | JS Type       | Java Type | Value                    |
| --------- | ------------- | ------------- | --------- | ------------------------ |
| `forumId` | Path variable | string/number | long      | The forum's primary key. |

### Request flow

**Response (Forum Resource)**:

```json
{
    "id": 2,
    "title": "Random Forum",
    "description": "This forum activity is visible!!",
    "content": "And this forum belongs to a private group, so, in order to participate, you have to be a member of the group.",
    "published": true,
    "created": "2019-06-01T06:29:15.000+0000",
    "settings": {
        "startDate": "2019-07-21T09:22:43.000+0000",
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
| `validResponsePoints` | JSON          | number        | int       | Extra points when the instructors accepts your response to a forum or comment as valid. These points are only assigned once per forum membership. |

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

# DELETE Requests

## Remove a Forum activity

### Endpoint

**URL**: `/api/forums/{forumId}`

**Method**: `DELETE`

### Headers

| Key             | Value              |
| --------------- | ------------------ |
| `Authorization` | `Bearer ${TOKEN}`  |

### Paramters

| Key       | Category      | JS Type       | Java Type | Value                                                        |
| --------- | ------------- | ------------- | --------- | ------------------------------------------------------------ |
| `forumId` | Path variable | string/number | long      | The forum's primary key. You must be the owner of this forum's group if you want to remove it. |

### Request flow

This method does not respond with any content but you will know the deletion was successful if your **response status** was `200`.