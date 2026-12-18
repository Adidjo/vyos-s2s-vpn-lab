
## Umgebung

| Komponente | Wert |
|---|---|
| Host | Laptop, 16 GB RAM |
| Virtualisierung | VMware Workstation Pro |
| Router-Software | VyOS Stream 2026.11 |
| Client-Betriebssystem | Ubuntu Server 26.04 LTS |
| RAM-Bedarf Lab | 7 GB |

### VMs

| Hostname | Betriebssystem | vCPU | RAM | Disk | Rolle |
|---|---|---|---|---|---|
| RTR-ISP | VyOS Stream 2026.11 | 1 | 1 GB | 10 GB | Simuliertes Internet |
| RTR-A | VyOS Stream 2026.11 | 1 | 1 GB | 10 GB | Router Standort A |
| RTR-B | VyOS Stream 2026.11 | 1 | 1 GB | 10 GB | Router Standort B |
| CLIENT-A | Ubuntu Server 26.04 LTS | 1 | 2 GB | 20 GB | Testclient Standort A |
| CLIENT-B | Ubuntu Server 26.04 LTS | 1 | 2 GB | 20 GB | Testclient Standort B |

RTR-ISP verbindet die beiden Standorte wie ein Internetanbieter. Ohne VPN können sich die Standorte nicht erreichen.
