# Why is DHCLIENT6_MODE=managed insufficient when IPv6 router advertisement is missed

Since wicked 0.6.55, we have updated wicked to follow the behavior described in RFC5942. This means we no longer assume that the directly connected IPv6 network prefix-length is /64, and we instead now apply the DHCPv6 IPv6 address with a /128 prefix-length while we don't trigger a direct route creation anymore in the kernel for the local network.

*Problem:* DHCPv6 does not provide a prefix-length for the IPv6 address, which are created by the kernel when a RA contains a `prefix XXX/YY { AdvOnLink on; }`

*Workaround:* set also `DHCLIENT6_ADDRESS_LENGTH=YY` (e.g. 64) together with the `DHCLIENT6_MODE=managed` to assume that the IP address prefix is on-link and has the specified prefix-length (e.g. /64).

*Solution:* configure a router sending IPv6 router advertisement with `AdvManagedFlag on` and a `prefix ${your_network}/${cidr} {}` (slaac + dhcp6) or `prefix ${your_network}/${cidr} {} { AdvAutonomous off; }` (dhcp6 only). To avoid a default route on the client / hosts, set also `AdvDefaultLifetime 0` in the RA.
