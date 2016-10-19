## Summary
Info | Data
--------|------
**Content Type** | [application/vnd.ozp-iwc-intent-handler-v1+json](https://github.com/ozoneplatform/ozp-data-schemas/blob/master/schema/vnd.ozp-iwc-intent-handler-v1%2Bjson.json)
**Subtype Of** | [[ozp-iwc-intent-definition-v1]]

## Description
Information about a specific handler for an intent.  Includes the type, action, and list of handlers, as well as an optional icon and label to display the action.

## Fields
The intents handler adds the following fields to the intents definition:

Field        | Content  |  Value   | Description
-------------|:--------:|:--------:|-------------------------
invokeIntent | TransportPacket | required | A packet template used to handle an intent invocation.

## Sample
    {
      type: "text/plain",
      action: "view",
      icon: "http://example.com/view-text-plain.png",
      label: "View Plain Text",
      invokeIntent: {
         dst: "system.api",
         resource: "/application/123-412",
         action: "launch"
     }
    }