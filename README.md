# vyos-s2s-vpn-lab

Site-to-Site-VPN zwischen zwei simulierten Firmenstandorten mit VyOS-Routern in VMware Workstation Pro.

## Worum es geht

Eine Firma hat zwei Standorte, die nur über das Internet verbunden sind. Damit Firmenverkehr dort nicht offen unterwegs ist, verbindet ein **Site-to-Site-VPN** die Router der beiden Standorte über einen verschlüsselten Tunnel. Für die Geräte wirkt es, als wären beide Standorte im selben Firmennetz.

## Was ist VyOS

VyOS ist ein kostenloses Router-Betriebssystem auf Basis von Debian Linux. Es übernimmt Routing, NAT, Firewall und VPN. Bedient wird es über die Kommandozeile, ähnlich wie ein Cisco-Router.

## Architektur

<img width="2360" height="1640" alt="Architektur-S2S-VPN (2)" src="https://github.com/user-attachments/assets/c55eb8cc-3265-4d36-9891-c49b002f2cff" />



## VMs

| Hostname | Rolle |
|---|---|
| RTR-ISP | Simuliertes Internet zwischen den Standorten |
| RTR-A | Router Standort A |
| RTR-B | Router Standort B |
| CLIENT-A | Testclient Standort A |
| CLIENT-B | Testclient Standort B |

## Zwei Tunnel im Vergleich

- **WireGuard:** modern, schlank und schnell. Ein Schlüsselpaar pro Router, wenige Einstellungen.
- **IPsec (IKEv2):** Standard in Firmen, von fast jeder Firewall unterstützt. Mehr Einstellungen, die auf beiden Seiten gleich sein müssen.

Beide Tunnel werden nacheinander aufgebaut, getestet und verglichen.
