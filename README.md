# Home Lab Portfolio

A self-hosted home lab I built to learn systems, networking, and security by doing. Everything here is something I set up, broke, and fixed myself. Each section links to a deeper write-up in `/docs`.

**Goal:** get hands-on with the infrastructure and security tooling used in real environments: network segmentation, identity, firewalls, VPN, monitoring, and backups.

## Architecture

```mermaid
flowchart TD
    Internet --> GW["UniFi Dream Machine Pro - Gateway and Firewall"]

    GW --> Main["Main VLAN - computers, phones, servers"]
    GW --> IoT["IoT VLAN - 2.4 GHz devices"]
    GW --> Cam["Camera VLAN"]
    IoT -. "blocked by firewall rule" .-> Main
    GW -. "WireGuard VPN" .-> Remote["Remote Client"]

    GW -->|"all DNS queries"| DNS["AdGuard Home - local DNS and ad blocking"]
    DNS -->|"fallback"| CF["1.1.1.1"]
    DNS -->|"local hostnames resolve to"| NPM["Nginx Proxy Manager - local HTTPS"]
    NPM --> Unraid["Unraid Server - Docker and storage"]
    Unraid --> Apps["Immich, Uptime Kuma, web apps"]
    Unraid --> Backup["Nightly backup drive"]
```

## What's Running

| Area | Tools | What I did |
|------|-------|------------|
| Server & containers | Unraid, Docker | Run all self-hosted services as Docker containers on Unraid, with each service on its own IP where needed |
| Networking | UniFi Dream Machine Pro, FortiGate 60F | Designed and implemented network segmentation with separate VLANs for cameras, IoT devices, and trusted devices. Separated Wi-Fi by use case: a dedicated 2.4 GHz network for IoT devices and 5 GHz for newer devices like my Mac and phones, etc. Wrote inter-VLAN firewall rules so a compromised IoT device can't reach the main network. |
| DNS | AdGuard Home | Local DNS with its own IP on the LAN (ipvlan), custom rewrites for local hostnames |
| Reverse proxy | Nginx Proxy Manager, mkcert | Friendly local hostnames with locally trusted HTTPS certificates |
| Remote access | WireGuard, Tailscale, Cloudflare Tunnel + Access | Gateway-hosted WireGuard VPN with firewall rules limiting what VPN clients can reach. Set up Cloudflare Tunnel with Cloudflare Access and Google SSO in front of a test website to learn how Cloudflare integrates with Google authentication. |
| Identity | Windows Server 2025, Active Directory | Built an Active Directory domain on Windows Server 2025 as a test environment. Set up users and tested Group Policy (GPO) behavior. |
| Monitoring | Uptime Kuma | Uptime monitoring for home lab services, with notifications configured so I'm alerted when something goes down |
| Photos | Immich | Self-hosted photo library with phone auto-upload |
| Storage & backup | Unraid, UGREEN NAS | Nightly scripted rsync from the storage pool to a separate backup drive |

## Projects

- **DishDate**: restaurant-matching web app for two people (Next.js, React, Tailwind, Prisma, PostgreSQL, Docker). Includes login sessions, synced swipes, and elimination rounds. *Status: working, still adding features.*
- **House Info Site**: local Next.js site tracking utilities, propane fills, and contract dates. *Status: in progress.*

## Documentation (In progress)

- [Network & firewall](docs/network.md)
- [Identity (Active Directory)](docs/identity.md)
- [Services](docs/services.md)
- [Remote access](docs/remote-access.md)
- [Backups](docs/backup.md)
- [Lessons learned](docs/lessons-learned.md)

## Lessons Learned

A few problems I troubleshot along the way (details in `docs/lessons-learned.md`):

- **AdGuard Home DNS stopped resolving after a few days.** Fixed by moving the container to an ipvlan network with its own IP, then verifying with `nslookup` and upstream DoH tests.
- **Immich failed to start (`getaddrinfo ENOTFOUND`).** Traced it to the Postgres container's name resolution and a broken data directory, then rebuilt it.
- **VPN couldn't reach a device it should have.** My WireGuard firewall policy only allowed specific IP ranges, and the address I was trying to reach wasn't in them. I found the blocking rule and edited it, keeping the VPN restricted to only what it needs.
- **Lost data once, so I designed a real backup chain.** Writes go from cache to the storage pool, then a nightly script copies everything to a separate drive. I also made sure every new service, like Immich, is included in the backup.

## About Me

IT professional working toward systems administration and security roles. This lab is where I practice the skills I want to use full time.

[LinkedIn](https://www.linkedin.com/in/caden-rice404/)
