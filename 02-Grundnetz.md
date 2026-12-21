## Ziel: Beide Standorte kommen ins Internet, können sich gegenseitig aber noch nicht erreichen.

## Schritte

| Teil | Inhalt |
|:----:|--------|
| 2a | RTR-ISP einrichten (Internetanbieter) |
| 2b | RTR-A einrichten |
| 2c | RTR-B einrichten |
| 2d | Clients: Internet prüfen und Testprogramme installieren |
| 2e | Gegenprobe: Standorte erreichen sich ohne VPN nicht |
| 2f | Abnahme und Snapshot |

## Teil 2a – RTR-ISP einrichten

1. Starte **RTR-ISP**.
2. Verbinde dich im Windows-Terminal:

   ```powershell
   ssh vyos@10.99.0.11
   ```
3. Wechsle in den Konfigurationsmodus:

   ```text
   configure
   ```
4. Gib diese Befehle einzeln ein:

   ```text
   set interfaces ethernet eth0 address dhcp
   set interfaces ethernet eth0 description UPLINK
   set interfaces ethernet eth1 address 198.51.100.1/24
   set interfaces ethernet eth1 description WAN-A
   set interfaces ethernet eth2 address 203.0.113.1/24
   set interfaces ethernet eth2 description WAN-B
   ```
5. Die Adressen der Standorte werden beim Verlassen über `eth0` auf die Adresse von RTR-ISP umgeschrieben:

   ```text
   set nat source rule 100 outbound-interface name eth0
   set nat source rule 100 source address 198.51.100.0/24
   set nat source rule 100 translation address masquerade
   set nat source rule 110 outbound-interface name eth0
   set nat source rule 110 source address 203.0.113.0/24
   set nat source rule 110 translation address masquerade
   ```
6. RTR-ISP nimmt DNS-Anfragen aus WAN-A und WAN-B an und leitet sie an öffentliche DNS-Server weiter:

   ```text
   set service dns forwarding listen-address 198.51.100.1
   set service dns forwarding listen-address 203.0.113.1
   set service dns forwarding allow-from 198.51.100.0/24
   set service dns forwarding allow-from 203.0.113.0/24
   set service dns forwarding name-server 1.1.1.1
   set service dns forwarding name-server 9.9.9.9
   ```
7. Alles an `10.0.0.0/8` wird verworfen, wie bei einem echten Internetanbieter:

   ```text
   set protocols static route 10.0.0.0/8 blackhole
   ```

   > Das MGMT-Netz `10.99.0.0/24` ist davon nicht betroffen. Es ist direkt angeschlossen und hat Vorrang.
8. Übernehmen und speichern:

   ```text
   commit
   save
   exit
   ```

**So prüfst du:**

Interfaces anzeigen:

```text
show interfaces
```

`eth0` hat eine Adresse aus dem NAT-Netz (zum Beispiel `192.168.x.x`). `eth1` hat `198.51.100.1/24`, `eth2` hat `203.0.113.1/24`. Alle mit Beschreibung und Status `u/u`.

Routen anzeigen:

```text
show ip route
```

Es gibt eine Default-Route `0.0.0.0/0` über `eth0` und eine Route `10.0.0.0/8` als `blackhole`.

Internet testen:

```text
ping 1.1.1.1 count 4
```

Es kommen 4 Antworten.

NAT-Regeln anzeigen:

```text
show nat source rules
```

Die Regeln `100` und `110` sind da.

## Teil 2b – RTR-A einrichten

1. Starte **RTR-A**.
2. Verbinde dich im Windows-Terminal:

   ```powershell
   ssh vyos@10.99.0.12
   ```
3. Wechsle in den Konfigurationsmodus:

   ```text
   configure
   ```
4. Gib diese Befehle einzeln ein:

   ```text
   set interfaces ethernet eth0 address 198.51.100.2/24
   set interfaces ethernet eth0 description WAN-A
   set interfaces ethernet eth1 address 10.1.1.1/24
   set interfaces ethernet eth1 description LAN-A
   ```
