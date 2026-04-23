# Homelab Infrastructure Documentation

A professional infrastructure documentation site for a production-style homelab. Covers network architecture, VLAN design, firewall policies, monitoring stack, service catalog, storage layout, and operational runbooks.

**Live site:** Deploy via GitHub Pages (Settings > Pages > Source: main, folder: /)

## What's Documented

- Network architecture (two-subnet design, VLAN trunk topology)
- VLAN segmentation (802.1Q, 4 active VLANs with per-VLAN firewall policies)
- Firewall policy matrix (OPNsense, inter-VLAN access control)
- DNS architecture (Pi-hole > OPNsense Unbound > Internet)
- Monitoring stack (Prometheus, Grafana, Loki, Alloy, SNMP Exporter, Uptime Kuma)
- Self-hosted services catalog (Pi-hole, NPM, Cloudflare Tunnel, Minecraft, Portainer)
- Storage layout (NVMe + HDD tiered architecture)
- Common operational procedures (restart, backup, troubleshoot)

## Stack

Single-file static HTML with IBM Plex typography. No build tools, no frameworks, no dependencies. Deploys anywhere.

## About

Part of a larger homelab project: [github.com/gavin-michael/HomeLab-Server](https://github.com/gavin-michael/HomeLab-Server)

Built by [Gavin White](https://gavinwhite.dev) — CompTIA Security+ certified, studying for CCNA.
