## Ziel: Beide Tunnel laufen gleichzeitig. IPsec ist der Hauptweg, WireGuard die Reserve. Fällt IPsec aus, schaltet OSPF in wenigen Sekunden automatisch auf WireGuard um.

| Tunnel | Interface | Kosten | Rolle |
|--------|-----------|:------:|-------|
| IPsec | `vti1` | 10 | Hauptweg |
| WireGuard | `wg0` | 100 | Reserve |

## Schritte

| Teil | Inhalt |
|:----:|--------|
| 7a | OSPF über IPsec einrichten |
| 7b | Statische Routen entfernen |
| 7c | WireGuard als Reserveweg dazuschalten |
| 7d | Failover testen |
| 7e | Abnahme |

## Teil 7a – OSPF über IPsec einrichten

| Einstellung | Bedeutung |
|-------------|-----------|
| `router-id` | Eindeutiger Name des Routers in OSPF. Wir nehmen die MGMT-Adresse |
| `interface vti1 area 0` | OSPF spricht über `vti1` mit dem Nachbarn |
| `network point-to-point` | Am anderen Ende des Tunnels ist genau ein Router |
| `cost 10` | Kosten dieses Wegs |
| `hello-interval 1` / `dead-interval 4` | Jede Sekunde ein Hallo, nach 4 Sekunden ohne Hallo gilt der Weg als tot |
| `interface eth1 area 0` + `passive` | Das eigene LAN wird dem Nachbarn gemeldet, aber im LAN selbst spricht OSPF mit niemandem |

1. Verbinde dich per SSH mit **RTR-A**:

   ```powershell
   ssh vyos@10.99.0.12
   ```
2. Konfigurationsmodus:

   ```text
   configure
   ```

**Firewall**

3. Gruppe mit beiden Tunnel-Interfaces:

   ```text
   set firewall group interface-group TUNNEL interface vti1
   set firewall group interface-group TUNNEL interface wg0
   ```
4. OSPF aus den Tunneln erlauben:

   ```text
   set firewall ipv4 input filter rule 100 action accept
   set firewall ipv4 input filter rule 100 protocol ospf
   set firewall ipv4 input filter rule 100 inbound-interface group TUNNEL
   set firewall ipv4 input filter rule 100 description OSPF-aus-Tunnel
   ```

**OSPF**

5. Name des Routers in OSPF:

   ```text
   set protocols ospf parameters router-id 10.99.0.12
   ```
6. OSPF über den IPsec-Tunnel:

   ```text
   set protocols ospf interface vti1 area 0
   set protocols ospf interface vti1 network point-to-point
   set protocols ospf interface vti1 cost 10
   set protocols ospf interface vti1 hello-interval 1
   set protocols ospf interface vti1 dead-interval 4
   ```
7. Eigenes LAN melden:

   ```text
   set protocols ospf interface eth1 area 0
   ```
8. Im LAN selbst kein OSPF sprechen:

   ```text
   set protocols ospf interface eth1 passive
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

**Nun für RTR-B**

12. Verbinde dich per SSH mit **RTR-B**:

    ```powershell
    ssh vyos@10.99.0.13
    ```
13. Konfigurationsmodus:

    ```text
    configure
    ```

**Firewall**

14. Gruppe mit beiden Tunnel-Interfaces:

    ```text
    set firewall group interface-group TUNNEL interface vti1
    set firewall group interface-group TUNNEL interface wg0
    ```
15. OSPF aus den Tunneln erlauben:

    ```text
    set firewall ipv4 input filter rule 100 action accept
    set firewall ipv4 input filter rule 100 protocol ospf
    set firewall ipv4 input filter rule 100 inbound-interface group TUNNEL
    set firewall ipv4 input filter rule 100 description OSPF-aus-Tunnel
    ```

**OSPF**

16. Name des Routers in OSPF:

    ```text
    set protocols ospf parameters router-id 10.99.0.13
    ```
17. OSPF über den IPsec-Tunnel:

    ```text
    set protocols ospf interface vti1 area 0
    set protocols ospf interface vti1 network point-to-point
    set protocols ospf interface vti1 cost 10
    set protocols ospf interface vti1 hello-interval 1
    set protocols ospf interface vti1 dead-interval 4
    ```
18. Eigenes LAN melden:

    ```text
    set protocols ospf interface eth1 area 0
    ```
19. Im LAN selbst kein OSPF sprechen:

    ```text
    set protocols ospf interface eth1 passive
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

## Teil 7b – Statische Routen entfernen

1. Verbinde dich per SSH mit **RTR-A**:

   ```powershell
   ssh vyos@10.99.0.12
   ```
2. Konfigurationsmodus:

   ```text
   configure
   ```
