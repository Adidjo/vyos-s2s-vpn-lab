## Ziel: RTR-A und RTR-B lassen nur zu, was für VPN, Internet und Verwaltung nötig ist. Alles andere wird verworfen.

## Schritte

| Teil | Inhalt |
|:----:|--------|
| 5a | Gruppen anlegen |
| 5b | Verkehr zum Router selbst filtern (input) |
| 5c | Verkehr durch den Router filtern (forward) |
| 5d | RTR-ISP absichern |
| 5e | Abnahme |

## Teil 5a – Gruppen anlegen

| Gruppe | Art | RTR-A | RTR-B |
|--------|-----|-------|-------|
| LAN-LOKAL | Netz | `10.1.1.0/24` | `10.2.2.0/24` |
| LAN-REMOTE | Netz | `10.2.2.0/24` | `10.1.1.0/24` |
| MGMT | Netz | `10.99.0.0/24` | `10.99.0.0/24` |
| VPN-PEER | Adresse | `203.0.113.2` | `198.51.100.2` |
| WIREGUARD | Port | `51820` | `51820` |
| IPSEC-IKE | Port | `500`, `4500` | `500`, `4500` |

1. Verbinde dich per SSH mit **RTR-A**:

   ```powershell
   ssh vyos@10.99.0.12
   ```
2. Konfigurationsmodus:

   ```text
   configure
   ```
3. Eigenes LAN:

   ```text
   set firewall group network-group LAN-LOKAL network 10.1.1.0/24
   ```
4. LAN am anderen Standort:

   ```text
   set firewall group network-group LAN-REMOTE network 10.2.2.0/24
   ```
5. Verwaltungsnetz:

   ```text
   set firewall group network-group MGMT network 10.99.0.0/24
   ```
6. Öffentliche Adresse der Gegenseite:

   ```text
   set firewall group address-group VPN-PEER address 203.0.113.2
   ```
7. WireGuard-Port:

   ```text
   set firewall group port-group WIREGUARD port 51820
   ```
8. IPsec-Port für den Schlüsselaustausch:

   ```text
   set firewall group port-group IPSEC-IKE port 500
   ```
9. IPsec-Port, wenn NAT dazwischen ist:

   ```text
   set firewall group port-group IPSEC-IKE port 4500
   ```
10. Übernehmen:

    ```text
    commit
    ```
11. Speichern:

    ```text
    save
    ```
12. Konfigurationsmodus verlassen:

    ```text
    exit
    ```
13. Verbinde dich per SSH mit **RTR-B**:

    ```powershell
    ssh vyos@10.99.0.13
    ```
14. Konfigurationsmodus:

    ```text
    configure
    ```
15. Eigenes LAN:

    ```text
    set firewall group network-group LAN-LOKAL network 10.2.2.0/24
    ```
16. LAN am anderen Standort:

    ```text
    set firewall group network-group LAN-REMOTE network 10.1.1.0/24
    ```
17. Verwaltungsnetz:

    ```text
    set firewall group network-group MGMT network 10.99.0.0/24
    ```
18. Öffentliche Adresse der Gegenseite:

    ```text
    set firewall group address-group VPN-PEER address 198.51.100.2
    ```
19. WireGuard-Port:

    ```text
    set firewall group port-group WIREGUARD port 51820
    ```
20. IPsec-Port für den Schlüsselaustausch:

    ```text
    set firewall group port-group IPSEC-IKE port 500
    ```
21. IPsec-Port, wenn NAT dazwischen ist:

    ```text
    set firewall group port-group IPSEC-IKE port 4500
    ```
22. Übernehmen:

    ```text
    commit
    ```
23. Speichern:

    ```text
    save
    ```
24. Konfigurationsmodus verlassen:

    ```text
    exit
    ```

**Prüfen:**

Gruppen anzeigen:

```text
show firewall group
```

> Werte wie in der Tabelle

<img width="498" height="230" alt="image" src="https://github.com/user-attachments/assets/f7f6337e-12dd-4c4c-97c9-d736ce7536c5" />

<img width="491" height="232" alt="image" src="https://github.com/user-attachments/assets/66307c42-a92e-4442-8c03-5ac30e9ab6e2" />

## Teil 5b – Verkehr zum Router selbst filtern (input)

