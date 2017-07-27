# Chapter 2 - Building Blocks of TCP

RFC 791 - Internet Protocol
RFC 793 - Transmission Control Protocol

"TCP provides an effective abstraction of a reliable network running over an unreliable channel, hiding most of the complexity of network communication from our applications: retransmission of lost data, in-order delivery, congestion control and avoidance, data integrity."

HTTP does not enforce TCP, but that's what's widely used.

## Three-Way Handshake

* SYN - from client to server. Contains a random number with additional TCP flags and options.
* SYN ACK - from server to client. The received random number is incremented by one, another random number is generated. More TCP flags and options.
* ACK - from client to server. Both random numbers are incremented by one and handshake is complete.

"Each new connection will have a full roundtrip of latency before any application data can be transferred." This delay is a reason why connection reuse is critical.


