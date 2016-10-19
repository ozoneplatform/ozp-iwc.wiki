## Summary
Info | Data
--------|------
**Content Type** | [application/vnd.ozp-iwc-system-v1+json](https://github.com/ozoneplatform/ozp-data-schemas/blob/master/schema/vnd.ozp-iwc-system-v1%2Bjson.json)

## Description
Information about the current user.

## Fields
Field        | Content  |  Value   | Description
-------------|:--------:|:--------:|-------------------------
version        |  string  |required|  The current version of OZP.
name        |  string  |required|  The name of the OZP instance.


## Sample
```
{
  "version": "1.0",
  "name": "IWC Demo Site",
  "_links": {
    "self": {
      "href": "..."
    }
  },
  "contentType": "application/json"
}
```