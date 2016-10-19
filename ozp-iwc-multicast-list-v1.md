## Summary
Info | Data
--------|------
**Content Type** | [application/vnd.ozp-iwc-multicast-list-v1+json](https://github.com/ozoneplatform/ozp-data-schemas/blob/master/schema/vnd.ozp-iwc-multicast-list-v1%2Bjson.json)

## Description
A list of mulicast groups on the IWC.

## Fields
Field        | Content  |  Value   | Description
-------------|:--------:|:--------:|-------------------------
{root}        |  [string]  |required|  A list of [[ozp-iwc-multicast-address-v1]]  resources that make up the IWC's mulicast groups.


## Sample
```
[
  "/multicast/$bus.multicast",
  "/multicast/names.api.election",
  "/multicast/names.api",
  "/multicast/data.api.election",
  "/multicast/data.api",
  "/multicast/intents.api.election",
  "/multicast/intents.api",
  "/multicast/system.api.election",
  "/multicast/system.api"
]
```