5. Alles, was RTR-A nicht kennt, geht an RTR-ISP:

   ```text
   set protocols static route 0.0.0.0/0 next-hop 198.51.100.1
   ```
6. Verkehr aus LAN-A bekommt beim Verlassen über `eth0` die Adresse von RTR-A:

   ```text
   set nat source rule 100 outbound-interface name eth0
   set nat source rule 100 source address 10.1.1.0/24
   set nat source rule 100 translation address masquerade
   ```
7. RTR-A selbst fragt RTR-ISP nach Namen:

   ```text
   set system name-server 198.51.100.1
   ```
8. RTR-A nimmt DNS-Anfragen aus LAN-A an und gibt sie an RTR-ISP weiter:

   ```text
   set service dns forwarding listen-address 10.1.1.1
   set service dns forwarding allow-from 10.1.1.0/24
   set service dns forwarding name-server 198.51.100.1
   ```
9. Übernehmen und speichern:

   ```text
   commit
   save
   exit
   ```
10. Interfaces anzeigen:

    ```text
    show interfaces
    ```

    `eth0` hat `198.51.100.2/24` (WAN-A), `eth1` hat `10.1.1.1/24` (LAN-A), `eth2` hat `10.99.0.12/24` (MGMT). Alle mit Status `u/u`.
11. Routen anzeigen:

    ```text
    show ip route
    ```

    Es gibt eine Default-Route `0.0.0.0/0` via `198.51.100.1`.
12. RTR-ISP erreichen:

    ```text
    ping 198.51.100.1 count 4
    ```
13. Internet erreichen:

    ```text
    ping 1.1.1.1 count 4
    ```
14. DNS prüfen:

    ```text
    ping ubuntu.com count 4
    ```

    Der Name wird in eine Adresse aufgelöst und es kommen Antworten.

## Teil 2c – RTR-B einrichten

1. Starte **RTR-B**.
2. Verbinde dich im Windows-Terminal:

   ```powershell
   ssh vyos@10.99.0.13
   ```
3. Wechsle in den Konfigurationsmodus:

   ```text
   configure
   ```
4. Gib diese Befehle einzeln ein:

   ```text
   set interfaces ethernet eth0 address 203.0.113.2/24
   set interfaces ethernet eth0 description WAN-B
   set interfaces ethernet eth1 address 10.2.2.1/24
   set interfaces ethernet eth1 description LAN-B
   ```
5. Alles, was RTR-B nicht kennt, geht an RTR-ISP:

   ```text
   set protocols static route 0.0.0.0/0 next-hop 203.0.113.1
   ```
6. Verkehr aus LAN-B bekommt beim Verlassen über `eth0` die Adresse von RTR-B:

   ```text
   set nat source rule 100 outbound-interface name eth0
   set nat source rule 100 source address 10.2.2.0/24
   set nat source rule 100 translation address masquerade
   ```
7. RTR-B selbst fragt RTR-ISP nach Namen:

   ```text
   set system name-server 203.0.113.1
   ```
8. RTR-B nimmt DNS-Anfragen aus LAN-B an und gibt sie an RTR-ISP weiter:

   ```text
   set service dns forwarding listen-address 10.2.2.1
   set service dns forwarding allow-from 10.2.2.0/24
   set service dns forwarding name-server 203.0.113.1
   ```
9. Übernehmen und speichern:

   ```text
   commit
   save
   exit
   ```
10. Interfaces anzeigen:

    ```text
    show interfaces
    ```

    `eth0` hat `203.0.113.2/24` (WAN-B), `eth1` hat `10.2.2.1/24` (LAN-B), `eth2` hat `10.99.0.13/24` (MGMT). Alle mit Status `u/u`.
11. Routen anzeigen:

    ```text
    show ip route
    ```

    Es gibt eine Default-Route `0.0.0.0/0` via `203.0.113.1`.
12. RTR-ISP erreichen:

    ```text
    ping 203.0.113.1 count 4
    ```
