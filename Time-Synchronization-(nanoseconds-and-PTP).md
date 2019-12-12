# Origins/Background/…

There are going to be (at least) two TRex instances running.  There will be exactly one receiver (TRex Rx) and one or more transmitter (Trex Tx).  That might be useful to saturate the TRex Rx's uplink.

# Additional TRex Configuration

Four additional parameters are available for handling time synchronization.

## latency_measurement

Defines what kind of timestamping is used in latency packets.

By default TRex uses CPU ticks.  This method is fast, quite controversial and completely useless in multiple TRex environment.  This is why we have introduced a different mechanism for timestamping, a mechanism that uses nanoseconds read from system clock.  In order to switch to this different method, all TRex instances must be run with command-line parameter `--latency-measurement nanoseconds` or this value must be set in every `trex_cfg.yaml` file.

## timesync_method

Defines if and how system clocks should be synchronized between TRex instances.

This is something completely new in our TRex fork and is not implemented in any way in original TRex.  As [PTP](https://en.wikipedia.org/wiki/Precision_Time_Protocol) seems to be the best protocol for the job, so far it is the only one method implemented.  In order to use it use command-line parameter `--timesync-method ptp` or this value must be set in every `trex_cfg.yaml` file.

Command-line argument | YAML file parameter | Useful values
--------------------- | ------------------- | ---------------
latency-measurement   | latency_measurement | `"nanoseconds"`
timesync-method       | timesync_method     | `"ptp"`
timesync-transport    | timesync_transport  | `"udp"`
timesync-interval     | timesync_interval   | `2`

# Caveat

As there is one instance of traffic receiver it is going to be a source of truth for the time synchronization.  In our case TRex Rx will be a PTP master.