3. Statische Route zu LAN-B löschen (über `vti1` und über `wg0`):

   ```text
   delete protocols static route 10.2.2.0/24
   ```
4. Übernehmen:

   ```text
   commit
   ```
5. Speichern:

   ```text
   save
   ```
6. Konfigurationsmodus verlassen:

   ```text
   exit
   ```
7. Verbinde dich per SSH mit **RTR-B**:

   ```powershell
   ssh vyos@10.99.0.13
   ```
8. Konfigurationsmodus:

   ```text
   configure
   ```
9. Statische Route zu LAN-A löschen:

   ```text
   delete protocols static route 10.1.1.0/24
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

## Teil 7c – WireGuard als Reserveweg dazuschalten

1. Verbinde dich per SSH mit **RTR-A**:

   ```powershell
   ssh vyos@10.99.0.12
   ```
2. Konfigurationsmodus:

   ```text
   configure
   ```
3. `wg0` wieder einschalten:

   ```text
   delete interfaces wireguard wg0 disable
   ```
4. OSPF-Hallo darf durch den WireGuard-Tunnel:

   ```text
   set interfaces wireguard wg0 peer RTR-B allowed-ips 224.0.0.5/32
   ```
5. OSPF über den WireGuard-Tunnel:

   ```text
   set protocols ospf interface wg0 area 0
   set protocols ospf interface wg0 network point-to-point
   ```
6. Hohe Kosten, damit `wg0` nur Reserve ist:

   ```text
   set protocols ospf interface wg0 cost 100
   set protocols ospf interface wg0 hello-interval 1
   set protocols ospf interface wg0 dead-interval 4
   ```
7. Übernehmen:

   ```text
   commit
   ```
8. Speichern:

   ```text
   save
   ```
9. Konfigurationsmodus verlassen:

   ```text
   exit
   ```
10. Verbinde dich per SSH mit **RTR-B**:

    ```powershell
    ssh vyos@10.99.0.13
    ```
11. Konfigurationsmodus:

    ```text
    configure
    ```
12. `wg0` wieder einschalten:

    ```text
    delete interfaces wireguard wg0 disable
    ```
13. OSPF-Hallo darf durch den WireGuard-Tunnel. Achtung, hier heisst der Peer **RTR-A**:

    ```text
    set interfaces wireguard wg0 peer RTR-A allowed-ips 224.0.0.5/32
    ```
14. OSPF über den WireGuard-Tunnel:

    ```text
    set protocols ospf interface wg0 area 0
    set protocols ospf interface wg0 network point-to-point
    ```
15. Hohe Kosten:

    ```text
    set protocols ospf interface wg0 cost 100
    set protocols ospf interface wg0 hello-interval 1
    set protocols ospf interface wg0 dead-interval 4
    ```
16. Übernehmen:

    ```text
    commit
    ```
17. Speichern:

    ```text
    save
    ```
18. Konfigurationsmodus verlassen:

    ```text
    exit
    ```

## Teil 7d – Failover testen

1. Starte auf **CLIENT-A** einen Dauer-Ping. Mit `-O` meldet `ping` jede ausgebliebene Antwort sofort:

   ```bash
   ping -O 10.2.2.10
   ```

**IPsec ausfallen lassen**

2. Verbinde dich im Windows-Terminal per SSH mit **RTR-B**:

   ```powershell
   ssh vyos@10.99.0.13
   ```
3. Konfigurationsmodus:

   ```text
   configure
   ```
4. IPsec-Tunnel abschalten:

   ```text
   set interfaces vti vti1 disable
   ```
5. Übernehmen, ohne zu speichern:

   ```text
   commit
   ```
6. Schau auf **CLIENT-A**. Einige Zeilen zeigen `no answer yet`. Danach kommen wieder Antworten.

   <img width="489" height="226" alt="image" src="https://github.com/user-attachments/assets/63533074-b6b6-44ec-a760-b37bae926e41" />

**IPsec zurückholen**

7. Im Tab von **RTR-B** (im Konfigurationsmodus):

   ```text
   delete interfaces vti vti1 disable
   ```
8. Übernehmen:

   ```text
   commit
   ```
9. Konfigurationsmodus verlassen:

   ```text
   exit
   ```

## Teil 7e – Abnahme

- [ ] Auf beiden Routern stehen zwei OSPF-Nachbarn auf **Full**, über `vti1` und über `wg0`
- [ ] Die Route zum anderen Standort kommt nur von OSPF und geht im Normalfall über `vti1`
- [ ] Fällt `vti1` aus, läuft der Verkehr ohne Eingriff über `wg0`
- [ ] Kommt `vti1` zurück, läuft der Verkehr wieder über `vti1`

