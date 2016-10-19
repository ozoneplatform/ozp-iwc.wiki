The names.api stores information about all network objects within the IWC and wraps several security operations.  It is a read-only extension of the [Common API Conventions](https://github.com/ozoneplatform/ozp-iwc/wiki/APICommonConventions).

## Resources
Resources are defined as `/${type}/${id}/${subResource}`.

Resource                     | Content Type |  Description
-----------------------------|--------------|------------
/api                         |  [[ozp-iwc-api-list-v1]] | Collection of all APIs.
/api/${name}                 | [[ozp-iwc-api-v1]] | Detailed information about the requested API.
/address/${address}          | [[ozp-iwc-address-list-v1]]| List of addresses on the system
/address/${address}          | [[ozp-iwc-address-v1]] | Detailed information about the assigned address.
/multicast                   | [[ozp-iwc-multicast-list-v1]]| Collection of multicast groups.
/multicast/${name}           | [[ozp-iwc-address-list-v1]] | Multicast group registrants.
/multicast/${name}/${address} | [[ozp-iwc-address-list-v1]] | Detailed information about the multicast group participant.
/router                      |  [[ozp-iwc-router-list-v1]] | List of all routers in the network
/router/${address}           | [[ozp-iwc-router-v1]] | Information about a particular router.

## Actions
The names.api supports the read actions of the [Common API Conventions](https://github.com/ozoneplatform/ozp-iwc/wiki/APICommonConventions).  In general, everything is readable, but can only be modified by who the key is describing. An address resource can be watched in order to capture various lifecycle events of that participant.

## Future Capabilities
* Heartbeat timer that expires a participant.