| Regel | Was ist erlaubt | Warum |
|:-----:|-----------------|-------|
| 10 | Antworten auf bestehende Verbindungen | Was der Router selbst angefragt hat, muss zurückkommen dürfen |
| 20 | Ungültige Pakete werden verworfen | Pakete, die zu keiner sinnvollen Verbindung passen |
| 30 | Alles über das Loopback-Interface `lo` | Dienste auf dem Router sprechen intern miteinander |
| 40 | ICMP (Ping) | Für Fehlersuche und Tests |
| 50 | WireGuard (UDP 51820), nur vom VPN-PEER über `eth0` | Tunnelaufbau WireGuard |
| 60 | IKE (UDP 500, 4500), nur vom VPN-PEER über `eth0` | Schlüsselaustausch IPsec |
| 70 | ESP, nur vom VPN-PEER über `eth0` | Verschlüsselte IPsec-Pakete |
| 80 | SSH (TCP 22), nur aus MGMT über `eth2` | Verwaltung nur vom Laptop |
| 90 | DNS (Port 53), nur aus LAN-LOKAL über `eth1` | Namensauflösung für die Clients |
| default | drop | Alles andere wird verworfen |

1. Verbinde dich per SSH mit **RTR-A**:

   ```powershell
   ssh vyos@10.99.0.12
   ```
2. Konfigurationsmodus:

   ```text
   configure
   ```
3. Grundregel: Alles verwerfen, was nicht erlaubt ist:

   ```text
   set firewall ipv4 input filter default-action drop
   ```
4. **Regel 10 – Bestehende Verbindungen**

   ```text
   set firewall ipv4 input filter rule 10 action accept
   set firewall ipv4 input filter rule 10 state established
   set firewall ipv4 input filter rule 10 state related
   set firewall ipv4 input filter rule 10 description Bestehende-Verbindungen
   ```
5. **Regel 20 – Ungültige Pakete**

   ```text
   set firewall ipv4 input filter rule 20 action drop
   set firewall ipv4 input filter rule 20 state invalid
   set firewall ipv4 input filter rule 20 description Ungueltige-Pakete
   ```
6. **Regel 30 – Loopback**

   ```text
   set firewall ipv4 input filter rule 30 action accept
   set firewall ipv4 input filter rule 30 inbound-interface name lo
   set firewall ipv4 input filter rule 30 description Loopback
   ```
7. **Regel 40 – Ping**

   ```text
   set firewall ipv4 input filter rule 40 action accept
   set firewall ipv4 input filter rule 40 protocol icmp
   set firewall ipv4 input filter rule 40 description Ping
   ```
8. **Regel 50 – WireGuard**

   ```text
   set firewall ipv4 input filter rule 50 action accept
   set firewall ipv4 input filter rule 50 protocol udp
   set firewall ipv4 input filter rule 50 source group address-group VPN-PEER
   set firewall ipv4 input filter rule 50 destination group port-group WIREGUARD
   set firewall ipv4 input filter rule 50 inbound-interface name eth0
   set firewall ipv4 input filter rule 50 description WireGuard-vom-Peer
   ```
9. **Regel 60 – IPsec Schlüsselaustausch**

   ```text
   set firewall ipv4 input filter rule 60 action accept
   set firewall ipv4 input filter rule 60 protocol udp
   set firewall ipv4 input filter rule 60 source group address-group VPN-PEER
   set firewall ipv4 input filter rule 60 destination group port-group IPSEC-IKE
   set firewall ipv4 input filter rule 60 inbound-interface name eth0
   set firewall ipv4 input filter rule 60 description IKE-vom-Peer
   ```
10. **Regel 70 – IPsec ESP**

    ```text
    set firewall ipv4 input filter rule 70 action accept
    set firewall ipv4 input filter rule 70 protocol esp
    set firewall ipv4 input filter rule 70 source group address-group VPN-PEER
    set firewall ipv4 input filter rule 70 inbound-interface name eth0
    set firewall ipv4 input filter rule 70 description ESP-vom-Peer
    ```
11. **Regel 80 – SSH nur aus MGMT**

    ```text
    set firewall ipv4 input filter rule 80 action accept
    set firewall ipv4 input filter rule 80 protocol tcp
    set firewall ipv4 input filter rule 80 destination port 22
    set firewall ipv4 input filter rule 80 source group network-group MGMT
    set firewall ipv4 input filter rule 80 inbound-interface name eth2
    set firewall ipv4 input filter rule 80 description SSH-aus-MGMT
    ```
