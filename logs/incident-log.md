# Incident Log

Format mỗi entry:
---
**Date**: YYYY-MM-DD
**Symptom**: mô tả triệu chứng
**Debug steps**: mình đã làm gì để tìm nguyên nhân
**Root cause**: nguyên nhân thật sự
**Fix**: cách giải quyết
**Lesson**: rút ra điều gì
---

---
**Date**: 2026-06-23

**Symptom**: DNS queries from the host machine to Pi-hole (`192.168.1.102:53`) timed out completely, even though the container was running healthy and port 53 was already bound.

**Debug steps**:
1. Checked `docker ps` → the container was healthy and the port binding was correct.
2. Ran `dig @127.0.0.1` from inside the VM → worked successfully, Pi-hole responded normally.
3. Ran `dig @192.168.1.102` from inside the VM → timed out → the issue was not related to Windows Firewall.
4. Tested with a Python UDP server instead of Pi-hole → packets from the host were received successfully → network connectivity was OK.
5. Conclusion: Docker bridge network proxy was dropping UDP packets before forwarding them into the container.

**Root cause**: Docker was using `docker-proxy` to forward the port, but the proxy did not handle UDP traffic reliably on Linux when using port 53.

**Fix**: Switched to `network_mode: host` in `docker-compose.yml`. This allows the container to bind directly to the VM’s network interface and bypass Docker proxy completely.

**Lesson**: For DNS workloads, which rely heavily on UDP, `network_mode: host` is more stable than regular Docker port mapping. Docker bridge port forwarding can be unreliable with UDP traffic, especially on port 53.
---
