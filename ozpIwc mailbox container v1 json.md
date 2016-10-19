## Summary
Info | Data
--------|------
**Content Type** | application/ozpIwc-mailbox-container-v1+json

## Description
Contains information that a widget instance needs in order to talk to the container that it is being rendered in.
[Common API Conventions](https://github.com/ozoneplatform/ozp-iwc/wiki/APICommonConventions).

## Fields

Field        | Content  |  Value   | Description
-------------|:--------:|:--------:|-------------------------
containerAddress | string | required | The IWC address of the container.
widgetResource   | object | required | A packet fragment containing the location of the [widget instance data](https://github.com/ozoneplatform/ozp-iwc/wiki/ozpIwc-widget-instance-v1-json).

## Sample
```
{
    containerAddress: "12345.abcedf",
    widgetResource: {
        dst: “data.api”,
        resource: widgetResource;
    }
}
```
      