12. **Regel 90 – DNS für die Clients**

    ```text
    set firewall ipv4 input filter rule 90 action accept
    set firewall ipv4 input filter rule 90 protocol tcp_udp
    set firewall ipv4 input filter rule 90 destination port 53
    set firewall ipv4 input filter rule 90 source group network-group LAN-LOKAL
    set firewall ipv4 input filter rule 90 inbound-interface name eth1
    set firewall ipv4 input filter rule 90 description DNS-aus-LAN
    ```
13. Übernehmen:

    ```text
    commit
    ```
14. Speichern:

    ```text
    save
    ```
15. Konfigurationsmodus verlassen:

    ```text
    exit
    ```

**Nun das gleiche für RTR-B:**

16. Verbinde dich per SSH mit RTR-A:

    ```powershell
    ssh vyos@10.99.0.13
    ```
17. Konfigurationsmodus:

    ```text
    configure
    ```
18. Grundregel: Alles verwerfen, was nicht erlaubt ist:

    ```text
    set firewall ipv4 input filter default-action drop
    ```
19. **Regel 10 – Bestehende Verbindungen**

    ```text
    set firewall ipv4 input filter rule 10 action accept
    set firewall ipv4 input filter rule 10 state established
    set firewall ipv4 input filter rule 10 state related
    set firewall ipv4 input filter rule 10 description Bestehende-Verbindungen
    ```
20. **Regel 20 – Ungültige Pakete**

    ```text
    set firewall ipv4 input filter rule 20 action drop
    set firewall ipv4 input filter rule 20 state invalid
    set firewall ipv4 input filter rule 20 description Ungueltige-Pakete
    ```
21. **Regel 30 – Loopback**

    ```text
    set firewall ipv4 input filter rule 30 action accept
    set firewall ipv4 input filter rule 30 inbound-interface name lo
    set firewall ipv4 input filter rule 30 description Loopback
    ```
22. **Regel 40 – Ping**

    ```text
    set firewall ipv4 input filter rule 40 action accept
    set firewall ipv4 input filter rule 40 protocol icmp
    set firewall ipv4 input filter rule 40 description Ping
    ```
23. **Regel 50 – WireGuard**

    ```text
    set firewall ipv4 input filter rule 50 action accept
    set firewall ipv4 input filter rule 50 protocol udp
    set firewall ipv4 input filter rule 50 source group address-group VPN-PEER
    set firewall ipv4 input filter rule 50 destination group port-group WIREGUARD
    set firewall ipv4 input filter rule 50 inbound-interface name eth0
    set firewall ipv4 input filter rule 50 description WireGuard-vom-Peer
    ```
24. **Regel 60 – IPsec Schlüsselaustausch**

    ```text
    set firewall ipv4 input filter rule 60 action accept
    set firewall ipv4 input filter rule 60 protocol udp
    set firewall ipv4 input filter rule 60 source group address-group VPN-PEER
    set firewall ipv4 input filter rule 60 destination group port-group IPSEC-IKE
    set firewall ipv4 input filter rule 60 inbound-interface name eth0
    set firewall ipv4 input filter rule 60 description IKE-vom-Peer
    ```
25. **Regel 70 – IPsec ESP**

    ```text
    set firewall ipv4 input filter rule 70 action accept
    set firewall ipv4 input filter rule 70 protocol esp
    set firewall ipv4 input filter rule 70 source group address-group VPN-PEER
    set firewall ipv4 input filter rule 70 inbound-interface name eth0
    set firewall ipv4 input filter rule 70 description ESP-vom-Peer
    ```
26. **Regel 80 – SSH nur aus MGMT**

    ```text
    set firewall ipv4 input filter rule 80 action accept
    set firewall ipv4 input filter rule 80 protocol tcp
    set firewall ipv4 input filter rule 80 destination port 22
    set firewall ipv4 input filter rule 80 source group network-group MGMT
    set firewall ipv4 input filter rule 80 inbound-interface name eth2
    set firewall ipv4 input filter rule 80 description SSH-aus-MGMT
    ```
27. **Regel 90 – DNS für die Clients**

    ```text
    set firewall ipv4 input filter rule 90 action accept
    set firewall ipv4 input filter rule 90 protocol tcp_udp
    set firewall ipv4 input filter rule 90 destination port 53
    set firewall ipv4 input filter rule 90 source group network-group LAN-LOKAL
    set firewall ipv4 input filter rule 90 inbound-interface name eth1
    set firewall ipv4 input filter rule 90 description DNS-aus-LAN
    ```
