# Origins/Background/…

Original TRex traffic generator allows only to operate in single node mode. Because it's not always possible and useful to make a loopback we extended TRex to be able to operate also in multinode scenario.

## Original TRex network testing

The same TRex instance sends and receives test traffic.  See the picture below.

![TRex original](https://github.com/codilime/trex-core/blob/dev/doc/codilime/trex-origin.svg)

## Testing in line

Instead of making a testing loop, we strive to create a “linear layout” with one or more transmitters and a single receiver.  This approach leads to the idea of having not a single but multiple TRex instances and could prove to be useful e.g. in various cloud environments, providing enough traffic to saturate SUT etc.  The picture below illustrates this architecture.

![TRex linear](https://github.com/codilime/trex-core/blob/dev/doc/codilime/trex-linear.svg)

# The Problem

Testing line/SUT latency requires a different approach than originally used in TRex.  One must be able to objectively timestamp packets being sent from TRex Tx and compare the timestamp with a reception time at TRex Rx.  This is why we implemented nanoseconds timestamping and PTP time synchronization.

As there is one instance of traffic receiver, it should be a single source of truth for the time synchronization mechanisms.  Due to current architecture limitation **the TRex instance that is sending latency packets (Tx) must be also a PTP slave**.

# Additional TRex Configuration

Four additional parameters are available for handling time synchronization.

Command-line argument | YAML file parameter | Useful values          | Comment
--------------------- | ------------------- | ---------------------- | -------
latency-measurement   | latency_measurement | `"nanoseconds"`        | 
timesync-method       | timesync_method     | `"ptp"`                |
timesync-transport    | timesync_transport  | `"udp"`                |
timesync-interval     | timesync_interval   | `2`                    | in seconds
timesync-callbacks    | timesync_callbacks  | `"rx"`/`"tx"`/`"both"` |

## Latency measurement
### latency_measurement

Defines what kind of timestamping is used in latency packets.

By default TRex uses CPU ticks.  This method is fast, quite controversial and completely useless in multiple TRex environment.  This is why we have introduced a different mechanism for timestamping, a mechanism that uses nanoseconds read from system clock.  In order to switch to this different method, all TRex instances must be run with command-line parameter `--latency-measurement nanoseconds` or this value must be set in every `trex_cfg.yaml` file.

If clocks on all TRex instances are synchronized  setting `--latency-measurement nanoseconds` should be enough to properly measure latency. But if they are not PTP synchronization can be used.

## PTP synchronization
### timesync_method

Defines if and how system clocks should be synchronized between TRex instances.

This is something completely new in our TRex fork and is not implemented in any way in original TRex.  As [PTP](https://en.wikipedia.org/wiki/Precision_Time_Protocol) seems to be the best protocol for the job, so far it is the only one method implemented.  In order to use it, launch TRex with command-line parameter `--timesync-method ptp` or set this value in every `trex_cfg.yaml` file.

### timesync_transport

Defines how PTP packets will be transported over network.

There are two options available: PTP over Ethernet (default option) or PTP over UDP.  If for some reason the second is required, use command-line parameter `--timesync-transport udp` or set this value in every `trex_cfg.yaml` file.

### timesync_interval

Defines how often **PTP master** will initialize synchronization process (in seconds).  This parameter also determines if given TRex instance is going to be PTP master or slave.

What is very important here – it is user's responsibility to set this value correctly as it only makes sense to have single PTP master instance running (also keep in mind that it should be the same machine as TRex RX).  The value of this parameter defines how many seconds a PTP master will wait between consecutive synchronization processes.  Use command-line parameter `--timesync-interval 2` or set this value in corresponding `trex_cfg.yaml` file **to make particular TRex instance a PTP master**.

### timesync-callbacks

Since it is not always the case for TRex to run on some more sophisticated NIC, we have implemented a fallback mechanism for timstamping PTP packets.  DPDK provides programmers with programmable callback methods which can be used to run specific code upon receiving (RX) or transmitting (TX) packets/frames.  Those feature are used for timestamping.

Keep in mind, callbacks are quite expensive tasks from performance perspective.  Use sparingly, probably as a last resort.

`timesync-callbacks` parameter defines what kind of callbacks should be defined:

Command-line argument    | YAML file parameter          | Meaning
------------------------ | ---------------------------- | ------------------------
`--timesync-callbacks 1` | `timesync_callbacks: "rx"`   | run RX callbacks
`--timesync-callbacks 2` | `timesync_callbacks: "tx"`   | run TX callbacks
`--timesync-callbacks 3` | `timesync_callbacks: "both"` | run RX and TX callbacks

#### RX callback

This callback stores the timestamp of incoming [PTP event messages](https://en.wikipedia.org/wiki/Precision_Time_Protocol#Protocol_details) (`t2` for _Sync_ and `t4` for _DelayReq_ PTP messages) in packet's `rte_mbuf.timestamp` field.

#### TX callback

Stores timestamps for outgoing [PTP event messages](https://en.wikipedia.org/wiki/Precision_Time_Protocol#Protocol_details) (`t1` for _Sync_ and `t3` for _DelayReq_ PTP messages) in timesync engine's `CTimesyncEngine.m_tx_timestamp` field.


## Example configuration files

### `trex_cfg.yaml` for TRex Tx / PTP Slave
```
- port_limit    : 2
  version       : 2
  low_end       : true
  interfaces    : ["eth1", "dummy"]
  port_info     :
                 - ip         : 192.168.112.20
                   default_gw : 192.168.112.10
  latency_measurement: "nanoseconds"
  timesync_method: "ptp"
  timesync_transport: "udp"
  timesync-callbacks: "none"
```

### `trex_cfg.yaml` for TRex Rx / PTP Master
```
- port_limit    : 2
  version       : 2
  low_end       : true
  interfaces    : ["eth1", "dummy"]
  port_info     :
                 - ip         : 192.168.112.10
                   default_gw : 192.168.112.20
  latency_measurement: "nanoseconds"
  timesync_method: "ptp"
  timesync_transport: "udp"
  timesync_interval: 2
  timesync-callbacks: "none"
```

## Note
To be on the safe side, we assume that difference in servers' clocks does not exceed 5 minutes.