## Summary
Info | Data
--------|------
**Content Type** | [application/vnd.ozp-iwc-user-v1+json](https://github.com/ozoneplatform/ozp-data-schemas/blob/master/schema/vnd.ozp-iwc-user-v1%2Bjson.json)

## Description
Information about the current user.

## Fields
Field        | Content  |  Value   | Description
-------------|:--------:|:--------:|-------------------------
createdDate        |  string  |required|  When the user was created.
email        |  string  |required|  Email address of user.
highestRole        |  string  |required|  Permissions role of the user.
organizations | [string] | required| List of organizations the user is a part of.
bio | string | required | Short description of the user.
lastLogin | string | required | When the user last logged in.
username | string | required | The user's unique username.
id | number | required | the id associated with the user.
displayName | string | required | The name of the user visible in Ozone.


## Sample
```
{
  "createdDate": "2014-10-30T19:19:12.000+0000",
  "email": "testAdmin1@ozonePerfTesting.org",
  "highestRole": "ADMIN",
  "organizations": [],
  "bio": "",
  "lastLogin": "2014-11-07T22:15:09.434+0000",
  "username": "exampleUser",
  "id": 2,
  "displayName": "exampleUser",
  "_links": {
    "curies": {
      "href": "http://ozoneplatform.org/docs/rels/{rel}",
      "name": "ozp",
      "templated": true
    },
    "ozp:application-library": {
      "href": "..."
    },
    "ozp:stewardship": {
      "href": "...
    },
    "ozp:user-data": {
      "href": "..."
    },
    "self": {
      "href": "..."
    }
  },
  "contentType": "application/json"
}
```