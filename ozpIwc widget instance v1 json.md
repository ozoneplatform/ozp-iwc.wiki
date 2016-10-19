## Summary
Info | Data
--------|------
**Content Type** | application/ozpIwc-widget-instance-v1+json

## Description
Describes data specific to an instance of a widget that is launched inside of a container.

## Fields
All fields are recommendations to the webtop, which may or may not display them.

Field        | Content  |  Value   | Description
-------------|:--------:|:--------:|-------------------------
url          |  url     | required | The url of the widget.  Must be updated if the widget changes it's URL.
title        |  title   | required | Displayed to the user as the title of the widget instance.
displayState |  enum    | required | Display state of the widget (e.g. minimized, maximized, normal, hidden, etc).
address      |  string  | optional | The IWC address of the widget instance.
position     |  object  | optional | Coordinates and size of the widget within the container (e.g. ordinal in tabs/accordians; x,y on a tile grid; x,y,z on a desktop-like presentation with z-order).
size         |  object  | optional | The size of the widget in CSS pixels.
flags        |  object  | optional| A list of flags representing various states for the widget that the webtop may choose to display.
header       | [object]  | optional | A list of buttons, labels, etc to place on the header ball.
instanceData | object    | optional | A scratch pad location for the instance to store data.
## Sample
```
{
    "url" : "http://example.com",
    "title" : "My Widget",
    "displayState" : "normal",
    "address" : "12345.abcdef",
    "flags" : {
        "isDirty": false,
        "needsAttention" : true
    },
    "header" : [{ 
        "type": "button",
        "actionType": "Help",
        "icon": "http://example.com/helpButton.png",
        "tooltip" : "Help",
        "onClick" : {
            "action": "click",
            "resource": "/uiEvent/helpButton/click"
        }
    }]
}  
      