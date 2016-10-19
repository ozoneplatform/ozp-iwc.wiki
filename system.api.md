The system.api stores reference data about the user, overall system, and known applications and services.  It is a read-only extension of the [Common API Conventions](https://github.com/ozoneplatform/ozp-iwc/wiki/APICommonConventions).

## Resources

Resource                     | Content Type |  Description
-----------------------------|--------------|------------
/application                 | [[ozp-iwc-application-list-v1]] | A collection of applications known to the system.
/application/${appId}        | [[ozp-iwc-application-v1]] | Detailed information about an application.
/user                        | [[ozp-iwc-user-v1]] | Information about the current user.
/system                      | [[ozp-iwc-system-v1]] | Information about the system configuration.

## Actions
The system.api supports the read actions of the [Common API Conventions](https://github.com/ozoneplatform/ozp-iwc/wiki/APICommonConventions).  In general, everything is readable, but can only be modified by who the key is describing. An address resource can be watched in order to capture various lifecycle events of that participant.