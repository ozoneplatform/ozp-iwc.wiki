## Summary
Info | Data
--------|------
**Content Type** | application/ozpIwc-application-definition-v1+json
**Parent Type** | [[ozpIwc-named-definition-v1+json]]

## Description

## Fields
Field        | Content  |  Value   | Description
-----------------|:--------:|:--------:|-------------------------
icons.large         |  object  | optional | A 128x128 pixel image to represent this app in menus.
icons.small         |  object  | optional | A 32x32 pixel image to represent this app in menus.
screenShots         | [object] | optional | An array of screenshots related to this application.
screenShots.*.url   | URI      | required | A pointer to the screenshot for this image.
screenShots.*.title | string   | required | Alternative text for this screenshot. 
links.launch        | URI      | required | Link for launching the application.
uiHints             | object   | optional | Suggestions to containers for displaying this application.
uiHints.width       | number   | optional | Suggested default width.
uiHints.height      | number   | optional | Suggested default height.
uiHints.singleton   | number   | optional | This application works best with only one instance.
tags                | [string] | optional | List of folksonomy categories for this application.
intents             | [ [[ozpIwc-intents-handler-v1+json]] ] | required | The intents that this application will handle

TODO: ownership information
TODO: tags into a "categorization" object containing categories, organization, etc?
     
## Sample
    {
      name: "Mail Application",
      summary: "This service shows information about named objects",
      details: "Longer, more involved information about the names API",
      icons: {
        menuIcon: {
          url: "https://mail.example.com/menuIcon.png",
          alt: "Mail Application"
        },
        miniIcon: {
          url: "https://mail.example.com/menuIcon.png",
          alt: "Mail Application"
        }
      },
      screenShots: {
        overview: { 
          url: "https://mail.example.com/screenshot1.png",
          title: "This shows the basic user interface"
        }
      },
      links: {
        self: "names.api/application/12341-123-abba-123",
        launch: {
          default: "https://mail.example.com",
          development: "https://dev.mail.example.com",
          test: "https://test.mail.example.com"
        },
        userDocs: "https://mail.example.com/help.html",
        integrationDocs:  "https://mail.example.com/integration.html",
        onlineHelp:  "https://mail.example.com/liveChat.html",
      },
      uiHints: {
        width: 200,
        height: 200,
        singleton: true,
      },
      tags : ["mail","app"],
      intents: {
      },
    }