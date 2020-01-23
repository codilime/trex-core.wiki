There is a lot of knobs and switches that make TRex even more shine as a general purpose traffic generator.  And this is even more true for NICs that can be handled with DPDK.  We looked some of them up and tested with various load (playing with PPS mainly).  Here is a small summary of what did we find out.

# Software mode

### Syntax

Run a TRex instance with `--software` parameter:

```
$ ./t-rex-64 --software
```

### Suggestion

~Do not enable.~ TBD

### Explanation

At first we found that this mode enabled PTP traffic to be processed by Rx, otherwise it got filtered-out.

~But then we upgraded our software (to the version v2.72) and it turned out, `--software` mode is not required after all.~

### Further reading:
* original TRex documentation: https://trex-tgn.cisco.com/trex/doc/trex_appendix_software_mode.html


# Stack

TODO


# Service Mode

TODO


# Promiscuous Mode

TODO
