WORK IN PROGRESS.  Not authoritative!!

** TODO: the whitelisting and RBAC attributes should be merged into a common pattern**

# Definitions

* **Policy** A JavaScript function that accepts a Decision Requests and returns Permit, Deny, or NotApplicable
* **Decision Request** An object that identifies Subject, Action, and Resource that requires an authorization decision.
* **Attribute** A key and value describing the Subject, Action, or Resource.  Attributes are normalized so that keys are URNs and values are arrays of strings.
* **Policy Information Point** An authoritative source of attributes for Subjects or Resources.

# Subjects & Resources

The subject is almost always a participant.  Resources are usually identified by a URI such as "ozpIwc://data.api/foo".


Type        | Description
------------|----------------
Address     | An address on the bus.  E.g. single address, multicast group, alias.
IWC URI     | Any resource on the IWC Bus.  E.g. "ozpIwc://data.api/foo" is a key in the Data API.
Bus         | The bus itself.  Mostly used for connection.


# Actions

Action     | Subject     | Resource  | Description
-----------|:-----------:|:---------:|------------
connect    | participant | bus       | Can the participant connect to the bus?
sendAs     | participant | address   | Can the participant send a packet with that address as the `src`?
receiveAs  | participant | address   | Can the participant receive a packet with that address as the `dst`?
read       | address     | IWC URI   | Can the address read the bus resource?
write      | address     | IWC URI   | Can the address write the bus resource?
delete     | address     | IWC URI   | Can the address delete the bus resource?

# Attributes

The IWC places it's attributes in the "ozp:iwc" prefix.

Attribute               | Description
------------------------|---------------
ozp:iwc:address         | An individual address on the bus
ozp:iwc:origin          | An HTML origin (protocol, host, and port).
ozp:iwc:rbac:roles      | A list of RBAC roles for the subject.


## Resource White & Blacklisting
Resources can have permit/deny lists on these attributes.

Attribute               | Description
------------------------|---------------
ozp:iwc:origin:permit   | List of origins to allow.
ozp:iwc:origin:deny     | List of origins to deny.
ozp:iwc:address:permit  | List of addresses to allow.
ozp:iwc:address:deny    | List of addresses to deny.


## Role-based authorization
Resources can require that the subject have certain roles in `ozp:iwc:rbac:roles`.

Attribute                 | Description
--------------------------|---------------
ozp:iwc:rbac:requiresAll  | Gives complete access to any subject with all of the listed roles.
ozp:iwc:rbac:requiresAny  | Gives complete access to any subject with any of the listed roles.
ozp:iwc:rbac:requiresAll:{action}  | The action requires all of the roles listed.
ozp:iwc:rbac:requiresAny:{action}  | The action requires any of the roles listed.




