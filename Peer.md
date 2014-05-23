We call a peer any program that is connected to the bus, a peer is identified by a unique identifier called a PeerId that looks like this: `MyAmazingPeer.0` (we use this convention to identify different instances of the same service).

## PeerId
The PeerId of a peer is what identifies it on the Bus. It is possible to stop a peer then start it from another machine with the same PeerId without causing any problem (see [[Persistence]] for details on this). Starting a peer with a PeerId that is already in use on the Bus is not permitted, the Directory will refuse your registration on the Bus.