13. Internet erreichen:

    ```text
    ping 1.1.1.1 count 4
    ```
14. DNS prüfen:

    ```text
    ping ubuntu.com count 4
    ```
15. RTR-A über das «Internet» erreichen:

    ```text
    ping 198.51.100.2 count 4
    ```

    Es kommen Antworten. Die beiden Router sehen sich über ihre öffentlichen Adressen. Später baut sich genau darüber der Tunnel auf.

## Teil 2d – Clients prüfen und Testprogramme installieren

1. Starte **CLIENT-A** und melde dich mit `labadmin` an.
2. Eigenen Router erreichen:

   ```bash
   ping -c 4 10.1.1.1
   ```
3. Internet erreichen:

   ```bash
   ping -c 4 1.1.1.1
   ```
4. DNS prüfen:

   ```bash
   ping -c 4 ubuntu.com
   ```
5. Paketlisten aktualisieren und Updates installieren:

   ```bash
   sudo apt update
   sudo apt upgrade -y
   ```
6. Testprogramme installieren:

   ```bash
   sudo apt install -y iperf3 traceroute tcpdump
   ```
7. Fragt die Installation **Start Iperf3 as a daemon automatically?**, wählst du **No**. `iperf3` starten wir nur von Hand, wenn wir messen.
8. Neu starten, damit alle Updates aktiv sind:

   ```bash
   sudo reboot
   ```
9. Starte **CLIENT-B**, melde dich an und wiederhole die Schritte:
10. Paketlisten aktualisieren und Updates installieren:

    ```bash
    sudo apt update
    sudo apt upgrade -y
    ```
11. Testprogramme installieren:

    ```bash
    sudo apt install -y iperf3 traceroute tcpdump
    ```
12. Fragt die Installation **Start Iperf3 as a daemon automatically?**, wählst du **No**. `iperf3` starten wir nur von Hand, wenn wir messen.
13. Neu starten, damit alle Updates aktiv sind:

    ```bash
    sudo reboot
    ```

## Teil 2e – Gegenprobe ohne VPN

1. Auf **CLIENT-A** pingst du CLIENT-B:

   ```bash
   ping -c 4 10.2.2.10
   ```

   Es kommt keine Antwort (`100% packet loss`).
2. Zeige den Weg an:

   ```bash
   traceroute -n 10.2.2.10
   ```

   Station 1 ist `10.1.1.1` (RTR-A). Danach kommen nur noch Sterne `* * *`. Brich mit <kbd>Ctrl</kbd> + <kbd>C</kbd> ab.
3. Zum Vergleich pingst du die öffentliche Adresse von RTR-B:

   ```bash
   ping -c 4 203.0.113.2
   ```

   Hier kommen Antworten.

   <img width="546" height="704" alt="image" src="https://github.com/user-attachments/assets/1ffb03d3-1e5e-406e-99b7-9fbce1b92df0" />
4. Auf **CLIENT-B** machst du die Gegenrichtung:

   ```bash
   ping -c 4 10.1.1.10
   ```

   Auch hier kommt keine Antwort.

   <img width="539" height="111" alt="image" src="https://github.com/user-attachments/assets/a0c236e1-e288-4392-a8a0-587d462d645b" />
5. Per SSH auf **RTR-ISP** (`ssh vyos@10.99.0.11`) schaust du nach, warum:

   ```text
   show ip route 10.2.2.10
   ```

   Die Route zeigt auf `blackhole`.

   <img width="462" height="149" alt="image" src="https://github.com/user-attachments/assets/12783630-034a-44fb-9c5c-f501d5f17841" />

## Teil 2f – Abnahme und Snapshot

- [ ] RTR-ISP erreicht das Internet (Ping auf `1.1.1.1`)
- [ ] RTR-A und RTR-B erreichen das Internet und lösen Namen auf
- [ ] CLIENT-A und CLIENT-B erreichen das Internet und lösen Namen auf
- [ ] CLIENT-A erreicht CLIENT-B nicht und umgekehrt
