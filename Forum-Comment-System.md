Forum activities have a special gamification mechanic when it comes to the comment and reply system. Students are incentivised to **participate** with comments and replies while instructors are tasked with handling approval of valid responses for the achievement of points which make the forum **leaderboard** a competitive and feedback-intensive affair.

This comment system is based on a **thread/reply** structure where the top level comments on a forum are considered "parents" of other comments labelled as "feedback" which are just a nice name for a child comment (a reply if you must). These child comments are similar in structure but can be authored by both the instructor and the student alike (not at the same time).

The top-level comments (called "**answers**") symbolize a student's participation in the said forum and they can only be seen by the instructor all the time. Unless the student's own comment gets approved by the instructor, students can't see their peers' comments and replies. **Rejection** of comments counts towards a percentage reduction in points by the time the instructor **finishes** the activity and points are automatically assigned to each forum member (documented later on on the rejection endpoint description). Answers can only be made by a **student** and they're related to each other as a one-to-one mapping, this means that students can't make more than one comment in a forum, they have to **edit** the one that they made.

Replies to comments (or "**feedback**") can be made by the student in order to get extra points (including a point gain with the "healer" role) or by **instructors** to provide feedback to comments or replies. All of these interactions are **notified** to the corresponding party.

# Table of Contents

- [GET Requests](#get-requests)
  * [x] [Comments with replies for a particular forum](#comments-with-replies-for-a-particular-forum)
- [POST Requests](#post-requests)
  * [x] [Answer a forum with a comment](#answer-a-forum-with-a-comment)
  * [ ] [Reply to a comment as feedback](#reply-to-a-comment-as-feedback)
- [PUT Requests](#put-requests)
  * [ ] [Modify answers](#modify-answers)
  * [ ] [Modify feedback](#modify-feedback)
  * [ ] [Approve answers or feedback](#approve-answers-or-feedback)
  * [ ] [Reject answers](#deny-answers-or-feedback)
- [DELETE Requests](#delete-requests)
  * [ ] [Remove an answer](#remove-an-answer)
  * [ ] [Remove feedback](#remove-feedback)

# GET Requests

## Comments with replies for a particular forum

Each individual forum has a set of top-level comments ("answers") made by students (one per student) that represent direct participation that counts toward certain role mechanics using instructor **approval**. This endpoint is responsible for retrieving a list of answers with their own replies. Only instructors and students with an approved answer can retrieve this list in its full state. If a student with no approved answer requests this list, only their (or none) own answer with a **pending** approval will be shown.

### Endpoint

**URL**: `/api/forums/{forumId}/answers`

**Method**: `GET`

### Headers

| Key             | Value              |
| --------------- | ------------------ |
| `Authorization` | `Bearer ${TOKEN}`  |

### Paramters

| Key       | Category      | JS Type       | Java Type | Value                    |
| --------- | ------------- | ------------- | --------- | ------------------------ |
| `forumId` | Path variable | string/number | long      | The primary key of the forum whose answers you want to retrieve. |

### Request flow

**Response (Answer Resource List):**

```json
[
    {
        "id": 1,
        "content": "This is the first comment made by a student!",
        "approved": true,
        "studentDetails": {
            "userId": "5m0P821U2k7UwmwGwHI5dN27krgsxx",
            "firstName": "Alumno",
            "lastName": "McAlumnado",
            "email": "alumno@escuela.com",
            "photo": "alumno.jpg"
        },
        "created": "2019-06-19T05:30:57.733+0000",
        "updated": "2019-06-19T05:30:57.733+0000",
        "message": null,
        "replies": [
            {
                "id": 2,
                "parentId": 1,
                "content": "This is a direct reply to the first comment",
                "approved": false,
                "studentDetails": {
                    "userId": "1z9P123U2k7vpGwGwHI5dd21krhU5K",
                    "firstName": "Daniela",
                    "lastName": "McDaniels",
                    "email": "alumna@escuela.com",
                    "photo": "daniela.jpg"
                },
                "instructorDetails": null,
                "created": "2019-06-19T05:35:12.733+0000",
                "updated": "2019-06-19T05:35:12.733+0000"
            }
        ]
    }
]
```

The JSON entity includes replies with two properties: `instructorDetails` and `studentDetails` and one of these can be **`null`** (but **not both** at the same time). When there are instructor details, the **feedback** was provided by the instructor either as a comment for rejection or approval; or just as a separate comment on an answer/feedback. Replies to replies are not supported, instead, they are **emulated** with a `@username` text at the beginning of the content.

# POST Requests

## Answer a forum with a comment

Students can make comments (**answer**) to forums, and it can only be one. If the student wishes to create a new comment, they have to modify the existing one (only if it's pending approval). All the student has to do is send the HTML (as a string) to the server and some validations will be performed in place.

### Endpoint

**URL**: `/api/forums/{forumId}/answers`

**Method**: `POST`

### Headers

| Key             | Value              |
| --------------- | ------------------ |
| `Authorization` | `Bearer ${TOKEN}`  |

### Paramters

| Key       | Category      | JS Type       | Java Type | Value                    |
| --------- | ------------- | ------------- | --------- | ------------------------ |
| `forumId` | Path variable | string/number | long      | The primary key of the forum that will receive your answer. |
| `content`               | JSON          | string        | String    | The answer's content as an HTML literal string that will be rendered in the frontend application. |

### Request flow

A student sends the HTML content of the comment (it will not be sanitized in the frontend in case it has scripts) and the server performs the following validation:

- An answer made by the student must not already exist in the forum.
- The requesting user must not be an instructor.
- The requesting user must be a member of the forum (not just the group).

**Request (JSON with content as HTML string)**:

```json
{
    "content": "This is the first comment made by a student!"
}
```

**Response (Answer entity)**:

```json
{
    "id": 1,
    "content": "This is the first comment made by a student!",
    "approved": null,
    "studentDetails": {
        "userId": "5m0P821U2k7UwmwGwHI5dN27krgsxx",
        "firstName": "Alumno",
        "lastName": "McAlumnado",
        "email": "alumno@escuela.com",
        "photo": "alumno.jpg"
    },
    "created": "2019-06-19T05:30:57.733+0000",
    "updated": "2019-06-19T05:30:57.733+0000",
    "message": "Your answer has been saved successfully",
    "replies": []
}
```

As you can observe, the `approved` property is set to null on the creation of the answer and it represents the "**not reviewed** yet" which means that the instructor hasn't either approved nor rejected the answer.