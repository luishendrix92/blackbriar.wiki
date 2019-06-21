Forum activities have a special gamification mechanic when it comes to the comment and reply system. Students are incentivised to **participate** with comments and replies while instructors are tasked with handling approval of valid responses for the achievement of points which make the forum **leaderboard** a competitive and feedback-intensive affair.

This comment system is based on a **thread/reply** structure where the top level comments on a forum are considered "parents" of other comments labelled as "feedback" which are just a nice name for a child comment (a reply if you must). These child comments are similar in structure but can be authored by both the instructor and the student alike (not at the same time).

The top-level comments (called "**answers**") symbolize a student's participation in the said forum and they can only be seen by the instructor all the time. Unless the student's own comment gets approved by the instructor, students can't see their peers' comments and replies. **Rejection** of comments counts towards a percentage reduction in points by the time the instructor **finishes** the activity and points are automatically assigned to each forum member (documented later on). Answers can only be made by a **student** and they're related to each other as a one-to-one mapping, this means that students can't make more than one comment in a forum, they have to **edit** the one that they made.

Replies to comments (or "**feedback**") can be made by the student in order to get extra points (including a point gain with the "healer" role) or by **instructors** to provide feedback to comments or replies. All of these interactions are **notified** to the corresponding party.

# Table of Contents

