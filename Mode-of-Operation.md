There is a lot of knobs and switches that make TRex even more shine as a general purpose traffic generator.  And this is even more true for NICs that can be handled with DPDK.  We looked some of them up and tested with various load (playing with PPS mainly).  Here is a small summary of what did we find out.

# Running TRex on dedicated servers

Disclaimer: we have been testing this solution with Intel X520-DA2 NICs (`8086:7b11`).  Bear in mind things might be different with other cards.

## Working scenarios

Getting PTP to work out turns to be a non-trivial operation.  Here what we found to be working in our test environments.

### PTP over L2

In order to use PTP over L2 (Ethernet) frames, without IP and UDP, TRex should be run with following configuration:
* [software mode](#software-mode)
* [promiscuous mode](#promiscuous-mode)
* [L2 PTP transport](https://github.com/codilime/trex-core/wiki/Time-Synchronization-(nanoseconds-and-PTP)#timesync_transport)

### PTP over UDP

In order to use PTP over UDP, TRex should be run with following:
* [service mode](#service-mode)
* [UDP PTP transport](https://github.com/codilime/trex-core/wiki/Time-Synchronization-(nanoseconds-and-PTP)#timesync_transport)
* might require using [timesync callbacks](https://github.com/codilime/trex-core/wiki/Time-Synchronization-(nanoseconds-and-PTP)#timesync-callbacks)

###

# Running TRex in cloud
We tested TRex on Google Cloud Platform using 2 machines on different regions (US and West Europe) on GCP with params:
* machine type: c2-standard-4 (4 vCPUs, 16 GB memory)
* 24 GB disk
* image: ubuntu-1804-bionic-v20200129a
* 2 interfaces per each machine (1 default + 1 additional)

In order to properly measure latency TRex should be run with following configuration:
* [software mode](#software-mode)

To use PTP you should add also:
* [UDP PTP transport](https://github.com/codilime/trex-core/wiki/Time-Synchronization-(nanoseconds-and-PTP)#timesync_transport)

# Software mode

### Syntax

Run a TRex instance with `--software` parameter:

```shell
$ ./t-rex-64 --software
```

### Suggestion

Use software mode with [L2 PTP transport](https://github.com/codilime/trex-core/wiki/Time-Synchronization-(nanoseconds-and-PTP)#timesync_transport) and [Promiscuous](#promiscuous-mode) mode to enable PTP time synchronization running over raw L2 (Ethernet) frames.

### Explanation

With DPDK `net_ixgbe` NIC driver we have found this mode to be necessary in order to achieve PTP communication running over L2 (Ethernet).  Without `--software` mode, PTP packets were not handled by TRex's RX.

### Further reading:
* original TRex documentation: https://trex-tgn.cisco.com/trex/doc/trex_appendix_software_mode.html


# Service Mode

### Syntax

Using [TRex Stateless API](https://trex-tgn.cisco.com/trex/doc/cp_stl_docs/api/index.html) set the [port service mode](https://trex-tgn.cisco.com/trex/doc/trex_stateless.html#_port_service_mode):

```python
# side_a and side_b are STLClient-s
self.side_a.set_service_mode(ports=[0])
self.side_b.set_service_mode(ports=[0])
```

### Suggestion

Use for running [PTP over UDP](#ptp-over-udp).  This mode is not required for running PTP over L2.

### Explanation

With DPDK net_ixgbe NIC driver we have found this mode to be necessary in order to achieve PTP communication running over UDP. Without it, PTP packets were not handled by TRex's RX.

### Further reading:
* original TRex documentation: https://trex-tgn.cisco.com/trex/doc/trex_stateless.html#_tutorial_port_layer_mode_configuration


# Promiscuous Mode

### Syntax

Using [TRex Stateless API](https://trex-tgn.cisco.com/trex/doc/cp_stl_docs/api/client_code.html) set port attribute to promiscuous:

```python
# side_a and side_b are STLClient-s
self.side_a.set_port_attr([0], promiscuous=True)
self.side_b.set_port_attr([0], promiscuous=True)
```

### Suggestion

Use for running [PTP over L2 frames](#ptp-over-l2).  This mode is not required for running PTP over UDP.

### Explanation

With DPDK `net_ixgbe` NIC driver we have found this mode to be necessary in order to achieve PTP communication running over L2 (Ethernet). Without it, PTP packets were not handled by TRex's RX.

### Further reading:
* original TRex documentation: https://trex-tgn.cisco.com/trex/doc/trex_stateless.html#_tutorial_source_and_destination_mac_addresses
* Wikipedia article on promiscuous mode https://en.wikipedia.org/wiki/Promiscuous_mode
