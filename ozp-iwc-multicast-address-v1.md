## Summary
Info | Data
--------|------
**Content Type** | [application/vnd.ozp-iwc-multicast-address-v1+json](https://github.com/ozoneplatform/ozp-data-schemas/blob/master/schema/vnd.ozp-iwc-multicast-address-v1%2Bjson.json)

## Description
Container of addresses participating in a multicast group using the IWC bus.

## Fields
Field        | Content  |  Value   | Description
-------------|:--------:|:--------:|-------------------------
name        |  string  |required|  The name of the multicast group.
type        |  string  |required|  The type of the multicast group.
members        |  [string]  |required|  The IWC addresses of all the participants in the group.

## Sample
```
{
  "name": "system.api",
  "type": "",
  "members": [
    "9771ae89.ac5827d4"
  ]
}
```