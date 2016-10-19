## Summary
Info | Data
--------|------
**Content Type** | application/ozpIwc-network-object-v1+json
**Parent Type** | [[ozpIwc-base-object-v1+json]]

## Description
Information about any addressable network object on the IWC bus.

## Fields
Field        | Content  |  Value   | Description
-------------|:--------:|:--------:|-------------------------
address       | string  | required | The primary address of this network object.
links.metrics |  URI    | optional | A link to metrics about this network object.
links.instanceOf | URI  | optional | A link to the application or service that this object is an instance of.

## Sample
    {
      address: "names.api",
      links: {
        self: "names.api/api/names.api",
        metrics: "names.api/api/names.api/metrics",
        instanceOf: "system.api/services/names.api"
      }
    }