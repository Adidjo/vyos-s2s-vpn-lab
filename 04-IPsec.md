## Ziel: CLIENT-A und CLIENT-B erreichen sich über einen IPsec-Tunnel statt über WireGuard.

## Schritte

| Teil | Inhalt |
|:----:|--------|
| 4a | WireGuard abschalten und Gegenprobe |
| 4b | Pre-Shared-Key, IKE-Gruppe und ESP-Gruppe anlegen |
| 4c | Tunnel-Interface vti1 und Peer konfigurieren |
| 4d | Routen auf vti1 setzen |
| 4e | Verbindung testen |
| 4f | Abnahme und Snapshot |

## Teil 4a – WireGuard abschalten und Gegenprobe

1. Starte **RTR-ISP**, dann **RTR-A** und **RTR-B**, dann **CLIENT-A** und **CLIENT-B**.
2. Verbinde dich per SSH mit **RTR-A**:

   ```powershell
   ssh vyos@10.99.0.12
   ```
3. Konfigurationsmodus:

   ```text
   configure
   ```
4. `wg0` abschalten:

   ```text
   set interfaces wireguard wg0 disable
   ```
5. Übernehmen:

   ```text
   commit
   ```
6. Speichern:

   ```text
   save
   ```
7. Konfigurationsmodus verlassen:

   ```text
   exit
   ```
8. Verbinde dich per SSH mit **RTR-B**:

   ```powershell
   ssh vyos@10.99.0.13
   ```
9. Konfigurationsmodus:

   ```text
   configure
   ```
10. `wg0` abschalten:

    ```text
    set interfaces wireguard wg0 disable
    ```
11. Übernehmen:

    ```text
    commit
    ```
12. Speichern:

    ```text
    save
    ```
13. Konfigurationsmodus verlassen:

    ```text
    exit
    ```

**Prüfen:**

Auf **RTR-A**:

```text
show interfaces
```

Bei `wg0` steht der Status `A/D` (administrativ abgeschaltet).

Auf **RTR-A**:

```text
show ip route 10.2.2.0/24
```

> Kommt `Network not in table`

Auf **CLIENT-A**:

```bash
ping -c 4 10.2.2.10
```

Es kommt keine Antwort. Ohne Tunnel landen die Pakete wieder im Blackhole von RTR-ISP.

## Teil 4b – Pre-Shared-Key, IKE-Gruppe und ESP-Gruppe anlegen

1. Verbinde dich per SSH mit **RTR-A**:

   ```powershell
   ssh vyos@10.99.0.12
   ```
2. Konfigurationsmodus:

   ```text
   configure
   ```
3. IPsec läuft über den Internetanschluss `eth0`:

   ```text
   set vpn ipsec interface eth0
   ```
4. PSK für die Verbindung zwischen den beiden öffentlichen Adressen. Zuerst die Adresse von RTR-A:

   ```text
   set vpn ipsec authentication psk S2S-PSK id 198.51.100.2
   ```
5. Dann die Adresse von RTR-B:

   ```text
   set vpn ipsec authentication psk S2S-PSK id 203.0.113.2
   ```
6. Der Schlüssel selbst. `<PSK>` ersetzt du durch den Schlüssel aus dem Passwortmanager, die Anführungszeichen bleiben stehen:

   ```text
   set vpn ipsec authentication psk S2S-PSK secret '<PSK>'
   ```
7. IKE-Gruppe, Version:

   ```text
   set vpn ipsec ike-group IKE-S2S key-exchange ikev2
   ```
8. IKE-Gruppe, Lebensdauer:

   ```text
   set vpn ipsec ike-group IKE-S2S lifetime 28800
   ```
9. IKE-Gruppe, Verschlüsselung:

   ```text
   set vpn ipsec ike-group IKE-S2S proposal 1 encryption aes256
   ```
10. IKE-Gruppe, Prüfsumme:

    ```text
    set vpn ipsec ike-group IKE-S2S proposal 1 hash sha256
    ```
11. IKE-Gruppe, Schlüsselaustausch:

    ```text
    set vpn ipsec ike-group IKE-S2S proposal 1 dh-group 14
    ```
12. IKE-Gruppe, Verhalten bei Ausfall der Gegenseite:

    ```text
    set vpn ipsec ike-group IKE-S2S dead-peer-detection action restart
    ```
