## Summary
Info | Data
--------|------
**Content Type** | [application/vnd.ozp-iwc-intent-definition v1+json](https://github.com/ozoneplatform/ozp-data-schemas/blob/master/schema/vnd.ozp-iwc-intent-definition-v1%2Bjson.json)

## Description
Information about an invokable intent.  Includes the type, action, and list of handlers, as well as an optional icon and label to display the action.

## Fields
The intents handler adds the following fields to the intents definition:

Field        | Content  |  Value   | Description
-------------|:--------:|:--------:|-------------------------
type         |   string | required | Content type of the intent
action       |   string | required | The action of the intent
handlers     |  [url]   | required | List of handlers for this intent
icon         |   string | optional | A suggested icon for displaying the intent.
label        |   string | optional | A suggested label for menus and icon tooltips.

## Sample
    {
      type: "text/plain",
      action: "view",
      icon: "http://example.com/view-text-plain.png",
      label: "View Plain Text",
      handlers: [
        "intents.api/text/plain/view/1234",
        "intents.api/text/plain/view/4321"
      ]
    }
  
      