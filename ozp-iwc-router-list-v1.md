## Summary
Info | Data
--------|------
**Content Type** | [application/vnd.ozp-iwc-router-list-v1+json](https://github.com/ozoneplatform/ozp-data-schemas/blob/master/schema/vnd.ozp-iwc-router-list-v1%2Bjson.json)

## Description
A list of routers that connect the browsing contexts of the IWC bus.

## Fields
Field        | Content  |  Value   | Description
-------------|:--------:|:--------:|-------------------------
{root}        |  [string]  |required|  A list of [[ozp-iwc-router-v1]]  resources that make up the IWC's APIs.


## Sample
```
[
  "/router/dd1c86e2",
  "/router/83d6c4ba"
]
```