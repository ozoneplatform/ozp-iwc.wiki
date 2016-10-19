## Summary
Info | Data
--------|------
**Content Type** | [application/vnd.ozp-iwc-api-v1+json](https://github.com/ozoneplatform/ozp-data-schemas/blob/master/schema/vnd.ozp-iwc-api-v1%2Bjson.json)

## Description
A collection of actions an api can handle.

## Fields
Field        | Content  |  Value   | Description
-------------|:--------:|:--------:|-------------------------
actions        |  [string]  |required|  A list of actions that can be called against the given api
## Sample
    {
      actions: [
          "get",
          "set",
          "delete",
          "watch",
          "unwatch"          
      ]
    }