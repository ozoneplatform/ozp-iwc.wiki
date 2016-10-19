# Rolodex Container
An Executive Vice President wants Alice to make an application to view his contacts that looks like a Rolodex, with the list of contacts on the left side and the Contact Card appearing on the right.  The EVP has heard about all of the fancy new features in HTML5 and wants it to be animated so that the cards flip up and down as you go through them.  

Alice wants to reuse as much as she can and not break any of the existing interactions.  She builds a base application that lists all of a user’s contacts on the left side.  When a contact is clicked, the right pane does an animated transition to the corresponding Contact Card.  At the moment, these windows are empty iframes.

# Displaying an Application
When a contact is clicked, the Rolodex must invoke the view application/contact+json intent and render the window in the iframe that it creates.  To do this, she uses the “select” action.  The select action chooses the intent, prompting the user if necessary, but does not launch the handler.  Rather, it returns [launch data]( https://github.com/ozoneplatform/ozp-iwc/wiki/ozp-launch-data-v1-json) about the handler to be invoked.
```js
var iframe = document.createElement('iframe');
// attach it to DOM, set sandbox params, etc
client.send({
    dst: 'intents.api',
    action: 'select',	
    resource: '/application/contact+json/view',
    contentType: 'application/contact+json',
    entity: getSelectedContactJson()
}, function(packet) {
  // error check here
   var launchData = packet.entity;
   iframe.src = launchData.url;
   iframe.name = launchData.windowNameToken;
);
```

Making the Contact Card more container friendly

The EVP is happy, but after accidently clicking on a contact made him lose all of the edits on his current contact he submitted a requirement that when he changes to a different contact, his edits should still be in place when he comes back to it.

First, Alice modifies the Rolodex so that it associates the iframe with the contact.  When selected, the contact only loads the iframe if it is not already open.  She immediately she notices that even though the edits remain when the user returns to the card, there’s no indication on the Rolodex that a card has unsaved edits.

This requires that the Contact Card and Rolodex to communicate.  The Rolodex and Contact card each have a DOM element of the other (the iframe and window.parent) and an address on the IWC bus, but no linkage between the DOM element and the corresponding address.  

NOTE: The container API is not specified as of 7/22/14.  This document describes the rough workflow of it.

The container API covers this handshake.  It allows applications to set up a “mailbox” tied to a token that can be passed to an application.  The client library looks for this token in the window.name field, the query parameters, and the URL fragment and associates with that mailbox upon initialization.  

The Rolodex already populates this field by setting the iframe.name to launchData.windowNameToken (this is how the intents get passed in).  Alice needs to add container information to that mailbox so that the application can retrieve it.  There are two pieces of information in that mailbox: the address of the container and a destination that contains the widget instance information.

```js
var iframe = document.createElement('iframe');
var widgetResource = '/container/Rolodex/' + getSelectedContactId();
// attach it to DOM, set sandbox params, etc
client.send({
    dst: 'intents.api',
    action: 'select',	
    resource: '/application/contact+json/view',
    contentType: 'application/contact+json',
    entity: getSelectedContactJson()
}, function(packet) {
  // error check here
    var launchData = packet.entity;
    client.send(({
        dst: 'names.api',
        action: 'set',	
        resource: launchData.mailbox + '/container',
        entity: {
            containerAddress: client.address,
            widgetResource: {
                dst: 'data.api',
                resource: widgetResource;
            }
        }
    }, function(packet) {
            iframe.src = launchData.url;
            iframe.name = launchData.windowNameToken;
    });
);
```

The Contact Card can now interact with its widget information:

```js
var setDirtyFlag = function() {}; // noop by default
var widgetResource;
client.on('container',function(containerData) {
    setDirtyFlag = function(isDirty) {
        client.containerData.setFlag('dirty', isDirty);
    };
});
```

The Rolodex can now watch the resource and decorate the contact in the right panel appropriately.
```js
client.send({
    dst: 'data.api',
    action: 'watch',		
    resource: widgetResource
},function(packet) {
    if(packet.action === 'changed') {
        contactElement.showDirtyFlag(packet.entity.flags.isDirty);
    }
});
```
