## Summary
Info | Data
--------|------
**Content Type** | application/ozpIwc-launch-data-v1+json

## Description
Launch data contains the information necessary to launch an application and send it any launch data it needs, such as the container, intents, etc.

## Fields
Field        | Content  |  Value   | Description
-----------------|:--------:|:--------:|-------------------------
url             | url    | required | The url to launch for the application
mailbox         | url    | required | The mailbox in names.api being used to handle this launch.
windowNameToken | string | required | The token to place in the window name.

     
## Sample
