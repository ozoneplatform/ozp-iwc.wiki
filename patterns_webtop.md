# Webtop Example


# Presenting a list of applications

A webtop wants to display a list of applications that the Ozone Platform knows about.  

> How can a webtop get a list of applications registered with the OZP?

The [system.api](system.api) contains a list of all applications that the system knows about.  The webtop get a list of all applications, or use the search action to find a subset. 

To get all applications:
```js
client.send({
    dst: "system.api",
    action: "get",
    resource: "/application"
}, function(packet) {			
    if(packet.action !=== "ok") {  
        throw {msg: "failed to fetch the results!", details: packet.entity};
    }
    packet.entity[_embedded].applications.forEach(addToLauncher);
}
```

To get applications tagged as “favorite”:
```js
client.send({
    dst: "system.api",
    action: "search",
    resource: "/application",
    entity: { tags: { contains: "favorite"}}    
}, function(packet) {			
    if(packet.action !=== "ok") {  
        throw {msg: "failed to fetch the results!", details: packet.entity};
    }
    packet.entity[_embedded].applications.forEach(addToLauncher);
}
```


# Launching applications in the webtop

The user has a webtop and several stand-alone applications open.  When an application is launched to handle an intent, it is opened in a new browser tab/window.  For some of these applications, the user would prefer that they be displayed in the webtop.

> How can a webtop display applications launched by another application?

The webtop instance should register for the “view” “application/ozpIwc-launch-data-v1+json” intent.  The default handler is provided by the system and labeled “Open in new window”.  Adding a new handler to that intent will present the user with a choice of where to launch that application.

```js
client.send({
	dst: "intents.api",
	action: "register",	
	resource: "/application/ozpIwc-launch-data-v1+json/view",
        entity: {
		icon: "http://webtop.example.com/icon.png",
		label: "Launch in " + windowTitle
	}
});
client.on("intent/application/ozpIwc-launch-data-v1+json /view",function(packet) {
    createWidgetWindow({
        src: packet.entity.url,
        name: packet.entity.windowNameToken
    });
});
```

# Persisting per-instance widget data

A webtop has multiple instances of the same application open.  When the webtop is reloaded, the user expects the each instance to show the same content that it showed when it reloaded.  The container knows the initial state of the widget, but doesn’t know the current state without the cooperation of the widget.

> How can the webtop and widget maintain state across page loads?

The names API provides a mailbox for data to be sent to the widget at launch time.  The container section of that mailbox defines a location of the [widget instance]( https://github.com/ozoneplatform/ozp-iwc/wiki/ozpIwc-widget-instance-v1-json).  

The container can use the [data.api] to store the widget instance data, allowing both sides to issue watch requests to be notified when values change.  Both the container and widget can use this data for initialization.

```js
var webtopResource="/webtop/123DashboardId";
client.send({
    dst: "data.api",
    action: "addChild",		
    resource: webtopResource,
    contentType: "application/ozpIwc-widget-instance-v1+json",
    entity: {
        "url" : "http://example.com",
        "title" : "My Widget",
        "displayState" : "normal",
        "position": { x: 1, y:1 },
        /* and so on...*/
    }  
 },function(response) {
    launchWidget({
        containerMailbox: {
            containerAddress: client.address,
            widgetResource: {
                dst: "data.api",
                resource: response.entity.resource
            }
        }
    });
};
```
For an application that keeps its state via URL (such as navigation actions or URL fragments as routes in a single page application), the widget should update its URL in the widget instance object.  The client library handles this automatically in response to navigation and hashChange events.  The widget can also add arbitrary items to the instanceData of the resource and inspect them at startup to determine context.

The data.api preserves contents across browser reloads.  The webtop can redraw itself in the same state by listing the resource’s children.

```js
client.send({
    dst: "data.api",
    action: "list",		
    resource: webtopResource
},function(response) {
    response.entity.forEach(function(instance) {
        drawWidgetFromInstanceData(instance);
    }
});
```

The webtop must remove the child record when the widget is closed.
