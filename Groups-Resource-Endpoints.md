Groups are the representation of a study group in which students can become members and participate in a leaderboard comprised of several educative applications such as forums and flashcards. These groups are created and thus owned by only one user; making this user an "Instructor" in these groups. Users that join the group are now "Students" and they have a tracking record of points and badges. By the previous definitions, we can infer that group owners can't be inserted in the Subscriptions (the many-to-many extra model that keeps track of the student state and private invite status) entity because the app's requirements dictate that owners can't be students of the same group and vice-versa.

# Table of Contents

- [GET Requests](#get-requests)
  * [x] [Get all groups](#get-all-groups)
  * [x] [Get just one group](#get-just-one-group)
  * [x] [Get instructors' owned groups](#get-instructors-owned-groups)
  * [x] [Get students' subscribed groups](#get-students-subscribed-groups)
  * [x] [Get the students list of a particular group](#get-the-students-list-of-a-particular-group)
- [POST Requests](#post-requests)
  * [x] [Create a group](#create-a-group)
  * [ ] [Join a study group](#join-a-study-group)
    * [ ] [Join a public group](#)
    * [ ] [Student requests to join a private group](#scenario-1-a-student-joins-a-public-group)
    * [ ] [Instructor invites a student into a group](#)

# GET Requests

## Get all groups

Gets a list of all the public and private groups in the database. This is also used and potentially paginated for search and filtering capabilities.

**Endpoint**: `/groups`

**Parameters**:

> **TODO**: Determine search filter parameters

**Response Example**:

```json
[
  {
    "id": 1,
    "title": "Japanese Club",
    "description": "We are a group of dedicated Japanese learners who aim to master this beautiful language and Japanese culture as well",
    "image": "https://res.cloudinary.com/blackbriar/image/upload/japclub.jpg",
    "owner": {
      "userId": "qv3mwfSwyUNgucugM3X147r2rTICxp",
      "firstName": "Midori",
      "lastName": "Fukusawa",
      "email": "tanuki@yahoo.co.jp",
      "photo": "https://res.cloudinary.com/blackbriar/image/upload/midorif.jpg"
    },
    "publicGroup": true
  }
]
```

## Get just one group

Finds and retrieves a particular group entity given a database id.

**Endpoint**: `/groups/{id}`

**Response Example**:

```json
{
  "id": 2,
  "title": "User Interface and User Experience",
  "description": "Group created for my UI/UX classroom. We will debate and learn concepts.",
  "image": "https://res.cloudinary.com/blackbriar/image/upload/uiux1.jpg",
  "owner": {
    "firstName": "Gloria",
    "lastName": "Amador",
    "email": "gloria.leticia@tectijuana.edu.mx",
    "userId": "5K1YmouVp1JTeZxxfWzoZTYEJX6YqY",
    "photo": "https://res.cloudinary.com/blackbriar/image/upload/glorialeti.jpg"
  },
  "publicGroup": false
}
```

## Get instructors' owned groups

Gets a list of groups for a particular user when this user happens to be an instructor and owner of said groups.

**Endpoint**: `/users/{userId}/groups/owned`

**Response Example**:

```json
[
  {
    "id": 3,
    "title": "The Game of Thrones Liar",
    "description": "For dedicated fans only; prove that you are worthy of the Iron Throne!",
    "image": "https://res.cloudinary.com/blackbriar/image/upload/ironthrone.jpg",
    "publicGroup": false
  }
]
```

## Get students' subscribed groups

Gets a list of groups for a particular user when this user happens to be a student and this student is a member (even if the group is private and the instructor hasn't accepted the request to join, or the student hasn't accepted the invitation) of these groups. It only carries one extra field that comes from the *Many-To-Many* intermediary entity (`Membership`); this field tells you if the student's membership status is **Accepted/Active** or pending approval from the instructor or the invited student.

**Endpoint**: `/users/{userId}/groups/subscribed`

**Response Example**:

```json
[
  {
    "id": 10,
    "title": "Android and Flutter",
    "description": "Let's learn mobile application development together.",
    "image": "https://res.cloudinary.com/blackbriar/image/upload/android.jpg",
    "owner": {
      "firstName": "Ray Brunette",
      "lastName": "Parra Gálviz",
      "email": "ray.parra@tectijuana.edu.mx",
      "userId": "9K1YmouVp1JTeZxxfWzoZXYEJX6YqF",
      "photo": "https://res.cloudinary.com/blackbriar/image/upload/parrag.jpg"
    },
    "publicGroup": false,
    "active": true
  }
]
```

## Get the students list of a particular group

Fetches a list of users (students) who have joined the group or have a pending request/approval (membership status `active` set as `false`) including membership details but omitting the group details.

**Endpoint**: `/groups/{groupId}/students`

**Response Example**:

```json
[
  {
    "firstName": "Luis",
    "lastName": "López",
    "email": "luishendrix92@gmail.com",
    "userId": "AK1YmouZp1JTeBxxfWzoZTLEJX6Yq3",
    "photo": "https://res.cloudinary.com/blackbriar/image/upload/luis.jpg",
    "membership": {
      "active": true
    }
  }
]
```

# Post Requests

## Create a group

Any user currently authenticated in the platform has the right to own a group that they create. In order to do so, you need to pass the public `userId` to the endpoint's path variable and provide the group details. Users can create as many groups as they wish, there is no limit at the moment, and in order to query for the created groups, refer back to [this method](#get-instructors-owned-groups).

> **TODO**: Remove or update the `image` field from the request payload data to facilitate the implementation of a file uploading mechanism and integrate it with the Cloudinary API library.

**Endpoint**: `/users/{userId}/groups/owned`

**Headers (Besides `Authorization`)**:

- **`Content-Type`**: `application/json`

**Payload Data (Group Details)**:

```json
{
  "title": "My first group",
  "description": "I am new to this platform so I'm just testing the waters...",
  "image": "https://los40es00.epimg.net/los40/imagenes/los40classic/2018/03/foto-test.png",
  "publicGroup": false
}
```

**Response (Newly Created Group)**:

```json
{
  "id": 8,
  "title": "My first group",
  "description": "I am new to this platform so I'm just testing the waters...",
  "image": "https://los40es00.epimg.net/los40/imagenes/los40classic/2018/03/foto-test.png",
  "publicGroup": false
}
```

## Join a study group

Any user (except the group owner) can join any group but the mechanics of how this subscription takes place depends on whether the aforementioned group is public or private. In the case of public groups, a simple post request to this endpoint will allow you to view the group's details and participate in its activities. When it comes to private groups, the instructor has to approve your request to join, or you have to be invited by the said instructor.

**Headers (Besides `Authorization`)**:

- **`Content-Type`**: `application/json`

### Scenario 1: A student joins a public group

When a student (not group ower) sends the POST request to this endpoint (or clicks the "Join Group" button on the official app), the `invitation` and `active` entity properties are set as `false` and `true` respectively by the server.

When a membership with the same member and group already exists in the database, it can mean that there's already an invitation sent by the group owner that the student has not accepted; it can also mean that you have already joined the group regardless of whether you were invited or not.

If the membership exists in the form of an invitation, the existing membership will change its property `active` to `true`. If the student already joined (has its `active` property set to `true`), an error message will be returned.

**Endpoint**: `/memberships`

**Payload Data**:

```json
{
  "groupId": 3
}
```

**JSON Response (Membership):

```json
{
  "id": 1,
  "memberId": "AK1YmouZp1JTeBxxfWzoZTLEJX6Yq3",
  "groupName": "The Game of Thrones Liar",
  "statusMessage": "You have successfully joined."
}
```

### Scenario 2: A student attempts to join a private group

A student sends a request to join a private group either via direct POST request or the "Join Group" button inside the app. If no pending instructor approval or active membership is present, a notification (approval request) will be sent to the group owner and the membership properties `invitation` and `active` properties will be set to `false` and `false` respectively by the server. In the case of an existing invitation by the group owner, the student will successfully join and the response will have its `statusMessage` set to `"Invitation accepted, welcome to the group!."` instead of `"Awaiting approval by the group's instructor."` otherwise.

**Payload Data**:

```json
{
  "userId": "AK1YmouZp1JTeBxxfWzoZTLEJX6Yq3",
  "groupId: 8
}
```

**JSON Response (Membership):

```json
{
  "id": 2,
  "memberId": "AK1YmouZp1JTeBxxfWzoZTLEJX6Yq3",
  "groupName": "My first group",
  "statusMessage": "Awaiting approval by the group's instructor."
}
```

### Scenario 3: An instructor invites a student to join

Invitations can be sent even when the group is public. When an instructor invites a student, a message will be sent to the student asking them to join and the properties `invitation` and `active` will be set to `true` and `false` respectively by the server. Once the student accepts the invitation, the property `active` will change to `true`.

**Payload Data**:

```json
{
  "userId": "AK1YmouZp1JTeBxxfWzoZTLEJX6Yq3",
  "groupId": 7
}
```

**JSON Response (Membership)**:

```json
{
  "id": 3,
  "member": {
  },
  "group": {
  },
  "statusMessage": "Awaiting the student's invitation response.",
  "invitation": true,
  "active": false
}
```