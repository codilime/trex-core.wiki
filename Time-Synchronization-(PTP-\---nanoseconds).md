# Origins/Background/…

There are going to be (at least) two TRex instances running.  There will be exactly one receiver (TRex Rx) and one or more transmitter (Trex Tx).  That might be useful to saturate the TRex Rx's uplink.

# Additional TRex Configuration

Four additional parameters could be set.

# Caveat

As there is one instance of traffic receiver it is going to be a source of truth for the time synchronization.  In our case TRex Rx will be a PTP master.