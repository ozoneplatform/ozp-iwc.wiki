Two or more IWC networks can be connected at either the network or transport layer.  In each of these, I'll use an example of server to bus communication via a WebSocket.

# Network Bridge
Network Analogy: Plugging a cable directly between two switches with no firewall

The Network layer is just a broadcast domain, and a network bridge just extends the scope of how widely that broadcast travels.  For all intents and purposes, **this merges the two buses.**

* All packets will be relayed between both buses.
* Only one API will be elected for the two joined buses.
* Bypasses the bus security, relying on each bus to have the same attributes, policies, and context.

## Uses
* Merging two buses for the same user on the same IWC origin.
* Creating one bus for the user across multiple browsers, preferably via a client-side WebSocket relay.  

## Implementation
Create a WebSocketLink that connects to a WebSocket relay, then sends & receives packets from it.  The relay must rebroadcast everything it receives to all connections.

Look at ozp-iwc\app\js\bus\network\keyBroadcastLocalStorageLink.js as a reference.

# Transport Bridge
Network Analogy: Plugging a device into a ethernet port.

In this model, the bridge is just another address on the bus, subject to security policies and all of the other rules of being on the bus.

## Uses
* Non-browser apps connecting to the bus (e.g. Excel, Google Earth, etc).

## Implementation
Create a WebSocketParticipantListener to listen for new connections.  When a new connection is made, create a WebSocketParticipant and connect it to the Router.

Look at ozp-iwc\app\js\bus\transport\postMessageParticipant.js for a reference implementation of both the listener and participant.

# Transport Gateway/NAT
Network Analogy: Plugging in a gateway/firewall to an existing network.

This is much like the Transport Bridge, but allows for the participant to act as multiple addresses.

## Uses
* Connecting two IWC or IWC-like networks securely.

## Implementation
In this example, the "local" network creates a WebSocketParticipant representing a connection to the "remote" network.  The participant has code running on both networks.  "Local participant" refers to the participant code running on the local network, "remote participant" refers to the code on the remote network, and an unqualified "participant" refers to both operating in tandem.

  * The remote participant sends a list of remote network addresses to the local participant.
  * The local participant registers for these addresses on the local network, if permitted by the local network security policy.
  * The local participant sends a list of local network addresses to the remote participant, which also registers them on the remote network.
  * The local and remote participants forward each other all packets that they receive.
  * Network Address Translation can be done as part of this.  For example, the local participant can register "remote.data.api" on the local network, then translate the dst to "data.api" when forwarding to the remote network (and vice versa).