28. Übernehmen:

    ```text
    commit
    ```
29. Speichern:

    ```text
    save
    ```
30. Konfigurationsmodus verlassen:

    ```text
    exit
    ```

## Teil 5c – Verkehr durch den Router filtern (forward)

| Regel | Was ist erlaubt | Warum |
|:-----:|-----------------|-------|
| 10 | Antworten auf bestehende Verbindungen | Antworten aus dem Internet und vom anderen Standort kommen zurück |
| 20 | Ungültige Pakete werden verworfen | Pakete, die zu keiner sinnvollen Verbindung passen |
| 30 | LAN-LOKAL → Internet (`eth1` → `eth0`) | Die Clients dürfen ins Internet |
| 40 | LAN-LOKAL → LAN-REMOTE | Der eigene Standort darf den anderen erreichen |
| 50 | LAN-REMOTE → LAN-LOKAL | Der andere Standort darf den eigenen erreichen |
| default | drop | Alles andere, auch LAN → MGMT, wird verworfen |

1. Verbinde dich per SSH mit **RTR-A**:

   ```powershell
   ssh vyos@10.99.0.12
   ```
2. Konfigurationsmodus:

   ```text
   configure
   ```
3. Grundregel: Alles verwerfen, was nicht erlaubt ist:

   ```text
   set firewall ipv4 forward filter default-action drop
   ```
4. **Regel 10 – Bestehende Verbindungen**

   ```text
   set firewall ipv4 forward filter rule 10 action accept
   set firewall ipv4 forward filter rule 10 state established
   set firewall ipv4 forward filter rule 10 state related
   set firewall ipv4 forward filter rule 10 description Bestehende-Verbindungen
   ```
5. **Regel 20 – Ungültige Pakete**

   ```text
   set firewall ipv4 forward filter rule 20 action drop
   set firewall ipv4 forward filter rule 20 state invalid
   set firewall ipv4 forward filter rule 20 description Ungueltige-Pakete
   ```
6. **Regel 30 – LAN ins Internet**

   ```text
   set firewall ipv4 forward filter rule 30 action accept
   set firewall ipv4 forward filter rule 30 source group network-group LAN-LOKAL
   set firewall ipv4 forward filter rule 30 inbound-interface name eth1
   set firewall ipv4 forward filter rule 30 outbound-interface name eth0
   set firewall ipv4 forward filter rule 30 description LAN-ins-Internet
   ```
7. **Regel 40 – Eigener Standort zum anderen Standort**

   ```text
   set firewall ipv4 forward filter rule 40 action accept
   set firewall ipv4 forward filter rule 40 source group network-group LAN-LOKAL
   set firewall ipv4 forward filter rule 40 destination group network-group LAN-REMOTE
   set firewall ipv4 forward filter rule 40 description LAN-zu-anderem-Standort
   ```
8. **Regel 50 – Anderer Standort zum eigenen Standort**

   ```text
   set firewall ipv4 forward filter rule 50 action accept
   set firewall ipv4 forward filter rule 50 source group network-group LAN-REMOTE
   set firewall ipv4 forward filter rule 50 destination group network-group LAN-LOKAL
   set firewall ipv4 forward filter rule 50 description Anderer-Standort-zu-LAN
   ```
9. Übernehmen:

   ```text
   commit
   ```
10. Speichern:

    ```text
    save
    ```
11. Konfigurationsmodus verlassen:

    ```text
    exit
    ```
12. Nun für **RTR-B**

    ```powershell
    ssh vyos@10.99.0.13
    ```
13. Konfigurationsmodus:

    ```text
    configure
    ```
14. Grundregel: Alles verwerfen, was nicht erlaubt ist:

    ```text
    set firewall ipv4 forward filter default-action drop
    ```
15. **Regel 10 – Bestehende Verbindungen**

    ```text
    set firewall ipv4 forward filter rule 10 action accept
    set firewall ipv4 forward filter rule 10 state established
    set firewall ipv4 forward filter rule 10 state related
    set firewall ipv4 forward filter rule 10 description Bestehende-Verbindungen
    ```
16. **Regel 20 – Ungültige Pakete**

    ```text
    set firewall ipv4 forward filter rule 20 action drop
    set firewall ipv4 forward filter rule 20 state invalid
    set firewall ipv4 forward filter rule 20 description Ungueltige-Pakete
    ```
