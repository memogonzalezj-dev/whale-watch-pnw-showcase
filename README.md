# Whale Watch PNW | Product Case Study & Architecture

<p>
  <img src="https://hollowfieldco.com/whalewatch/assets/icon.png" alt="Whale Watch PNW icon" width="72" align="left" hspace="14" />
  <strong>Real-time Salish Sea and Puget Sound cetacean sightings for iPhone and Apple Watch. Species and drive-radius push alerts powered by the Acartia marine sighting network, grown organically to 2,000+ PNW users.</strong><br/>
  <a href="https://hollowfieldco.com/whalewatch/">Product Page</a> ·
  <a href="https://apps.apple.com/app/id6777761750">Download on the App Store</a> ·
  <a href="https://hollowfieldco.com/about/">Built by Guillermo Gonzalez Jimenez</a>
</p>

<br clear="left"/>

> **Note:** Source code for Whale Watch PNW is private. This repository documents the product problem, real-time ingestion and notification architecture, and growth learnings.

---

### Product Problem

Shore-based whale watchers in the Salish Sea had to constantly refresh noisy social media groups to catch brief windows when orcas, humpbacks, or gray whales passed nearby shorelines.

**Product goal:** Replace manual feed-checking with quiet, high-signal push alerts filtered strictly by the species a user cares about and how far they are willing to drive.

---

### Real-Time Ingestion & Alert Architecture

```mermaid
flowchart LR
    A["Acartia Marine Sighting Network"] --> B["Backend Polling & Deduplication Service"]
    B --> C["Geospatial Radius & Species Filter Engine"]
    C --> D["APNs Push Notifications"]
    D --> E["iPhone App & Apple Watch Companion"]
```

---

### Product & Growth Highlights

- **2,000+ Organic Users:** Grown entirely through word of mouth in Pacific Northwest coastal communities with zero paid acquisition.
- **Zero-Noise UX:** Users configure home shore (or live location), species preferences, and exact driving radius once, eliminating notification fatigue.
- **100% Free & Privacy-First:** No login, no ads, and no third-party tracking SDKs, supported by an optional in-app tip jar.

---

[Explore Whale Watch PNW](https://hollowfieldco.com/whalewatch/) · [Guillermo's AI PM Profile](https://hollowfieldco.com/about/)
