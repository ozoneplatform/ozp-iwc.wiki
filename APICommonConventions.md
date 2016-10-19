All core APIs are based upon a set of common conventions.

### Request/Response
The standard APIs obey RESTful conventions.  They expect packets sent to contain the resource and action being addressed, as well as an entity with contentType. 

Every request is acknowledged with a response that will contain the result of the request in action, the resource affected in resource, an entity (with contentType) describing the outcome, and a replyTo populated with the msgId of the original request.

### Actions
Actions used in requests are transitive verbs.

Action  | Creates? | Side effects | Idempotent | API | Description
------- |--------- | ------------ | ---------- | --- | ---------
get         |   |   | Y | all | Get the identified resource.
set         | Y | Y | Y | all | Set the value of a resource.  Will create parent resources if necessary.
delete      |   |   | Y | all | Delete the resource.
watch       | Y |   |   | all | Request that the API send a reply to this packet whenever the resource is modified.
unwatch     |   |   | Y | all | Cancel a previously registered watch.  The replyTo field should contain the msgId of the original watch request.
list        |   |   | Y | all | Lists all children of the named resource.  The child relationship varies between APIs.
addChild    | Y | Y |   | data.api    | Creates a child resource of the given resource.  Will create the indicated resource.
removeChild |   |   | Y | data.api    | Removes the child resource from it's parent.  TODO: what are the exact semantics?
register    | Y | Y |   | intents.api | Register an intent handler on an intent.  Only valid on an intent definition.  
broadcast   |   |   |   | intents.api | Broadcast a message to all listeners for a given intent.  Only valid on an intent definition.
listen      | Y | Y |   | intents.api | system.api  | Listens for broadcasts on an intent.  Will create parents if necessary. Only valid on an intent definition. 
invoke      |   |   |   | intents.api | Invokes an intent with the provided data.  Only valid on intent definitions and intent handlers.
launch      |   |   |   | system.api  | Shorthand for launching the given application.  Only valid on application listings.  

### Responses
Responses indicate the result of the action.  They have a prefix indicating the general status, followed by a status subtype.

* **ok** indicates a successful action
* **bad** indicates an improperly formatted request
* **no** indicates a properly formatted request, but a precondition not able to be met.
* **error** an unexpected or exceptional error has occurred.

Response        | Description
--------------|---------------
ok            | Action was performed as expected
badResource   | The resource was not semantically valid for this recipient.
badPermission | The permission was not valid.
noPermission  | Sender does not have permission to perform the requested action.
noMatch       | A conditional action failed.
changed       | A resource has changed after a watch request was issued.  The entity contains fields "newValue" and "oldValue" fields that of the indicated contentType.  If the resource was deleted, "newValue" will be undefined.  If the resource was created, "oldValue" will be null.

The bad, no, and error prefixes indicate the source type of problem.  

* `noPermission` - Indicates that the sender does not have permission to perform the action.  The sender can resubmit the request after taking action to meet that precondition (e.g. authenticate with the IWC).

* `badPermission` - Indicates that the sender included invalid permissions in the request.  The request should not be submitted without modifying the permission to be conformant.

* `errorPermission` - Indicates a situation such as an exception being thrown while permissions are being checked.  It is unknown whether the system will be able to service the request in the future.