17. **Regel 30 – LAN ins Internet**

    ```text
    set firewall ipv4 forward filter rule 30 action accept
    set firewall ipv4 forward filter rule 30 source group network-group LAN-LOKAL
    set firewall ipv4 forward filter rule 30 inbound-interface name eth1
    set firewall ipv4 forward filter rule 30 outbound-interface name eth0
    set firewall ipv4 forward filter rule 30 description LAN-ins-Internet
    ```
18. **Regel 40 – Eigener Standort zum anderen Standort**

    ```text
    set firewall ipv4 forward filter rule 40 action accept
    set firewall ipv4 forward filter rule 40 source group network-group LAN-LOKAL
    set firewall ipv4 forward filter rule 40 destination group network-group LAN-REMOTE
    set firewall ipv4 forward filter rule 40 description LAN-zu-anderem-Standort
    ```
19. **Regel 50 – Anderer Standort zum eigenen Standort**

    ```text
    set firewall ipv4 forward filter rule 50 action accept
    set firewall ipv4 forward filter rule 50 source group network-group LAN-REMOTE
    set firewall ipv4 forward filter rule 50 destination group network-group LAN-LOKAL
    set firewall ipv4 forward filter rule 50 description Anderer-Standort-zu-LAN
    ```
20. Übernehmen:

    ```text
    commit
    ```
21. Speichern:

    ```text
    save
    ```
22. Konfigurationsmodus verlassen:

    ```text
    exit
    ```

## Teil 5d – RTR-ISP absichern

**Regeln für den Router selbst (input):**

| Regel | Was ist erlaubt | Warum |
|:-----:|-----------------|-------|
| 10 | Antworten auf bestehende Verbindungen | Was RTR-ISP selbst angefragt hat, kommt zurück |
| 20 | Ungültige Pakete werden verworfen | Pakete ohne passende Verbindung |
| 30 | Loopback | Interne Dienste |
| 40 | ICMP (Ping) | Fehlersuche und Tests |
| 50 | SSH, nur aus MGMT über `eth3` | Verwaltung nur vom Laptop |
| 60 | DNS, nur aus WAN-NETZE | RTR-A und RTR-B fragen RTR-ISP nach Namen |
| 70 | DHCP-Antworten über `eth0` | RTR-ISP bekommt seine Adresse im NAT-Netz per DHCP |
| default | drop | Alles andere |

**Regeln für den Verkehr durch den Router (forward):**

| Regel | Was ist erlaubt | Warum |
|:-----:|-----------------|-------|
| 10 | Antworten auf bestehende Verbindungen | Antworten aus dem echten Internet |
| 20 | Ungültige Pakete werden verworfen | Pakete ohne passende Verbindung |
| 30 | WAN-NETZE → echtes Internet (`eth0`) | Die Standorte kommen ins Internet |
| 40 | WAN-NETZE ↔ WAN-NETZE | Die Standorte erreichen sich gegenseitig, darüber läuft der Tunnel |
| default | drop | Alles andere, auch WAN → MGMT |

1. Verbinde dich per SSH mit **RTR-ISP**:

   ```powershell
   ssh vyos@10.99.0.11
   ```
2. Konfigurationsmodus:

   ```text
   configure
   ```
3. Netz von Standort A:

   ```text
   set firewall group network-group WAN-NETZE network 198.51.100.0/24
   ```
4. Netz von Standort B:

   ```text
   set firewall group network-group WAN-NETZE network 203.0.113.0/24
   ```
5. Verwaltungsnetz:

   ```text
   set firewall group network-group MGMT network 10.99.0.0/24
   ```

**Input**

6. ```text
   set firewall ipv4 input filter default-action drop
   ```
7. **Regel 10 – Bestehende Verbindungen**

   ```text
   set firewall ipv4 input filter rule 10 action accept
   set firewall ipv4 input filter rule 10 state established
   set firewall ipv4 input filter rule 10 state related
   set firewall ipv4 input filter rule 10 description Bestehende-Verbindungen
   ```
8. **Regel 20 – Ungültige Pakete**

   ```text
   set firewall ipv4 input filter rule 20 action drop
   set firewall ipv4 input filter rule 20 state invalid
   set firewall ipv4 input filter rule 20 description Ungueltige-Pakete
   ```
9. **Regel 30 – Loopback**

   ```text
   set firewall ipv4 input filter rule 30 action accept
   set firewall ipv4 input filter rule 30 inbound-interface name lo
   set firewall ipv4 input filter rule 30 description Loopback
   ```
