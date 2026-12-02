# Lessons Learned

Problems I ran into while building the lab, how I diagnosed them, and what I took away. Each one follows the same format: symptom, diagnosis, cause, fix, takeaway.

---

## 1. AdGuard Home DNS stopped resolving after a few days

**Symptom:** With the router pointed at AdGuard Home, every device on the network lost DNS after about three days. The container still showed as running with no errors in Docker.

**Diagnosis:** Because the container looked healthy, I ruled out the application first and focused on how it was attached to the network. Since DNS failing takes down every device at once, I treated it as a networking-layer problem and not an AdGuard configuration problem.

**Cause:** The failure was intermittent and only appeared after the container had been up for a while, which pointed at the container's network interface on the host and not at AdGuard itself.

**Fix:** Changed the Docker custom network type to ipvlan so AdGuard gets its own dedicated IP on the LAN. I then verified it three ways: `nslookup` against the new IP, the web UI, and DoH upstream tests. The router now uses AdGuard for all DNS, with 1.1.1.1 as a fallback.

**Takeaway:** A running container doesn't mean a working service. Always verify from the client side. Setting a fallback DNS server also means a failure degrades the network instead of taking it down.

---

## 2. Immich wouldn't start (`getaddrinfo ENOTFOUND`)

**Symptom:** The Immich server crashed on startup with `getaddrinfo ENOTFOUND` pointing at the Postgres container. The Redis container was running fine.

**Diagnosis:** Redis was healthy, so the problem was specific to Postgres and not the Immich server. I checked the Postgres container logs and found it was refusing to initialize, so there was nothing for Immich to connect to.

**Cause:** Two problems stacked on each other. The Postgres data folder was left in a broken state with only a stub directory, so `initdb` refused to start. And the Immich server was finding Postgres by container name, which failed once the database wasn't running.

**Fix:** Emptied the broken Postgres data directory so it could initialize cleanly. I then put the Immich server and Postgres on the LAN network with their own static IPs, so the connection no longer depended on container name resolution.

**Takeaway:** When one dependency works and another doesn't, compare the two to find the real fault. A failed first start can also leave bad state on disk that blocks every retry until you clean it up.

---

## 3. VPN couldn't reach a device it should have

**Symptom:** Connected over my WireGuard VPN, I couldn't reach one device on the home network.

**Diagnosis:** The tunnel was up and the hosts I had already allowed worked fine, so the VPN itself wasn't the problem. Only the one address failed, which pointed at the firewall.

**Cause:** My VPN firewall policy allows only specific hosts and blocks everything else, and the address I was trying to reach wasn't on the allow list.

**Fix:** Edited the allow rule to include that address. VPN clients are still limited to only what they need.

**Takeaway:** The default-deny policy worked as designed. Access problems on a locked-down network are usually an allow-list issue, so when I add a device I now check the firewall policy too.

---

## 4. Losing data and building a real backup chain

**Symptom:** I lost data once.

**What happened:** The loss taught me that having data in one place isn't protection, and that I needed a real backup process.

**Fix:** Built a backup chain. Writes land on cache and move to the storage pool. A scheduled nightly script (around 4:40 AM) uses rsync to copy the storage pool to a separate drive, and it writes a log each run so I can verify it worked. When I deploy a new service, like Immich, I add its data to the backup.

**Takeaway:** A copy on the same system isn't a backup. A backup you never verify is just a hope, which is why the script logs every run.
