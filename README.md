# Packet Tracer Lab: Connect to a Web Server

Observe how packets travel across the Internet using IP addresses: verify connectivity to a web server with `ping`, then open its web page from a web client.

**Tools:** Cisco Packet Tracer · **Topics:** IP addressing, ICMP (ping), ARP, TTL, HTTP

---

## Objective

Observe how packets are sent across the Internet using IP addresses.

## Topology

- Source host: **PC0**
- Destination: web server at `172.33.100.50`

![Topology](screenshots/01-topology.png)

---

## Step-by-step guide

### Part 1: Verify connectivity to the web server

1. Click **PC0** → **Desktop** tab → **Command Prompt**.
2. Ping the web server:
   ```
   PC> ping 172.33.100.50
   ```
3. Check that `Reply from 172.33.100.50` appears.
4. Close only the Command Prompt window (the **x**). Leave the PC0 window open.

![Ping result](screenshots/02-ping.png)

### Part 2: Connect to the web server with the web client

1. On PC0, **Desktop** tab → **Web Browser**.
2. Enter `172.33.100.50` in the URL box and click **Go**.
3. The web client connects to the server by IP address and opens the page.

![Web page loaded](screenshots/03-web-page.png)

---

## Reading the ping output

| Output | Meaning |
|---|---|
| `Reply from 172.33.100.50` | The server answered (ICMP Echo reply), so connectivity works |
| `bytes=32` | Size of the data sent |
| `time=0ms` | Round-trip time (0 ms in simulation) |
| `TTL=127` | Time to Live remaining on arrival. The starting value of 128 is reduced by 1 at each router, so the packet crossed one router |
| `Request timed out` | No reply in time. Often the first reply, while devices load and ARP resolves the MAC address |
| `Sent / Received / Lost` | Number of packets sent, answered, and lost, with the loss percentage |

## Question

**What messages did you see after the web page finished loading?**

> Answer: _(write the message shown on the web page here)_

## What I learned

- `ping` uses ICMP Echo request/reply to test reachability
- The first ping can time out because ARP must resolve the destination MAC address first
- TTL decreases by 1 at each router
- A web page can be requested directly by IP address over HTTP, without DNS, when the address is already known

## Files

```
.
├── README.md
├── connect-to-web-server.pka    # Packet Tracer activity file
└── screenshots/
    ├── 01-topology.png
    ├── 02-ping.png
    └── 03-web-page.png
```

## Source

Based on the Cisco Networking Academy Packet Tracer activity *Connect to a Web Server*.
