## Packet Format

Required fields must be set by the participant.  Default fields are required, but can be deduced by the IWC based upon who is sending it.  Optional fields are not required to route the packet, but may be required by the receiver to properly respond to the action.

Field       | Content  |  Value   | Description
------------|:--------:|:--------:|-------------------------
dst         | string   | required | The intended recipient of this packet.
src         | string   |  default | The participant address that sent this packet.
ver         | number   |  default | Protocol Version.  Should be 1.
msgId       | number   |  default | A unique id for this packet.
time        | number   |  default | The time in milliseconds since epoch that this packet was created.
entity      | object   |  default | The payload of this packet.
replyTo     | number   | optional | Reference to the msgId that this is in reply to.
permissions | [string] | optional | Object names used to determine permissions for the entity.
resource    | string   | optional | A named resource within the recipient that this packet is addressed to.
action      | string   | optional | A verb that describes the action to take on the resource.
contentType | string   | optional | The MIME type of the entity.
eTag        | string   | optional | A tag or version for the entity.
ifTag       | string   | optional | Only perform the action if resource being acted on has a matching tag
ifNotTag    | string   | optional | Only perform the action if the resource being acted on does NOT have the same tag.

### Packet Field naming conventions
* Core fields have simple names (src, entity, action, etc).
* Fields containing metadata about the entity are prefixed with "e" (eTag)
* Fields that set conditions on the action are prefixed with "if" or "ifNot".
