# vyos-s2s-vpn-lab

Site-to-Site-VPN zwischen zwei simulierten Firmenstandorten mit VyOS-Routern in VMware Workstation Pro. Die Standorte werden einmal per **WireGuard** und einmal per **IPsec (IKEv2)** verbunden und anschliessend verglichen.

## Ziel

- Zwei Standorte (Site A und Site B) mit eigenem LAN aufbauen
- Ein simuliertes Internet zwischen den Standorten bereitstellen
- Die LANs über einen verschlüsselten Tunnel verbinden
- WireGuard und IPsec umsetzen, testen und dokumentieren

## Topologie

```
                    [ Host / echtes Internet ]
                              |
                         VMnet8 (NAT)
                              |
                       +-------------+
                       |  vyos-isp   |   simuliertes Internet
                       +-------------+
                      /               \
          VMnet2 (WAN-A)             VMnet3 (WAN-B)
          198.51.100.0/30            203.0.113.0/30
                    /                   \
          +--------------+         +--------------+
          | vyos-site-a  |=========| vyos-site-b  |
          +--------------+   VPN   +--------------+
                 |                        |
          VMnet4 (LAN-A)           VMnet5 (LAN-B)
          10.10.10.0/24            10.20.20.0/24
                 |                        |
            [ client-a ]             [ client-b ]
```

## IP-Plan

| Netz | Subnetz | Adressen |
| --- | --- | --- |
| WAN-A | 198.51.100.0/30 | ISP .1 / Site A .2 |
| WAN-B | 203.0.113.0/30 | ISP .1 / Site B .2 |
| LAN-A | 10.10.10.0/24 | Router .1 / Client .10 |
| LAN-B | 10.20.20.0/24 | Router .1 / Client .10 |
| WireGuard-Tunnel | 172.16.0.0/30 | Site A .1 / Site B .2 |
| IPsec-VTI | 172.16.1.0/30 | Site A .1 / Site B .2 |

## Virtuelle Maschinen

| VM | Betriebssystem | vCPU | RAM | Disk | Netzwerkadapter |
| --- | --- | --- | --- | --- | --- |
| vyos-isp | VyOS | 1 | 1 GB | 10 GB | VMnet8, VMnet2, VMnet3 |
| vyos-site-a | VyOS | 1 | 1 GB | 10 GB | VMnet2, VMnet4 |
| vyos-site-b | VyOS | 1 | 1 GB | 10 GB | VMnet3, VMnet5 |
| client-a | Debian (ohne GUI) | 1 | 1 GB | 10 GB | VMnet4 |
| client-b | Debian (ohne GUI) | 1 | 1 GB | 10 GB | VMnet5 |

Gesamtbedarf: rund 5 GB RAM. Auf einem Laptop mit 16 GB bleibt genug Reserve für das Host-System.

## Teilprojekte

- [ ] **TP0 – Planung:** Topologie, IP-Plan und Namenskonzept festlegen
- [ ] **TP1 – Lab-Infrastruktur:** VMnets anlegen, VMs erstellen, VyOS und Debian installieren
- [ ] **TP2 – Grundnetz:** Interfaces, statisches Routing, NAT und Internetzugang über vyos-isp
- [ ] **TP3 – WireGuard:** Schlüssel erzeugen, Tunnel aufbauen, Routen zwischen den LANs setzen
- [ ] **TP4 – IPsec:** Route-based VPN mit VTI, IKEv2 und Pre-Shared-Key
- [ ] **TP5 – Firewall:** Zugriffe auf WAN und Tunnel einschränken, nur benötigte Ports öffnen
- [ ] **TP6 – Tests und Vergleich:** Ping, Traceroute, iperf3, Paketmitschnitt mit Wireshark, Vergleich WireGuard vs. IPsec
- [ ] **TP7 – Erweiterungen (optional):** OSPF über den Tunnel, Failover zwischen WireGuard und IPsec

## Repository-Struktur

```
vyos-s2s-vpn-lab/
├── README.md
├── docs/
│   ├── topologie.md
│   ├── ip-plan.md
│   └── screenshots/
├── configs/
│   ├── vyos-isp/
│   ├── vyos-site-a/
│   │   ├── base.conf
│   │   ├── wireguard.conf
│   │   └── ipsec.conf
│   └── vyos-site-b/
│       ├── base.conf
│       ├── wireguard.conf
│       └── ipsec.conf
└── tests/
    └── testprotokoll.md
```

Die Konfigurationen werden als VyOS-`set`-Befehle abgelegt (`show configuration commands`).

## Voraussetzungen

- VMware Workstation Pro
- Laptop mit mindestens 16 GB RAM
- VyOS-ISO (VyOS Stream oder Rolling Release)
- Debian-Netinstall-ISO für die Clients

## Sicherheitshinweis

Private WireGuard-Schlüssel und IPsec-Pre-Shared-Keys werden **nicht** ins Repository eingecheckt. In den Konfigurationsdateien stehen Platzhalter wie `<PRIVATE_KEY_SITE_A>` oder `<PSK>`.

## Status

Projekt in Planung.
