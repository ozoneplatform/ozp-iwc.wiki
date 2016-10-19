## Summary
Info | Data
--------|------
**Content Type** | [application/vnd.ozp-application-v1+json](https://github.com/ozoneplatform/ozp-data-schemas/blob/master/schema/vnd.ozp-application-v1%2Bjson.json)

## Description
A list of available APIs.

## Fields
Field        | Content  |  Value   | Description
-------------|:--------:|:--------:|-------------------------
name        |  [string]  |required| The name that end users will know the application by.
id        |  [string]  |required| A UUID for this application.
type        |  [string]  |required| Describes how the application will be handled by OZP.  Not presented to the user.
state      |  string  |required| The lifecycle state of the application.
description      |  string  |required| A description of the application suitable for presentation to the user.
descriptionShort        |  string  |required| A short description of the application suitable for presentation to the user.
tags        |  [string]  |required| Keyword tags to group the application by.
screenshots        |  [uri]  |optional | A list of screenshots of the application.
icons | object | required| Icons for the application.
icons.small | uri | required | A small icon.
icons.large | uri | required | A large icon.
icons.banner | uri | required | A banner icon.
icons.featureBanner | uri | required | A feature banner icon.
intents        |  [ [[ozp-iwc-intent-handler-v1]] ]  |required| A list of intent definitions this application can handle.
launchUrls       |  object |required | Launch Urls for the application
launchUrls.default| uri| | required | A default url to launch the application
launchUrls.additionalProperties | string | optional | Any additional parameters to pass to the application in query string form.
uiHints        |  [string]  |required| Informational hints to any container that may render this application.
uiHints.width | number | optional | The width in pixels of the desired application window.
uiHints.height | number | optional | The height in pixels of the desired application window.
uiHints.singleton | boolean | optional | If true only one instance of the application can be launched by a user at a time.
contentType        |  [string]  |required| The content type of the application.
launchDefinition        |  [string]  |n/a| The IWC intent definition assigned for this application. This resource lists instances of the application on the IWC bus. Set at run-time based on the applications ID.
launchResource        |  [string]  |n/a| The IWC intent resource assigned to launch this application. Generated at run-time and not presented to the user.


## Sample
```
{
  "state": "Active",
  "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit...",
  "tags": [
    "demo"
  ],
  "screenshots": [
    {
      "href": "https://raw.githubusercontent.com/ozoneplatform/center-ui/master/app/images/sample-listings/WhiteboardGraphsFeatured.png"
    }
  ],
  "descriptionShort": "The best bouncing black ball you've ever seen",
  "approvalStatus": "APPROVED",
  "intents": [
    {
      "type": "application/json",
      "action": "edit",
      "icon": null,
      "label": null
    },
    {
      "type": "application/json",
      "action": "view",
      "icon": null,
      "label": null
    }
  ],
  "launchUrls": {
    "default": "http://ozoneplatform.github.io/ozp-demo/bouncingBalls/index.html?color=black"
  },
  "uiHints": {
    "width": null,
    "height": null,
    "singleton": false
  },
  "icons": {
    "small": "http://ozoneplatform.github.io/ozp-demo/bouncingBalls/blackBall16.png",
    "large": "http://ozoneplatform.github.io/ozp-demo/bouncingBalls/blackBall32.png",
    "banner": "https://raw.githubusercontent.com/ozoneplatform/center-ui/master/app/images/sample-listings/WhiteboardGraphs.png",
    "featuredBanner": "https://raw.githubusercontent.com/ozoneplatform/center-ui/master/app/images/sample-listings/WhiteboardGraphsFeatured.png"
  },
  "name": "Bouncing Black Ball",
  "id": "c101911a-1a0d-4910-88bf-548e9c64bc18",
  "type": "Web Application",
  "_links": {
    "describes": {
      "href": "http://ozoneplatform.github.io/ozp-demo/bouncingBalls/index.html?color=black"
    },
    "self": {
      "href": "https://www.owfgoss.org/ng/dev-alpha/mp/api/listing/24"
    }
  },
  "contentType": "application/json",
  "launchDefinition": "/system/application/c101911a-1a0d-4910-88bf-548e9c64bc18",
  "launchResource": "/system/application/c101911a-1a0d-4910-88bf-548e9c64bc18/f2e1e431"
}
```