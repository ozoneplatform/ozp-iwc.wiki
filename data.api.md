The data.api is a simple key/value store.  The key space is flat, though by convention keys are "/" separated URL-like paths. It is an extension of the [Common API Conventions](https://github.com/ozoneplatform/ozp-iwc/wiki/APICommonConventions).

## Resources

Resource                     | Content Type |  Description
-----------------------------|--------------|------------
/${resource}                   | [[ozp-iwc-data-object-v1]] | A resource stored in the data.api

## Actions 

Each key has an ordered list of child resources.  This stored separately from the value of the key.  The `addChild` action assigns a name to the child resource by appending an unused, random value to the parent key.

When a child is added or removed from a resource, watchers will receive a `changed` response with an entity that contains an `addedChildren` or `removedChildren` with the resource name that was added or removed, as appropriate.

Action  | Description
------- |---------------
list    | List child resources of specified resource.
addChild| Add a resource to the end of the list of child resources.  The key of the new entity is returned in the response entity.
removeChild| Remove a resource from the list of child resources.


## Future Capabilities
* Collection operations on existing keys, not just new keys (e.g. push "/myKey" onto "/myCollection"'s list of child records.
* Precondition headers for operations.  (e.g. "set" only if "entity.version === 20")
* Lifespan headers to make the value permanent (stored on server), session (until the browser closes), coupled to the lifespan of a participant, or specific timer.