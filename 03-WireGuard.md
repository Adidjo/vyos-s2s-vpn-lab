## Ziel: CLIENT-A und CLIENT-B erreichen sich über einen verschlüsselten WireGuard-Tunnel zwischen RTR-A und RTR-B.

## Schritte

| Teil | Inhalt |
|:----:|--------|
| 3a | Schlüsselpaar und Tunnel-Interface wg0 anlegen |
| 3b | Gegenstelle (Peer) eintragen und Handshake prüfen |
| 3c | Routen auf das Gegen-LAN setzen |
| 3d | Verbindung zwischen den Clients testen |
| 3e | Abnahme und Snapshot |

## Teil 3a – Schlüsselpaar und Tunnel-Interface wg0 anlegen

1. Verbinde dich per SSH mit **RTR-A**:

   ```powershell
   ssh vyos@10.99.0.12
   ```
2. Wechsle in den Konfigurationsmodus:

   ```text
   configure
   ```
3. Erzeuge das Schlüsselpaar und übernimm den privaten Schlüssel direkt in `wg0`:

   ```text
   run generate pki wireguard key-pair install interface wg0
   ```
4. Gib `wg0` eine Adresse, eine Beschreibung und den Port:

   ```text
   set interfaces wireguard wg0 address 172.16.0.1/30
   set interfaces wireguard wg0 description VPN-zu-Standort-B
   set interfaces wireguard wg0 port 51820
   ```
5. Übernehmen und speichern:

   ```text
   commit
   save
   exit
   ```
6. Zeige den öffentlichen Schlüssel an:

   ```text
   show interfaces wireguard wg0 public-key
   ```
7. Kopiere den Schlüssel (markieren, <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>C</kbd>) in den Editor und schreibe `RTR-A` davor.
8. Verbinde dich per SSH mit **RTR-B**:

   ```powershell
   ssh vyos@10.99.0.13
   ```
9. Gib diese Befehle einzeln ein:

   ```text
   configure
   run generate pki wireguard key-pair install interface wg0
   set interfaces wireguard wg0 address 172.16.0.2/30
   set interfaces wireguard wg0 description VPN-zu-Standort-A
   set interfaces wireguard wg0 port 51820
   commit
   save
   exit
   ```
10. Zeige den öffentlichen Schlüssel an:

    ```text
    show interfaces wireguard wg0 public-key
    ```
11. Kopiere ihn in den Editor und schreibe `RTR-B` davor.

**So prüfst du (auf beiden Routern):**

Interfaces anzeigen:

```text
show interfaces
```

Es gibt `wg0` mit `172.16.0.1/30` (RTR-A) bzw. `172.16.0.2/30` (RTR-B).

Im Editor stehen zwei verschiedene öffentliche Schlüssel. Jeder ist 44 Zeichen lang und endet mit `=`.

## Teil 3b – Gegenstelle eintragen und Handshake prüfen

1. Verbinde dich per SSH mit **RTR-A**:

   ```powershell
   ssh vyos@10.99.0.12
   ```
2. Konfigurationsmodus:

   ```text
   configure
   ```
3. Öffentlichen Schlüssel von RTR-B eintragen. `<PUBKEY_RTR-B>` ersetzt du durch den Schlüssel aus dem Editor, die Anführungszeichen bleiben stehen:

   ```text
   set interfaces wireguard wg0 peer RTR-B public-key '<PUBKEY_RTR-B>'
   ```
4. Öffentliche Adresse von RTR-B:

   ```text
   set interfaces wireguard wg0 peer RTR-B address 203.0.113.2
   ```
5. Port von RTR-B:

   ```text
   set interfaces wireguard wg0 peer RTR-B port 51820
   ```
6. LAN hinter RTR-B:

   ```text
   set interfaces wireguard wg0 peer RTR-B allowed-ips 10.2.2.0/24
   ```
7. Tunnelnetz:

   ```text
   set interfaces wireguard wg0 peer RTR-B allowed-ips 172.16.0.0/30
   ```
8. Lebenszeichen alle 25 Sekunden:

   ```text
   set interfaces wireguard wg0 peer RTR-B persistent-keepalive 25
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
12. Verbinde dich per SSH mit **RTR-B**:

    ```powershell
    ssh vyos@10.99.0.13
    ```
13. Konfigurationsmodus:

    ```text
    configure
    ```
14. Öffentlicher Schlüssel von RTR-A aus dem Editor:

    ```text
    set interfaces wireguard wg0 peer RTR-A public-key '<PUBKEY_RTR-A>'
    ```
15. Öffentliche Adresse von RTR-A:

    ```text
    set interfaces wireguard wg0 peer RTR-A address 198.51.100.2
    ```
16. Port von RTR-A:

    ```text
    set interfaces wireguard wg0 peer RTR-A port 51820
    ```
17. LAN hinter RTR-A:

    ```text
    set interfaces wireguard wg0 peer RTR-A allowed-ips 10.1.1.0/24
    ```
18. Tunnelnetz:

    ```text
    set interfaces wireguard wg0 peer RTR-A allowed-ips 172.16.0.0/30
    ```
19. Lebenszeichen:

    ```text
    set interfaces wireguard wg0 peer RTR-A persistent-keepalive 25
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

## Teil 3c – Routen auf das Gegen-LAN setzen

1. Verbinde dich per SSH mit **RTR-A**:

   ```powershell
   ssh vyos@10.99.0.12
   ```
2. Konfigurationsmodus:

   ```text
   configure
   ```
3. LAN von Standort B über den Tunnel:

   ```text
   set protocols static route 10.2.2.0/24 interface wg0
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
9. LAN von Standort A über den Tunnel:

   ```text
   set protocols static route 10.1.1.0/24 interface wg0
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

## Teil 3d – Verbindung zwischen den Clients testen

1. Starte **CLIENT-A** und **CLIENT-B** und melde dich mit `labadmin` an.
2. Auf **CLIENT-A** pingst du CLIENT-B:

   ```bash
   ping -c 4 10.2.2.10
   ```

   Es kommen 4 Antworten.
3. Zeige den Weg an:

   ```bash
   traceroute -n 10.2.2.10
   ```

   So muss es aussehen:

   <img width="541" height="262" alt="image" src="https://github.com/user-attachments/assets/78358216-c94b-4d08-8fba-4bfeedabfac0" />

   > RTR-ISP taucht nicht auf. Für die Clients ist der Tunnel eine direkte Leitung von RTR-A zu RTR-B.
4. Auf **CLIENT-B** die Gegenrichtung:

   ```bash
   ping -c 4 10.1.1.10
   traceroute -n 10.1.1.10
   ```

   <img width="530" height="259" alt="image" src="https://github.com/user-attachments/assets/7178ea86-8b35-4422-be2b-826e0d2652c0" />

   Die Stationen sind `10.2.2.1`, `172.16.0.1` und `10.1.1.10`.

## Teil 3e – Abnahme und Snapshot

- [ ] `show interfaces wireguard wg0 summary` zeigt auf beiden Routern einen Handshake
- [ ] CLIENT-A erreicht CLIENT-B und umgekehrt
- [ ] Traceroute zeigt den Tunnel-Hop `172.16.0.x`
- [ ] Auf RTR-ISP sind nur verschlüsselte UDP-Pakete auf Port `51820` zu sehen
