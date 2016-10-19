A security module must present the following functions:

    Subject auth(AuthToken)
    boolean isPermitted(Subject, [permission])

The first time a participant is encountered, the `auth()` call is used to authenticate and authorize it.  The Subject returned is used in future calls to the security module.  For any given action, `isPermitted(Subject, [permission])` returns true if the subject has all of the permissions listed.

The Subject and Permission tokens are arbitrary and opaque, only intended to have meaning for the security module itself.  The AuthToken contains the origin of the Subject, as determined by the browser, and any credentials passed by the participant.

| Field | Type | Description |
|-------------|----------|-----------------|
| origin      |  string  | The origin of the participant, as determined by the trusted browser services. |
| credentials |  object  | Additional information sent by the participant as part of the handshake. |



    
   