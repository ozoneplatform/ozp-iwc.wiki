The intents.api stores intent handling registration for elements within the IWC.  It is an extension of the [Common API Conventions](https://github.com/ozoneplatform/ozp-iwc/wiki/APICommonConventions).

## Resources

Resource                     | Content Type |  Description
-----------------------------|--------------|------------
/${type}/${subtype}                     | [[ozp-iwc-intent-type-v1]] | `Type` - A list of all verbs for a content type
/${type}/${subtype}/${verb}             | [[ozp-iwc-intent-definition-v1]] | `Definition` - A specific intent, for listing handlers, getting info, etc.
/${type}/${subtype}/${verb}/${handler}  | [[ozp-iwc-intent-handler-v1]] | `Handler` - A registered handler for the particular intent.

## Actions

Action    | Resource | Description
----------|----------| ----------------------------
register  | intent   | Using the handler registration in the entity, create a handler entry.
invoke    | intent   | Invoke the appropriate handler for the intent from either user preference or by prompting the user. 
invoke    | handler  | Invoke the the indicated handler for the intent.
## Future Capabilities

### Actions

Action    | Resource | Description
----------|----------| ----------------------------
unregister| handler  | Remove a handler registration.
listen    | intent   | Listen for broadcast intents.
broadcast | intent   | Broadcast the intent to all listeners.