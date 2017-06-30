[OVH](https://www.ovh.com) provides the `MediaAccess TG788vn v2` router from Technicolor.

This router offers Web and Telnet interfaces but both have some issues:
 - the Web interface is limited and some options seems to not fully take effect (like the bridged mode)
 - the Telnet interface has a peculiar syntax and is poorly documented

Fortunately OVH has uploaded the routed and bridged configurations on its [FTP](ftp://ftp.ovh.net/made-in-ovh/xdsl/modems/tg788v2/), which I have mirrored as a [Gist](https://gist.github.com/ether42/4f16fdc2b8a3665795de9e6fa5b931b3).

Getting the PPPoE identifiers is quite simple: simply reset the router and OVH will send new ones by email.