13. Alle 30 Sekunden prüfen:

    ```text
    set vpn ipsec ike-group IKE-S2S dead-peer-detection interval 30
    ```
14. Nach 120 Sekunden ohne Antwort neu aufbauen:

    ```text
    set vpn ipsec ike-group IKE-S2S dead-peer-detection timeout 120
    ```
15. ESP-Gruppe, Lebensdauer:

    ```text
    set vpn ipsec esp-group ESP-S2S lifetime 3600
    ```
16. ESP-Gruppe, Modus:

    ```text
    set vpn ipsec esp-group ESP-S2S mode tunnel
    ```
17. ESP-Gruppe, neuer Schlüssel für Phase 2:

    ```text
    set vpn ipsec esp-group ESP-S2S pfs dh-group14
    ```
18. ESP-Gruppe, Verschlüsselung:

    ```text
    set vpn ipsec esp-group ESP-S2S proposal 1 encryption aes256
    ```
19. ESP-Gruppe, Prüfsumme:

    ```text
    set vpn ipsec esp-group ESP-S2S proposal 1 hash sha256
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
23. Verbinde dich per SSH mit **RTR-B**:

    ```powershell
    ssh vyos@10.99.0.13
    ```

    > Nun alle schritte wieder gleich machen auch mit denselben beiden Adressen bei PSK und demselben Schlüssel
24. Konfigurationsmodus:

    ```text
    configure
    ```
25. IPsec läuft über den Internetanschluss `eth0`:

    ```text
    set vpn ipsec interface eth0
    ```
26. PSK für die Verbindung zwischen den beiden öffentlichen Adressen. Zuerst die Adresse von RTR-A:

    ```text
    set vpn ipsec authentication psk S2S-PSK id 198.51.100.2
    ```
27. Dann die Adresse von RTR-B:

    ```text
    set vpn ipsec authentication psk S2S-PSK id 203.0.113.2
    ```
28. Der Schlüssel selbst. `<PSK>` ersetzt du durch den Schlüssel aus dem Passwortmanager, die Anführungszeichen bleiben stehen:

    ```text
    set vpn ipsec authentication psk S2S-PSK secret '<PSK>'
    ```
29. IKE-Gruppe, Version:

    ```text
    set vpn ipsec ike-group IKE-S2S key-exchange ikev2
    ```
30. IKE-Gruppe, Lebensdauer:

    ```text
    set vpn ipsec ike-group IKE-S2S lifetime 28800
    ```
31. IKE-Gruppe, Verschlüsselung:

    ```text
    set vpn ipsec ike-group IKE-S2S proposal 1 encryption aes256
    ```
32. IKE-Gruppe, Prüfsumme:

    ```text
    set vpn ipsec ike-group IKE-S2S proposal 1 hash sha256
    ```
33. IKE-Gruppe, Schlüsselaustausch:

    ```text
    set vpn ipsec ike-group IKE-S2S proposal 1 dh-group 14
    ```
34. IKE-Gruppe, Verhalten bei Ausfall der Gegenseite:

    ```text
    set vpn ipsec ike-group IKE-S2S dead-peer-detection action restart
    ```
35. Alle 30 Sekunden prüfen:

    ```text
    set vpn ipsec ike-group IKE-S2S dead-peer-detection interval 30
    ```
36. Nach 120 Sekunden ohne Antwort neu aufbauen:

    ```text
    set vpn ipsec ike-group IKE-S2S dead-peer-detection timeout 120
    ```
37. ESP-Gruppe, Lebensdauer:

    ```text
    set vpn ipsec esp-group ESP-S2S lifetime 3600
    ```
38. ESP-Gruppe, Modus:

    ```text
    set vpn ipsec esp-group ESP-S2S mode tunnel
    ```
39. ESP-Gruppe, neuer Schlüssel für Phase 2:

    ```text
    set vpn ipsec esp-group ESP-S2S pfs dh-group14
    ```
40. ESP-Gruppe, Verschlüsselung:

    ```text
    set vpn ipsec esp-group ESP-S2S proposal 1 encryption aes256
    ```
41. ESP-Gruppe, Prüfsumme:

    ```text
    set vpn ipsec esp-group ESP-S2S proposal 1 hash sha256
    ```
42. Übernehmen:

    ```text
    commit
    ```
43. Speichern:

    ```text
    save
    ```
44. Konfigurationsmodus verlassen:

    ```text
    exit
    ```

**Nun Prüfen ob es bei beiden Routern gleich aussieht:**

<img width="651" height="365" alt="image" src="https://github.com/user-attachments/assets/91095d34-61bc-4a72-a384-42c016e08477" />

<img width="656" height="370" alt="image" src="https://github.com/user-attachments/assets/dd83ceda-c7c6-439c-bbf2-dcb0a16a270b" />

## Teil 4c – Tunnel-Interface vti1 und Peer konfigurieren

1. Verbinde dich per SSH mit **RTR-B** (falls du nicht schon verbunden bist):

   ```powershell
   ssh vyos@10.99.0.13
   ```
2. Konfigurationsmodus:

   ```text
   configure
   ```
3. Tunnel-Interface mit Adresse:

   ```text
   set interfaces vti vti1 address 172.16.1.2/30
   ```
4. Beschreibung:

   ```text
   set interfaces vti vti1 description IPsec-zu-Standort-A
   ```
5. Paketgrösse im Tunnel:

   ```text
   set interfaces vti vti1 mtu 1400
   ```
6. IPsec setzt keine eigenen Routen:

   ```text
   set vpn ipsec options disable-route-autoinstall
   ```
7. Peer: Ausweisen mit PSK:

   ```text
   set vpn ipsec site-to-site peer RTR-A authentication mode pre-shared-secret
   ```
8. Eigener Name:

   ```text
   set vpn ipsec site-to-site peer RTR-A authentication local-id 203.0.113.2
   ```
9. Name der Gegenseite:

   ```text
   set vpn ipsec site-to-site peer RTR-A authentication remote-id 198.51.100.2
   ```
10. RTR-B baut den Tunnel nicht selbst auf, sondern antwortet nur:

    ```text
    set vpn ipsec site-to-site peer RTR-A connection-type none
    ```
11. IKE-Gruppe:

    ```text
    set vpn ipsec site-to-site peer RTR-A ike-group IKE-S2S
    ```
12. ESP-Gruppe:

    ```text
    set vpn ipsec site-to-site peer RTR-A default-esp-group ESP-S2S
    ```
13. Eigene öffentliche Adresse:

    ```text
    set vpn ipsec site-to-site peer RTR-A local-address 203.0.113.2
    ```
14. Öffentliche Adresse der Gegenseite:

    ```text
    set vpn ipsec site-to-site peer RTR-A remote-address 198.51.100.2
    ```
15. Tunnel an `vti1` binden:

    ```text
    set vpn ipsec site-to-site peer RTR-A vti bind vti1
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
19. Verbinde dich per SSH mit **RTR-A**:

    ```powershell
    ssh vyos@10.99.0.12
    ```
