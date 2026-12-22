[Affan Wakil](https://github.com/a7afzy) / Communications and networks

# What can go wrong after a host gets an IP address?

**[IPv4 and DHCP technical report (PDF, 3 pages)](https://github.com/a7afzy/a7afzy/blob/main/reports/IPv4-and-DHCP.pdf)**

I configured multi-router IPv4 networks in Cisco Packet Tracer using variable-length subnet masks and RIPv2. I checked connectivity with ping and traceroute, then checked DNS and HTTP separately. Alongside those labs, I wrote a report on how DHCPv4 supplies host configuration.

## Start with the symptom

A client can have an IP address and still be unable to open a website. These are the checks I would use to narrow the problem down.

| Symptom | First check | Why |
| --- | --- | --- |
| A new host gets no lease | Address pool, server availability and relay configuration | Replies need a route back to the client’s network. |
| A local peer works but a remote address fails | Subnet mask, default gateway and routing table | The mask affects whether a host tries to deliver locally or uses a router. |
| A service works by IP but a hostname fails to resolve | DNS server option and name lookup | Address allocation and name resolution are separate steps. |
| The hostname resolves but the page still fails | HTTP service and path to the server | A successful lookup says nothing about the availability of the application. |

## How an initial lease works

1. **Discover.** The client broadcasts a request for available DHCP servers on its local network.
2. **Offer.** A server proposes an address and configuration options.
3. **Request.** The client identifies the offer it selected, allowing the other servers to see its choice.
4. **Acknowledge.** The selected server confirms the lease and configuration.

With a server on another subnet, a relay can forward the local request. The relay address in `giaddr` helps the server select the appropriate network for the client.

## Why two machines can behave differently during an outage

![Illustrative eight-hour DHCP lease, renewing at four hours and rebinding at seven](../assets/dhcp-timers.svg)

A host with a valid lease can normally continue using its address while it tries to renew. At T1 the client attempts renewal with the original server. At T2 it attempts rebinding with any available server. Unless the server supplies other values, T1 and T2 default to 50% and 87.5% of the lease duration. When the lease expires, the client must stop using that leased address.

For example, suppose a laptop receives an eight-hour lease at 09:00 and the DHCP server goes down at 10:00. With the default timers, the laptop first tries to renew at 13:00, then tries to rebind at 16:00. If neither succeeds, the lease expires at 17:00. A new laptop connecting at 10:01 may have been unable to get an address all day.

## References

- [RFC 2131, sections 3.1 and 4.4.5](https://www.rfc-editor.org/rfc/rfc2131) — initial allocation and lease renewal
- [RFC 2132, sections 3 and 9](https://www.rfc-editor.org/rfc/rfc2132) — subnet mask, routers, DNS servers and DHCP options

[Back to projects](https://github.com/a7afzy)