10. **Regel 40 – Ping**

    ```text
    set firewall ipv4 input filter rule 40 action accept
    set firewall ipv4 input filter rule 40 protocol icmp
    set firewall ipv4 input filter rule 40 description Ping
    ```
11. **Regel 50 – SSH nur aus MGMT**

    ```text
    set firewall ipv4 input filter rule 50 action accept
    set firewall ipv4 input filter rule 50 protocol tcp
    set firewall ipv4 input filter rule 50 destination port 22
    set firewall ipv4 input filter rule 50 source group network-group MGMT
    set firewall ipv4 input filter rule 50 inbound-interface name eth3
    set firewall ipv4 input filter rule 50 description SSH-aus-MGMT
    ```
12. **Regel 60 – DNS für die Standorte**

    ```text
    set firewall ipv4 input filter rule 60 action accept
    set firewall ipv4 input filter rule 60 protocol tcp_udp
    set firewall ipv4 input filter rule 60 destination port 53
    set firewall ipv4 input filter rule 60 source group network-group WAN-NETZE
    set firewall ipv4 input filter rule 60 description DNS-aus-WAN
    ```
13. **Regel 70 – DHCP im NAT-Netz**

    ```text
    set firewall ipv4 input filter rule 70 action accept
    set firewall ipv4 input filter rule 70 protocol udp
    set firewall ipv4 input filter rule 70 source port 67
    set firewall ipv4 input filter rule 70 destination port 68
    set firewall ipv4 input filter rule 70 inbound-interface name eth0
    set firewall ipv4 input filter rule 70 description DHCP-Uplink
    ```

**Forward**

14. ```text
    set firewall ipv4 forward filter default-action drop
    ```
15. **Regel 10 – Bestehende Verbindungen**

    ```text
    set firewall ipv4 forward filter rule 10 action accept
    set firewall ipv4 forward filter rule 10 state established
    set firewall ipv4 forward filter rule 10 state related
    set firewall ipv4 forward filter rule 10 description Bestehende-Verbindungen
    ```
16. **Regel 20 – Ungültige Pakete**

    ```text
    set firewall ipv4 forward filter rule 20 action drop
    set firewall ipv4 forward filter rule 20 state invalid
    set firewall ipv4 forward filter rule 20 description Ungueltige-Pakete
    ```
17. **Regel 30 – Standorte ins echte Internet**

    ```text
    set firewall ipv4 forward filter rule 30 action accept
    set firewall ipv4 forward filter rule 30 source group network-group WAN-NETZE
    set firewall ipv4 forward filter rule 30 outbound-interface name eth0
    set firewall ipv4 forward filter rule 30 description WAN-ins-Internet
    ```
18. **Regel 40 – Standorte untereinander**

    ```text
    set firewall ipv4 forward filter rule 40 action accept
    set firewall ipv4 forward filter rule 40 source group network-group WAN-NETZE
    set firewall ipv4 forward filter rule 40 destination group network-group WAN-NETZE
    set firewall ipv4 forward filter rule 40 description WAN-zu-WAN
    ```
19. Übernehmen mit 5 Minuten Bedenkzeit:

    ```text
    commit-confirm 5
    ```
20. Öffne im Windows-Terminal einen neuen Tab (<kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>T</kbd>).
21. Melde dich im neuen Tab neu an:

    ```powershell
    ssh vyos@10.99.0.11
    ```
22. Klappt die Anmeldung, wechselst du zurück in den ersten Tab und bestätigst 💻:

    ```text
    confirm
    ```

    Klappt sie nicht, tust du nichts. Nach 5 Minuten lädt RTR-ISP die alte Konfiguration.
23. Speichern:

    ```text
    save
    ```
24. Konfigurationsmodus verlassen:

    ```text
    exit
    ```

## Teil 5e – Abnahme

- [ ] Der IPsec-Tunnel läuft weiter, CLIENT-A erreicht CLIENT-B
- [ ] Beide Clients erreichen das Internet und lösen Namen auf
- [ ] SSH von RTR-ISP auf die WAN-Adresse von RTR-A wird blockiert
- [ ] SSH von CLIENT-A auf RTR-A wird blockiert
- [ ] CLIENT-A erreicht fremde Adressen im MGMT-Netz nicht
- [ ] SSH vom Laptop auf alle drei Router funktioniert
