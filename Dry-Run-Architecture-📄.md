Non-relational DB (MongoDB) v/s Relational (SQL).
Here we are basically trying to figure out relying on MongoDB is a good decision or not?
We will compare MongoDB, Mysql, Postgresql.

Our MongoDB Architecture.

## User Model

```
{
    "_id": {
        "$oid": "5e6c19307dfa310017bd0344"
    },
    "username": null,
    "firstName": null,
    "lastName": null,
    "profileAvatar": null,
    "oAuth" :{
     "linkedIn": {
        "profileUrl": null,
        "accessToken": null
     },
     "google": {
        "profileUrl": null,
        "accessToken": null
     },
    },
    "socialProfiles" :{
     "linkedIn": null,
     "google": null,
     "facebook": null,
     "github": null,
     "twitter": null,
     "website": null,
     "blogs": null,
     "researchGate": null,
    },
    "location": {
      "country": null,
      "city": null,
      "province": null,
    },
    "followers" : [
     {"username" : "john"}, 
     {"username" : "max"}, 
     ....
    ],
    "following" : [
     {"username" : "john"}, 
     {"username" : "max"}, 
     ....
    ],
    "about": null,
    "shortHeadline": null,
    "recommendations": [],
    "researchFields": [],
    "experience": [],
    "publications": [],
    "education": [{
     "school": null,
     "degree": null,
     "fieldOfStudy": null,
     "startYear": null,
     "endYear": null,
     "grade": null,
     "description": null,
     "media": null,
    }, ...],
    "verifyToken": null,
    "isUserVerified": 0,
    "admin": false,
    "resetPasswordToken": null,
    "resetPasswordExpiration": null,
    "email": "a@m.com",
    "password": "****",
    "userType": "student",

    "__v": 0
}
```


## Student Model

```
{
    "_id": {
        "$oid": "5e6c19307dfa310017bd0345"
    },
    "resume"; null,
    "savedOpportunity": [{ id: 1 }, { id: 2 }],
    "__v": 0
}
```

## Professor Model
```
{
    "_id": {
        "$oid": "5e98bc27e02bff55714de80f"
    },
    "email": "divyanshu.r@outlook.com",
    "__v": 0
}
```

## Opportunity Model

```
{
    "_id": {
        "$oid": "5e9756773df8df0017c34ba3"
    },
    "applicants" : [
     {"username" : "john", "status" : "accepted"},
     {"username" : "paul", "status" : "pending"}
    ],
    offeredBy: { type: String, required: true },
    details: { type: String, required: true },
    documentsRequired: { type: String, required: true }
    "__v": 0
}

```

## Post Model

```
{
    "_id": {
        "$oid": "5e9756773df8df0017c34ba3"
    },
    likes: [{ type: ObjectId, ref: "User" }],
    "__v": 0
}

```


## Resources:
https://stackoverflow.com/questions/2839725/schema-design-for-a-social-network
https://www.mongodb.com/blog/post/6-rules-of-thumb-for-mongodb-schema-design-part-1