- [GET Requests](#get-requests)
  * [x] [Comments with replies for a particular forum](#comments-with-replies-for-a-particular-forum)
- [POST Requests](#post-requests)
  * [x] [Answer a forum with a comment](#answer-a-forum-with-a-comment)
  * [x] [Reply to a comment as feedback](#reply-to-a-comment-as-feedback)
- [PUT Requests](#put-requests)
  * [ ] [Edit answers](#edit-answers)
  * [ ] [Edit feedback](#edit-feedback)
  * [x] [Review answers](#review-answers)
  * [x] [Review feedback](#review-feedback)
- [DELETE Requests](#delete-requests)
  * [x] [Remove feedback](#remove-feedback)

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

As you can observe, the `approved` property is set to null on the creation of the answer and it represents the "**not reviewed** yet" which means that the instructor hasn't either approved nor rejected the answer. Also, the `attempts` property (not shown in the response) is automatically set by the server to `1`.

## Reply to a Comment as Feedback

Instructors and students alike can reply to answers made by students (even to their own answer). This provides a feedback mechanic with a gamification element present in the form of the **healer** role which gives an instructor-defined amount of extra points to approved feedback comments.

### Endpoint

**URL**: `/api/answers/{answerId}/replies`

**Method**: `POST`

### Headers

| Key             | Value              |
| --------------- | ------------------ |
| `Authorization` | `Bearer ${TOKEN}`  |

### Paramters

| Key       | Category      | JS Type       | Java Type | Value                    |
| --------- | ------------- | ------------- | --------- | ------------------------ |
| `answerId` | Path variable | string/number | long      | The primary key of the answer that will receive your reply. |
| `content`               | JSON          | string        | String    | The comment's content as an HTML literal string that will be rendered in the frontend application. |

### Request Flow

Once the reply is sent, the following validations are performed and you'll receive a JSON entity with the newly created comment:

- Only the forum's group owner and members can reply to answers.
- If you're a forum member (student), you'll only be allowed to create replies if your forum answer is approved by the instructor.

```json
{
    "id": 6,
    "parentId": 2,
    "content": "Direct reply from instructor to answer",
    "approved": false,
    "studentDetails": null,
    "instructorDetails": {
        "userId": "EH8A1qZdVgcv19BW1EqBlbTwfBTWuM",
        "firstName": "John",
        "lastName": "Smith",
        "email": "john@smith.com",
        "photo": "smith.jpg"
    },
    "created": "2019-06-21T04:20:34.390+0000",
    "updated": "2019-06-21T04:20:34.390+0000"
}
```

Replies will automatically be set to **unapproved** by default. These entities contain an `id` reference to the answer in case you need it. Finally, in the above example, the comment was made by the forum's owner, observe the `null` value of `studentDetails` which would otherwise be a student user model if the comment was made by a forum member instead.

# PUT Requests

## Review Answers

Instructors must review answers in order for the forum to **finish** on a good note with all the extra points assigned to all participants with or without a role (depends on the role implementation). The review process can only be made when the answer's `approved` property is set to `null` or `false` since you can't **re-approve or re-reject** an answer or reject an already approved answer. You also can't set it to `null`, it's the server's job to do it when the student comments for the first time or edits their existing **unapproved/unreviewed** comment.

![Review Process](https://blackbriarfiles.s3.amazonaws.com/reviewanswerprocess.jpeg)

### Endpoint

**URL**: `/api/answers/{answerId}/review`

**Method**: `PUT`

### Headers

| Key             | Value              |
| --------------- | ------------------ |
| `Authorization` | `Bearer ${TOKEN}`  |

### Parameters

| Key       | Category      | JS Type       | Java Type | Value                    |
| --------- | ------------- | ------------- | --------- | ------------------------ |
| `answerId` | Path variable | string/number | long      | The primary key of the answer that you wish to approve or reject. |
| `approve` | Query | string/boolean | boolean | Whether you want to approve the comment or reject it (set it to `false`). If you don't specify this parameter, it will default to `true`. |

### Request flow

Once you follow the possible interactions (see the diagram) with the boolean value, you will obtain a successfully edited answer entity or the following validation errors:

- The answer must exist in the database with the given `answerId`.
- The answer must not be already approved if you want to approve it.
- The answer must not be already rejected if you want to reject it.
- You can not review an answer if you're not the owner of the forum group.
- You can't reject an already approved answer, so you must think twice before approving one.

**Example request (cURL)**:

```bash
curl -X PUT \
-H "Authorization: Bearer ${INSTRUCTOR_TOKEN}" \
https://api.blackbriar.site/api/answers/3/review?approve=false
```

**Response (Updated answer resource):**

```json
[
    {
        "id": 3,
        "content": "This is the third comment made by a student!",
        "approved": false,
        "studentDetails": {
            "userId": "5m0P821U2k7UwmwGwHI5dN27krgsxx",
            "firstName": "Daniela",
            "lastName": "McAlumna",
            "email": "alumno2@escuela.com",
            "photo": "daniela.jpg"
        },
        "created": "2019-06-19T05:30:57.733+0000",
        "updated": "2019-06-20T10:48:12.566+0000",
        "message": null,
        "replies": []
    }
]
```

## Review Feedback

This process is simpler than reviewing an answer, you can approve a newly created reply (which are automatically set to **unapproved** on creation) and rectify this decision by rejecting it. This allows you to choose who will benefit from the extra points and in case the user is a healer, bonus extra points defined by the instructor.

![Feedback diagram](https://blackbriarfiles.s3.amazonaws.com/reviewfeedback.jpeg)

### Endpoint

**URL**: `/api/feedback/{feedbackId}/review`

**Method**: `PUT`

### Headers

| Key             | Value              |
| --------------- | ------------------ |
| `Authorization` | `Bearer ${TOKEN}`  |

### Parameters

| Key       | Category      | JS Type       | Java Type | Value                    |
| --------- | ------------- | ------------- | --------- | ------------------------ |
| `feedbackId` | Path variable | string/number | long      | The primary key of the reply that you wish to approve or reject. |
| `approve` | Query | string/boolean | boolean | Whether you want to approve the reply or reject it (set it to `false`). If you don't specify this parameter, it will default to `true`. |

### Request flow

Once you follow the possible interactions (see the diagram) with the boolean value, you will obtain a successfully edited feedback entity or the following validation errors:

- The feedback comment must exist in the database with the given `feedbackId`.
- The reply must not be already approved if you want to approve it.
- The reply must not be already rejected if you want to reject it.
- You can not review a reply if you're not the owner of the forum group.
- Instructors are not allowed to review their own feedback since it's pointless.

**Example request (cURL)**:

```bash
curl -X PUT \
-H "Authorization: Bearer ${INSTRUCTOR_TOKEN}" \
https://api.blackbriar.site/api/feedback/7/review?approve=true
```

**Response (Updated answer resource):**

```json
{
    "id": 7,
    "parentId": 2,
    "content": "Direct reply from a student to another student's answer.",
    "approved": true,
    "studentDetails": {
        "userId": "EH8A1qZdVgcv19BW1EqBlbTwfBTWuM",
        "firstName": "Daniela",
        "lastName": "McAlumna",
        "email": "alumno2@escuela.com",
        "photo": "daniela.jpg"
    },
    "instructorDetails": null,
    "created": "2019-08-17T04:20:34.390+0000",
    "updated": "2019-08-18T11:58:51.160+0000"
}
```

# DELETE Requests

## Remove Feedback

There may be the case where students comment utter nonsense, make SPAM or post some rather disturbing (or NSFW) content. If your forum reaches this stage, you are given this endpoint to remove such comment.

### Endpoint

**URL**: `/api/feedback/{feedbackId}`

**Method**: `DELETE`

### Headers

| Key             | Value              |
| --------------- | ------------------ |
| `Authorization` | `Bearer ${TOKEN}`  |

### Parameters

| Key       | Category      | JS Type       | Java Type | Value                                                        |
| --------- | ------------- | ------------- | --------- | ------------------------------------------------------------ |
| `feedbackId` | Path variable | string/number | long      | The feedback's primary key. You must be the owner of this forum's group if you want to remove the reply. |

### Request flow

This method does not respond with any content but you will know the deletion was successful if your **response status** was `200`.