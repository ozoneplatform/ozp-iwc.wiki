## Summary
Info | Data
--------|------
**Content Type** | [application/vnd.ozp-iwc-address-v1+json](https://github.com/ozoneplatform/ozp-data-schemas/blob/master/schema/vnd.ozp-iwc-address-v1%2Bjson.json)

## Description
Registration information of a participant using the IWC bus.

## Fields
Field        | Content  |  Value   | Description
-------------|:--------:|:--------:|-------------------------
name        |  string  |required|  The name of the participant.
type        |  string  |required|  The type of the participant.
origin        |  string  |required|  The domain of the participant.
address        |  string  |required|  The IWC assigned address of the participant.

## Sample
```
{
  "name": "http://ozoneplatform.github.io",
  "type": "postMessageProxy",
  "origin": "http://ozoneplatform.github.io",
  "address": "23843e00.dd1c86e2"
}
```