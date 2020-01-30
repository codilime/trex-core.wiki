There is a lot of knobs and switches that make TRex even more shine as a general purpose traffic generator.  And this is even more true for NICs that can be handled with DPDK.  We looked some of them up and tested with various load (playing with PPS mainly).  Here is a small summary of what did we find out.

Disclaimer: we have been testing this solution with Intel X520-DA2 NICs (`8086:7b11`).  Bear in mind things might be different with other cards.

# Software mode

### Syntax

Run a TRex instance with `--software` parameter:

```
$ ./t-rex-64 --software
```

### Suggestion

Use software mode with [L2 PTP transport](https://github.com/codilime/trex-core/wiki/Time-Synchronization-(nanoseconds-and-PTP)#timesync_transport) and [Promiscuous](#promiscuous-mode) mode to enable PTP time synchronization running over raw L2 (Ethernet) frames.

### Explanation

With DPDK `net_ixgbe` NIC driver we have found this mode to be necessary in order to achieve PTP communication running on L2 (Ethernet).  Without `--software` mode, PTP packets were not handled by TRex's RX.

### Further reading:
* original TRex documentation: https://trex-tgn.cisco.com/trex/doc/trex_appendix_software_mode.html


# Stack

TODO


# Service Mode

TODO


# Promiscuous Mode

TODO
