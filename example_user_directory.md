# Scenario
The Directory is a phone book application.  It allows users to search for a name, piece of name, title, phone number, etc and see a list of matching people.  The results are presented in simple row of name and phone number, but clicking the rows expands the entry into a larger business-card-like box of information about the person.

Alice has been tasked to extend the company’s Directory application into a contact list manager that allows users to manage a single list of contacts taken from the directory.  The contact list must allow the user to edit the contacts with additional information and notes not contained in the directory.
The company has a standard JSON format for representing a person that has been designated as "application/person+json", ignoring all recommendations for naming custom MIME types.  This type has an extension called "application/contact+json" to represent a contact card.

Alice adds two new applications to the suite—Contact List and Contact Card.  Contact List shows the list of contacts in the same way that the Directory does, but pulls from a per-user store of contacts.  The Contact Card shows details of a person’s contact and allows them to edit it in-line.  All three applications are added to the company’s Ozone Marketplace.

# Connecting

In these three applications, she adds the ozp-iwc-client-min.js to her HTML and the code to connect to the OZP IWC bus:

```
var client=new ozpIwc.Client({
    peerUrl: "http://ozp.company.com"
});
```

This uses the company’s internal Ozone instance as the broker for all inter-widget communications.
# Viewing and Editing Contacts
The two fundamental services that Contact Card offers to other applications are the “view” and “edit” actions on an application/contact+json object.  OZP allows actions on defined datatypes to be invoked by the intents service.  She updates the Contact Card entry in Marketplace to include the registration for these:
```
{
  type: " application/contact+json ",
  action: "view",
  icon: "http://contactcard.company.com/view-contact.png",
  label: "View Person",
}
```
and
```
{
  type: " application/contact+json",
  action: "edit",
  icon: " http://contactcard.company.com/edit-contact.png ",
  label: "Edit Person",
}
```

In the Contact Card Javascript, she adds the code to handle the intents:

```
client.on(“intent/application/contact+json/view”,function(packet) {
  viewContact(packet.entity);
});

client.on(“intent/application/contact+json/edit”,function(packet) {
  viewContact(packet.entity);
  enableEditMode();
});
```
In the Contact List widget, she adds a button to view that contact:
```
$(“.editButton”).click(function() {
	client.send({
		dst: “intents.api”,
		action: “invoke”,	
		resource: “/application/contact+json/edit”,
		contentType: “application/contact+json”,
		entity: getSelectedContactJson();
	});
});
```
Now she can go to Contact List, click on a contact, and have the Contact Card pop up containing that person.  The next step is to add the “edit” button, but Alice worries about hard coding these actions.  Instead of hard coding them, she uses the Intents API feature to query the actions that can be performed on an application/contact+json and the associated icons to populate the button bar for each row.
```
client.send({
    dst: “intents.api”,
    action: “get”,
    resource: “/application/contact+json”
}, function(packet) {			
    if(packet.action !=== “ok”) {  
        throw {msg: “failed to fetch the results!”, details: packet.entity};
    }
    packet.entity.intents.forEach(function(intent) {
        var button=createButton({
            icon: intent.icon,
            toolTip: intent.label
        });
        button.click(function() {
            client.send({
                dst: “intents.api”,
                action: “invoke”,	
                contentType: “application/contact+json”,
                resource: intent.resource,
                entity: getSelectedContactJson();
            });
        });
    });
});
```

This adds both the “View” and “Edit” buttons to the Contact List toolbar and accounts for any future actions on a person that may appear in the future.  She adds some custom sorting to the list of intents so that the view and edit buttons always appear first, followed by any other valid actions in alphabetical order, just to keep the interface a bit cleaner.
Adding contacts from the directory
Alice registers Contact List for the “save” “application/person+json” intent and invokes this intent from an “Add to Contact List” button in the Directory application.  The drawback to this is that a new instance of a Contact List pops up every time the button is clicked.  To solve this, Alice modifies the Contact List so that it registers the instance in addition to the application.
```
client.send({
    dst: “intents.api”,
    action: “register”,	
    resource: “/application/person+json/save”,
    entity: {
        icon: "http://contactlist.company.com/add-person.png",
        label: "Add person to contact list"
    }
});
```
Now when the user clicks saves a person to their contact list, a selector pops up that lets them choose to use whether to launch a new application or use the existing Contact List instance to handle the add action.  The selector has an “always use this choice” that prevents it from popping up every time. [TODO: add means by which an instance can temporarily disable the application registration or reroute the application handler to the instance to eliminate this duplication].

#Adding Contacts from the Contact List

Users need to be able to add contacts from the Contact List application.  Rather than implement a new interface for adding a user that duplicates much of the Directory application, she uses the intents actions to handle this.  She registers the Directory application for the “pick” intent and adds a handler:
```
client.on(“intent/application/pick+json/pick”,function(packet) {
    // add an “OK” button in a footer that the returns the selected people
    var okButton=addOkButton();
    okButton.click(function() {
        client.replyTo(packet,{
        entity: getSelectedPeopleAsJson();
    });
    window.close();
});
```

The Contact List invokes a “pick” intent on “application/person+json”, and waits for the response:
```
client.send({
    dst: “intents.api”,
    action: “invoke”,
    resource: “/application/person+json/pick”
}, function(response) {			
    if(response.action !=== “ok”) {  
        throw {msg: “failed to fetch the results!”, details: packet.entity};
    }
    addPersonAsContact(response.entity);
});
```

The user clicks on the “Add Contact” button, which pops up the Directory application.  They use the features of the Directory application to find a person and then click “OK”.  This sends the results back to the Contact List application as new contacts.

# Applications as a Service

Following the company’s architecture requirements that Ozone Applications must expose service interfaces, she uses the Data API to expose the currently selected people and contacts.

In Contact List:
```
function onSelectedContactsChanged() {
    client.send({
        dst: “data.api”,
        action: “set”,		
        resource: “/contacts/selected”,
        contentType: “application/contact+json”,
        entity: getSelectedContactJson();
    });
}
```
In Directory:
```
function onSelectedContactsChanged() {
    client.send({
        dst: “data.api”,
        action: “set”,		
        resource: “/contacts/selected”,
        contentType: “application/contact+json”,
        entity: getSelectedContactJson();
    });
}
```
Similarly, she registers the Contact List application for the “pick” action on “application/person+json” and “application/contact+json”.

# Extending the ecosystem
Bob works in the company’s communication department.  He has been tapped to create Ozone applications that send email and SMS through the enterprise services.  To do this, he registers his Email Composer and SMS applications for the “sendTo” action on “application/person+json” and “application/contact+json” using the same techniques discussed above.

Because Alice made the Contact List application create buttons based upon the registered intents, it gains a “Send To” button as soon as Bob adds the application to Marketplace.  When a user clicks that button, they are presented with the option to send to the person or contact via Email or SMS.

Bob futher extends his Email and SMS applications by using the “pick” “application/person+json” intent allow users to use either the Contact List or Directory to select recipients.

# Shared State

Bob has one more requirement.  If the user has not typed anything in the “Recipient” line and they have Contact List open then the Email or SMS should be addressed to whoever they have selected in Contact List.
Bob can accomplish this via a watch on the Data API’s “/contacts/selected” resource set by the Contact List:
```
var registrationPacket=client.send({
    dst: “data.api”,
    action: “watch”,		
    resource: “/contacts/selected”
}, function(response) {
    if(response.action === “changed”) {
        setRecipientsEmptyText(response.entity.newValue);
    }
    // by default, the response callback will only be invoked once.  
    // Returning true indicates that we should continue to listen for responses.
    return true; 
}); 
```