20. Konfigurationsmodus:

    ```text
    configure
    ```
21. Tunnel-Interface mit Adresse:

    ```text
    set interfaces vti vti1 address 172.16.1.1/30
    ```
22. Beschreibung:

    ```text
    set interfaces vti vti1 description IPsec-zu-Standort-B
    ```
23. Paketgrösse im Tunnel:

    ```text
    set interfaces vti vti1 mtu 1400
    ```
24. IPsec setzt keine eigenen Routen:

    ```text
    set vpn ipsec options disable-route-autoinstall
    ```
25. Peer: Ausweisen mit PSK:

    ```text
    set vpn ipsec site-to-site peer RTR-B authentication mode pre-shared-secret
    ```
26. Eigener Name:

    ```text
    set vpn ipsec site-to-site peer RTR-B authentication local-id 198.51.100.2
    ```
27. Name der Gegenseite:

    ```text
    set vpn ipsec site-to-site peer RTR-B authentication remote-id 203.0.113.2
    ```
28. RTR-A baut den Tunnel aktiv auf:

    ```text
    set vpn ipsec site-to-site peer RTR-B connection-type initiate
    ```
29. IKE-Gruppe:

    ```text
    set vpn ipsec site-to-site peer RTR-B ike-group IKE-S2S
    ```
30. ESP-Gruppe:

    ```text
    set vpn ipsec site-to-site peer RTR-B default-esp-group ESP-S2S
    ```
