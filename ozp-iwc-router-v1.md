## Summary
Info | Data
--------|------
**Content Type** | [application/vnd.ozp-iwc-router-v1+json](https://github.com/ozoneplatform/ozp-data-schemas/blob/master/schema/vnd.ozp-iwc-router-v1%2Bjson.json)

## Description
Registration information of a router on the IWC bus.

## Fields
Field        | Content  |  Value   | Description
-------------|:--------:|:--------:|-------------------------
address        |  string  |required|  The IWC assigned address of the router.
participants        |  number  |required|  The number of participants using the router.

## Sample
```
{
  "address": "5895ab0c",
  "participants": 15
}
```