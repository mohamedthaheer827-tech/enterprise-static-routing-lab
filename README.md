# Enterprise Inter-Network Communication Using Static Routing

A Cisco Packet Tracer lab simulating communication between two enterprise LANs (Google and Netflix) through a central ISP router. This is an educational simulation, not a real company network.

## Network topology

![Packet Tracer topology](network-topology.png)

Google LAN → G-ROUTER → ISP → N-ROUTER → Netflix LAN

## Devices and tools

- Cisco Packet Tracer and Cisco IOS
- 3 Cisco 2911 routers, 2 Cisco 2960-24TT switches
- 4 PCs and 2 printers

## IP addressing

| Router | Interface | IP address | Prefix |
|---|---|---|---|
| G-ROUTER | G0/0 | 192.168.10.1 | /24 |
| G-ROUTER | G0/1 | 10.0.0.1 | /30 |
| ISP | G0/0 | 10.0.0.2 | /30 |
| ISP | G0/1 | 10.0.0.5 | /30 |
| N-ROUTER | G0/0 | 192.168.20.1 | /24 |
| N-ROUTER | G0/1 | 10.0.0.6 | /30 |

The LANs use /24 subnets; the WAN links use 10.0.0.0/30 and 10.0.0.4/30, each with two usable addresses.

## Static routing configuration

### Google Router

```text
ip route 192.168.20.0 255.255.255.0 10.0.0.2
ip route 10.0.0.4 255.255.255.252 10.0.0.2
```

### Isp Router

```text
ip route 192.168.10.0 255.255.255.0 10.0.0.1
ip route 192.168.20.0 255.255.255.0 10.0.0.6
```

### Netflix Router

```text
ip route 192.168.10.0 255.255.255.0 10.0.0.5
ip route 10.0.0.0 255.255.255.252 10.0.0.5
```

## Verification

**Result: Successful end-to-end connectivity from G-PC2 to 192.168.20.10.**

![Ping and traceroute verification](connectivity-verification.png)

- Ping: 4 sent, 4 received, 0% packet loss.
- Round-trip time: minimum 0 ms, maximum 1 ms, average 0 ms (simulated).
- TTL: 125.

### Traceroute results

| Hop | IP address | Device |
|---|---|---|
| 1 | 192.168.10.1 | G-ROUTER |
| 2 | 10.0.0.2 | ISP |
| 3 | 10.0.0.6 | N-ROUTER |
| 4 | 192.168.20.10 | Destination PC |

This test confirms the expected forwarding path and return traffic for the tested PC pair. Other endpoints and independently initiated reverse-direction tests are not documented.

## How to use

Download `enterprise-static-routing.pkt` and open it in Cisco Packet Tracer. The `configurations/` directory contains relevant interface and routing configuration excerpts, not complete running configurations.

## Skills demonstrated

IPv4 addressing, subnetting, point-to-point WAN links, Cisco IOS interface configuration, next-hop static routing and network design.

## Author

Mohamed Thaheer

IT Support | Networking | Aspiring Cloud & DevOps Engineer