31. Eigene öffentliche Adresse:

    ```text
    set vpn ipsec site-to-site peer RTR-B local-address 198.51.100.2
    ```
32. Öffentliche Adresse der Gegenseite:

    ```text
    set vpn ipsec site-to-site peer RTR-B remote-address 203.0.113.2
    ```
33. Tunnel an `vti1` binden:

    ```text
    set vpn ipsec site-to-site peer RTR-B vti bind vti1
    ```
34. Übernehmen:

    ```text
    commit
    ```
35. Speichern:

    ```text
    save
    ```
36. Konfigurationsmodus verlassen:

    ```text
    exit
    ```

**Prüfen**

Auf **RTR-A** Phase 1 anzeigen:

```text
show vpn ike sa
```

Beim Peer `203.0.113.2` steht als **State** `up`.

<img width="795" height="165" alt="image" src="https://github.com/user-attachments/assets/793b6d16-9f36-489d-86a5-a6d63849d4a1" />

Auf **RTR-A** Phase 2 anzeigen:

```text
show vpn ipsec sa
```

Die Verbindung steht auf `up`. Bei **Proposal** steht `AES_CBC_256/HMAC_SHA2_256_128/MODP_2048`.

<img width="1102" height="123" alt="image" src="https://github.com/user-attachments/assets/b4dec48e-d26d-4be0-aef6-fec266d83525" />

Auf **RTR-A** die Tunneladresse von RTR-B anpingen:

```text
ping 172.16.1.2 count 4
```

Es kommen 4 Antworten.

Auf **RTR-B** dieselben Prüfungen in die andere Richtung:

```text
show vpn ike sa
show vpn ipsec sa
ping 172.16.1.1 count 4
```

<img width="1102" height="482" alt="image" src="https://github.com/user-attachments/assets/00a2056f-b46d-40c1-b3d7-6bfd8482b848" />

## Teil 4d – Routen auf vti1 setzen

1. Verbinde dich per SSH mit **RTR-A**:

   ```powershell
   ssh vyos@10.99.0.12
   ```
2. Konfigurationsmodus:

   ```text
   configure
   ```
3. LAN von Standort B über den IPsec-Tunnel:

   ```text
   set protocols static route 10.2.2.0/24 interface vti1
   ```
4. Nun

   ```text
   delete protocols static route 10.1.1.0/24
   ```
5. Übernehmen:

   ```text
   commit
   ```
6. Speichern:

   ```text
   save
   ```
7. Konfigurationsmodus verlassen:

   ```text
   exit
   ```
8. Verbinde dich per SSH mit **RTR-B**:

   ```powershell
   ssh vyos@10.99.0.13
   ```
9. Konfigurationsmodus:

   ```text
   configure
   ```
10. LAN von Standort A über den IPsec-Tunnel:

    ```text
    set protocols static route 10.1.1.0/24 interface vti1
    ```
11. Übernehmen:

    ```text
    commit
    ```
12. Speichern:

    ```text
    save
    ```
13. Konfigurationsmodus verlassen:

    ```text
    exit
    ```

## Teil 4e – Verbindung testen

1. Auf **CLIENT-A** pingst du CLIENT-B:

   ```bash
   ping -c 4 10.2.2.10
   traceroute -n 10.2.2.10
   ```

   <img width="527" height="241" alt="image" src="https://github.com/user-attachments/assets/29b56a7c-63c2-46eb-abd1-2fe687311488" />
2. Auf **CLIENT-B** die Gegenrichtung:

   ```bash
   ping -c 4 10.1.1.10
   traceroute -n 10.1.1.10
   ```

   Die Stationen sind `10.2.2.1`, `172.16.1.1` und `10.1.1.10`.

   <img width="542" height="257" alt="image" src="https://github.com/user-attachments/assets/50e00c98-51ad-4c73-a3d0-3834714a933d" />

## Teil 4f – Abnahme und Snapshot

- [ ] `show vpn ike sa` und `show vpn ipsec sa` zeigen den Tunnel auf beiden Routern als `up`
- [ ] CLIENT-A erreicht CLIENT-B und umgekehrt
- [ ] Traceroute zeigt den Tunnel-Hop `172.16.1.x`
- [ ] Auf RTR-ISP sind nur ESP-Pakete zu sehen
