HTML5 browsers include some powerful features, including Web Messaging (window.postMessage), which allows web applications in different domains to communicate, and Web Storage (window.localStorage), which allows web applications to persist data to the browser in a way far superior to what traditional cookies provide.

IWC, or Inter Widget Communication, uses these (and other) HTML5 features to create an in-browser 'network' that allows web applications to share data among each other in a standardized way. As a comparison, consider a room full of computers connected to each other via routers, switches, and ethernet cables. HTML5 (Web Messaging, Web Storage) is to the routers, switches, and cables as IWC is to the networking software running on those computers. 

The ability to share data between, browser tabs, apps, webtops, or widgets for inter-widget communications is inherently available in all modern browsers.  The IWC builds on this set of functionality and adds the following capabilities:
* Increased Security via ABAC
* Centralized Data Communication Hub
* Standardized Data naming conventions API
* API for Legacy OWF 7 Adapter

**More Detail**

**ABAC** - IWC has been developed and included in the Ozone Platform to provide additional security through ABAC (Attribute Based Access Control). This enables the IWC to check specific attributes of each users and restrict access to data the user is authorized to view.

**Central HUB** -  The IWC requires a central hub for communication and all data sharing must pass through this hub. If an application or widget tries to send or receive data it must first register with the IWC hub to do so. This provides additional protection by preventing application/widgets that are not register with the IWC hub from sharing data. The centralized hub may facilitate metrics gathering activity auditing which is a major requirement for our product.  

**Standardized Data API** - IWC supplies a standardized naming scheme and vocabulary which makes it possible for distributed developers to create apps that communicate.   This means that one developer does not need to coordinate with another developer during development to share data between applications. 

**Adapter** - The API for the OWF 7 adapter is contained within the IWC code. This is how we plan to meet the requirement of allowing legacy widget to use the updated software.

Any use of HTML 5 to make two tabs talk to each other will end up using the same techniques as the IWC and probably look somewhat similar.  The IWC adds three levels of abstraction on top of it-- ABAC, standardized communications, APIs, and OWF 7 Legacy Adpater.

<table>
<thead><tr><td>Feature</td><td>HTML5</td><td>OZP IWC</td></tr></thead>
<tbody>
<tr><td>Communication</td><td>
<p>A Web application can use the <a href="http://www.w3.org/TR/webmessaging/">Web Messaging standard</a> to send messages directly to pages that they can discover.  A page can only discover other pages that it can get a handle to via a parent/child relationship (e.g. an iframe), or launching as a popup.
<p>The <a href="http://www.w3.org/TR/webstorage/">Web Storage standard</a> allows pages from the same origin to talk to each other, but not across origins.
<p>The Shared Worker feature in the <a href="http://www.w3.org/TR/workers/">Web Worker standard</a> can allow a site to broker communications between multiple pages.  This is not supported across all major browsers and has severe constraints on others.
</td><td>
The IWC uses these features to enable web applications communicate with each other through a standard interface, regardless of the browser.
</td></tr>

<tr><td>Security</td><td>
<p>HTML5 enforces security primarily through the Same-Origin Policy.  Pages are considered to be the same origin if they have the same protocol, host, and port (e.g. "https://example.com", "https://example.com:8080").  Pages from different origins can only interact in very limited ways.  Pages from the same origin have nearly unfettered access to each other.
</td><td>
<p>The IWC adds an Attribute Based Access Control(ABAC) layer to all communications it brokers.  This allows a much more fine-grained security interaction than the "all-or-nothing" HTML model.
</td></tr>

<tbody>
</table>