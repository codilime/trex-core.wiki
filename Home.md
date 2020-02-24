# Multinode TRex wiki

This is a wiki for [TRex Traffic Generator](https://github.com/cisco-system-traffic-generator/trex-core) fork with some [additional features](https://github.com/codilime/trex-core/wiki/Time-Synchronization-(nanoseconds-and-PTP)) developed at [Codilime](https://codilime.com/) which are allowing to run trex in multinode scenario. If you are interested in more detailed information on TRex, please visit [TRex official documentation](https://trex-tgn.cisco.com/trex/doc/index.html) or [TRex wiki at GitHub](https://github.com/cisco-system-traffic-generator/trex-core/wiki).

## Why Multiple nodes
TRex is very powerful, open source traffic generator with many features available, but it has one big drawback: it can be run only in single node, loopback mode.

![TRex original](https://github.com/codilime/trex-core/blob/dev/doc/codilime/trex-origin.svg)

Why is not that always useful? We have to create link from Trex node to System Under Test (SUT) and back. But this is not very "real life" scenario, sometimes it's hard to create such setup, sometimes those links can not be symmetrical, etc.

Because of that we decided to try to extend TRex that it would be capable to operate with multiple nodes like in the picture below.

![TRex linear](https://github.com/codilime/trex-core/blob/dev/doc/codilime/trex-linear.svg)


However, such configuration brings challenges like how to measure latency properly. Because of that we extended TRex with extra features which help us achive that. If you're interested in details take a look at this page describing our work: [Time Synchronization in Trex](https://github.com/codilime/trex-core/wiki/Time-Synchronization-(nanoseconds-and-PTP))

## Installation
If you would like to try this setup here is the link with installation procedure described: [Multiple node Trex installation](https://github.com/codilime/trex-core/wiki/Installation)

## Testing
If you would like to execute some tests using TRex generator we provided scripts to make it easier. You can find them [here](https://github.com/codilime/trextestdirector)




