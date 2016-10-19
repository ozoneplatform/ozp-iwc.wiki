## Summary
Info | Data
--------|------
**Content Type** | [application/vnd.ozp-iwc-api-list-v1+json](https://github.com/ozoneplatform/ozp-data-schemas/blob/master/schema/vnd.ozp-iwc-api-list-v1%2Bjson.json)

## Description
A list of available APIs.

## Fields
Field        | Content  |  Value   | Description
-------------|:--------:|:--------:|-------------------------
{root}        |  [string]  |required|  A list of [[ozp-iwc-api-v1]]  resources that make up the IWC's APIs.


## Sample
```
  [
  "/api/data.api",
  "/api/intents.api",
  "/api/names.api",
  "/api/system.api"
 ]
```