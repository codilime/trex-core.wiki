= TRex (w/ Codilime patches) Wiki

:toc:

= How to get TRex w/ Codilime patches source

[source]
----
$git clone https://github.com/codilime/trex-core.git
$export TREX_CORE="`pwd`/trex-core"
----


= How to build TRex

[source]
----
$cd ${TREX_CORE}/linux_dpdk
$./b configure   # only once
$./b build
----


= How to build TRex Simulator 

[source]
----
$cd ${TREX_CORE}/linux
$./b configure   # only once
$./b build
----



Welcome to the codilime/trex-core wiki!





This wiki is mainly focused on TRex's additional functionality (time synchronization), developed at [Codilime](https://codilime.com/).  For more detailed information on TRex, please visit [TRex official documentation](https://trex-tgn.cisco.com/trex/doc/index.html) or [TRex wiki at GitHub](https://github.com/cisco-system-traffic-generator/trex-core/wiki).