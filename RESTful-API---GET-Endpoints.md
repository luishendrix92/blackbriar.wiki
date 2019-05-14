These mappings are GET requests to query for information from the different resources inside BlackBriar's API.

# Groups Entity

## Get all groups

Gets a list of all the public and private groups in the database. This is also used and potentially paginated for search and filtering capabilities.

**Endpoint**: `/groups`

**Parameters**:

- TODO: Determine search filter parameters

**Response Model**:

```json
[
  {
    "id": Number,
    "title": String,
    "description": String,
    "image": String,
    "owner": {
      "firstName": String,
      "lastName": String,
      "email": String,
      "userId": String,
      "photo" :String
    }
  }
]
```

## Get one Group entity

Finds and retrieves a particular group entity given a database id.

**Endpoint**: `/groups/{id}`

**Response Model**:

```json
{
  "id": Number,
  "title": String,
  "description": String,
  "image": String,
  "owner": {
    "firstName": String,
    "lastName": String,
    "email": String,
    "userId": String,
    "photo" :String
  }
}
```

## Get instructors' owned groups

Gets a list of groups for a particular user when this user happens to be an instructor and owner of said groups.

**Endpoint**: `/users/{userId}/groups/owned`

**Response Model**:

```json
[
  {
    "id": Number,
    "title": String,
    "description": String,
    "image": String
  }
]
```

## Get students' subscribed groups

Gets a list of groups for a particular user when this user happens to be a student and this student is subscribed to these groups through a many-to-many intermediate relationship table.

**Endpoint**: `/users/{userId}/groups/subscribed`

**Response Model**:

```json
[
  {
    "id": Number,
    "title": String,
    "description": String,
    "image": String,
    "subscriptionStatus": Boolean
  }
]
```
