# Architecture

## Network Diagram
[Client devices]

|

| DNS queries (port 53)

v

[Pi-hole @ 192.168.1.102]   <-- Ubuntu Server VM (Bridged)

|

| Filtered DNS forwarding

v

[Upstream DNS: 8.8.8.8 / 1.1.1.1]

|

v

[Internet]

## Components
- **VM**: VirtualBox, Bridged Adapter, static-ish DHCP lease from router
- **Pi-hole**: Docker container, listens on port 53 (DNS) and port 80 (web UI)
- **Volumes**: config persisted on VM disk, survives container restarts

## DNS Flow
1. Device sends DNS query to 192.168.1.102:53
2. Pi-hole checks query against blocklist
3. If blocked → returns 0.0.0.0 (ad not loaded)
4. If allowed → forwards to upstream DNS (8.8.8.8)
