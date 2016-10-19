Ozone Widget Framework (OWF) offered a highly-configurable desktop, often called the "webtop", that widgets were rendered in.  Widgets within the webtop had access to a JavaScript API that gave access to a publish/subscribe bus, a preferences service, direct widget-to-widget communications, and other services.  This interaction was restricted to the webtop page, applications outside of the webtop or multiple webtops would not communicate with each other.

OZP separates the the webtop from the Inter-Widget Communication API.  This allows interaction between full-tab applications as well widgets contained in the new light weight and modernized webtop.  The OZP IWC has the same functionality as the OWF 7.0.1 API, but uses a completely different interface that requires application code to be updated or the use of the [Legacy Adapter to wrap the widget](https://github.com/ozoneplatform/ozp-iwc-owf7-widget-adapter).

# Improved User Experience

* **Cross browser tab communications**: multiple tabs/windows with the same browser can communicate, regardless of whether they are in the webtop or not.  
* **Reactive applications**: Since each application can be it's own tab, it can better respond to the environment it is running in.
* **Multiple monitors**:  Since you're no longer limited to a single webtop, you can put a webtop on each monitor or a full-screen app on one monitor and a webtop on the second.
* **Accessibility**:  The IWC does not interfere with the use of assistive technology.

# Better Performance

* **Better use of multi-core systems**: Applications within a single browser tab compete for processor time, so supporting multiple tabs immediately allows better use of today's multi-core desktops.  
* **Faster code**:  The IWC code is much smaller and lighter.

# Advanced Security

* **Authorization**: The IWC provides a fine grained Attribute-Based Access Control (ABAC) system to protect every piece of data from being sent to an application that shouldn't receive it.  The IWC even protects your data from itself-- if it can't determine how to protect the data, it will refuse it.
* **Mutual Authentication**: Applications and the IWC bus mutually authenticate and authorize each other before establishing a connection.  This allows the OZP maintainer to control which applications can use their system and application providers to control who they trust to handle their data.
* **Secure in-browser communication**: The IWC leaves no residual data on the user's machine.

# Degraded and Intermittent Networks

* **Adaptive Server Communications**: The IWC adapts to the speed of the network.  If three applications modify the same value in quick succession, the IWC knows how to combine and throttle that value being saved back to the server.
* **Intermittent Connections**: The IWC can operate with intermittent disconnection from the server.  It simply syncs when the network comes back.  Applications can continue to use the IWC capabilities without interruption-- as long as they can handle disconnections.

# New Possibilities

* **HTML-only Applications**:  A fully-functional application can be written using the IWC as it's backend, requiring no server-side software of it's own.  We know this because we've done it-- that's how the OZP Webtop works.
* **Custom IWC Services**:  The IWC was designed to be extended with new services.  Developers can expose APIs of their own on the bus and benefit from the security, offline, and flexibility of the IWC native APIs.  Other applications can discover and consume these services on the fly.
* **Embedded Applications**:  Applications can embed other applications.  For example, the IWC allows you to launch an "Email Composer" app it's own tab or a new widget on the webtop.  It can just as easily embed the "Email Composer" within your application's page.

# Mobile Devices

The IWC is periodically tested for compatibility with mobile versions of Chrome and Firefox.  Mobile devices are not currently a prioritized feature, but we have made every possible effort to ensure compatibility.  

The list of supported browsers and performance characteristics has not been verified.





