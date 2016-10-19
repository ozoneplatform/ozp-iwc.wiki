## Overview
The Ozone Platform's Inter-Widget Communications (IWC) enables loosely coupled integration of web applications by applying the best practices of enterprise service buses and service-oriented architecture to a completely in-browser system that works across multiple tabs and windows.  Applications can share data and services then use the data and services offered by others to enrich their own user experience.

###The IWC provides lightweight integration.

Today’s rich web applications tend to carry more state than a simple link can convey, and componentized development allows UI elements to be embedded, but at the cost of maintenance and application size.
The IWC allows application frontends to expose data and services to other applications within the browser.  Just like services on an ESB, these elements can be developed, deployed, and extended without impact to other applications.

###The IWC stays out of your way.

The IWC is designed to minimize the impact on your application.  It is completely agnostic to the application presentation, including a tiny client library that adds a single, invisible element to your page.  It uses standard web technologies.

####Library sizes:
Client library minified javascript: ~45kB  
Bus library minified javascript: ~155kB  
No external dependencies except for development (debugger utilizes angular/bootstrap) 

## Core APIs
The IWC contains two core APIs.  The [data API](data.api) is a key value store with notifications and child relationships for shared state.  This allows applications to share current user context and respond to changes in that state.

The [intents API](intents.api) is an Android-inspired method of decoupling data from the actions that can be done on that data.  Applications can use the intents API to discover and invoke actions on a piece of data without having to know who will be performing that action.  The ability to inspect these actions allows applications to dynamically add new capability in response to new applications becoming available.

Backing these APIs are two system-oriented APIs:  the [names API](names.api) and [system API](system.api).  The names API collects information about the state of the in-browser bus and manages names, aliases, and permissions.  The system API contains reference data, such as discovery of other registered applications, versions, and information about the current user.

<!--
## Browser Support
|                   | Firefox      | IE   | Chrome    |
|-------------------|:------------:|:----:|:---------:|
| Currently tested  | 10,17,latest | 9,11 |   latest  |
| Expected          |    3.5+      |  8+  |    all    |

-->
