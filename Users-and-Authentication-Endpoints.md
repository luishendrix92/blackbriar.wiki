<<Provisional Description>>

# GET Requests

## Get a user's profile

Gets the profile information for a particular public `userId`. This can be used to populate a navbar or a quick profile view and, if available, make conditional rendering of certain components or HTML elements.

**Endpoint**: `/users/{userId}`

**Response Example**:

```json
{
  "firstName": "Luis",
  "lastName": "López",
  "email": "luishendrix92@gmail.com",
  "userId": "AK1YmouZp1JTeBxxfWzoZTLEJX6Yq3",
  "photo": "https://res.cloudinary.com/blackbriar/image/upload/luis.jpg",
  "student": true
}
```

# Post Requests