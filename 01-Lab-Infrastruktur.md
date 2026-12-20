## Schritte

| Teil | Inhalt |
|:----:|--------|
| 1a | ISOs herunterladen und Ordner anlegen |
| 1b | Virtuelle Netze anlegen |
| 1c | VM RTR-ISP erstellen |
| 1d | VyOS auf RTR-ISP installieren |
| 1e | RTR-A und RTR-B erstellen und installieren |
| 1f | MGMT-Adresse und SSH auf den Routern einrichten |
| 1g | CLIENT-A und CLIENT-B installieren |

## Teil 1a – ISOs herunterladen und Ordner anlegen

1. Öffne im Browser `https://vyos.net/get/stream/`.
2. Klicke unter **VyOS Stream 2026.11** auf `vyos-2026.11-generic-amd64.iso` und speichere die Datei in deinem ISO-Ordner.
3. Öffne `https://ubuntu.com/download/server`.
4. Klicke bei **Ubuntu Server 26.04 LTS** auf **Download** und speichere die Datei im selben Ordner.
5. Öffne den Explorer und geh in den Ordner, in dem deine VMs liegen.
6. Mach einen Rechtsklick → **Neu → Ordner** und nenne ihn `S2S`.

## Teil 1b – Virtuelle Netze anlegen

1. Öffne **VMware Workstation Pro**.
2. Klicke oben auf **Edit → Virtual Network Editor**.
3. Klicke unten rechts auf **Change Settings** und bestätige die Benutzerkontensteuerung mit **Ja**.
4. Klicke auf **Add Network…**, wähle **VMnet10** und klicke auf **OK**.
5. Markiere **VMnet10** in der Liste und stelle unten Folgendes ein:
   - **Host-only (connect VMs internally in a private network)** auswählen
   - **Connect a host virtual adapter to this network:** Haken setzen
   - **Use local DHCP service to distribute IP address to VMs:** Haken entfernen
   - **Subnet IP:** `10.99.0.0`
   - **Subnet mask:** `255.255.255.0`
6. Klicke auf **Apply**.
7. Wiederhole die Schritte 4 bis 6 für die vier anderen Netze. Hier entfernst du den Haken bei **Connect a host virtual adapter**:

   | VMnet | Name | Subnet IP | Subnet mask | Host-Adapter | DHCP |
   |-------|------|-----------|-------------|:------------:|:----:|
   | VMnet10 | MGMT | `10.99.0.0` | `255.255.255.0` | an | aus |
   | VMnet11 | WAN-A | `198.51.100.0` | `255.255.255.0` | aus | aus |
   | VMnet12 | WAN-B | `203.0.113.0` | `255.255.255.0` | aus | aus |
   | VMnet13 | LAN-A | `10.1.1.0` | `255.255.255.0` | aus | aus |
   | VMnet14 | LAN-B | `10.2.2.0` | `255.255.255.0` | aus | aus |

   <img width="531" height="88" alt="image" src="https://github.com/user-attachments/assets/d11f9a0c-9efd-4001-b04b-ead9150244f3" />
8. Klicke zum Schluss auf **OK**.

## Teil 1c – VM RTR-ISP erstellen

1. Klicke in VMware auf **File → New Virtual Machine…**.
2. Wähle **Typical (recommended)** und klicke auf **Next**.
3. Wähle **I will install the operating system later** und klicke auf **Next**.
4. **Guest operating system:** **Linux**. **Version:** **Debian 12.x 64-bit**. Klicke auf **Next**.
5. **Virtual machine name:** `RTR-ISP`. **Location:** Klicke auf **Browse…**, wähle deinen Ordner `S2S` und hänge am Ende `\RTR-ISP` an. Klicke auf **Next**.
6. **Maximum disk size:** `10 GB`. Wähle **Store virtual disk as a single file** und klicke auf **Next**.
7. Klicke auf **Customize Hardware…** und stelle Folgendes ein:
   - **Memory:** `1024 MB`
   - **Processors:** `1`
   - **New CD/DVD:** **Use ISO image file** → **Browse…** → `vyos-2026.11-generic-amd64.iso`. Der Haken bei **Connect at power on** muss gesetzt sein.
   - **Network Adapter:** **Custom: Specific virtual network** → **VMnet8 (NAT)**
8. Klicke unten auf **Add…** → **Network Adapter** → **Finish**. Stelle beim neuen **Network Adapter 2** **Custom → WAN-A** ein.
9. Wiederhole Schritt 8 noch zweimal:
   - **Network Adapter 3:** **Custom → WAN-B**
   - **Network Adapter 4:** **Custom → MGMT**
10. Markiere **Sound Card** und klicke auf **Remove**. Mach dasselbe mit **Printer** und **USB Controller**. Ein Router braucht das nicht.

    <img width="325" height="252" alt="image" src="https://github.com/user-attachments/assets/28238add-91ce-477a-a820-61147bda8d8f" />
11. Klicke auf **Close** und dann auf **Finish**.

## Teil 1d: Live-System starten

1. Markiere **RTR-ISP** und klicke auf **Power on this virtual machine**.
2. Klicke in das Konsolenfenster, damit die Tastatur in der VM ist. Mit <kbd>Ctrl</kbd> + <kbd>Alt</kbd> kommst du wieder heraus.
3. Im Boot-Menü wartest du einfach, bis der erste Eintrag startet.
4. Bei `vyos login:` gibst du `vyos` ein, bei `Password:` ebenfalls `vyos`.
5. ```text
   install image
   ```

   Beantworte die Fragen so:

   | Frage | Deine Eingabe |
   |-------|---------------|
   | Would you like to continue? | `y` |
   | What would you like to name this image? | <kbd>Enter</kbd> |
   | Please enter a password for the "vyos" user | vorläufiges Passwort |
   | Please confirm password | vorläufiges Passwort |
   | What console should be used by default? | `K` |
   | Which one should be used for installation? (/dev/sda) | <kbd>Enter</kbd> |
   | Installation will delete all data on the drive. Continue? | `y` |
   | Would you like to use all the free space on the drive? | `y` |
   | Which file would you like as boot config? | <kbd>Enter</kbd> |

   Warte, bis `The image installed successfully` erscheint.
6. Schalte die VM aus:

   ```text
   poweroff
   ```

   Bestätige mit `y`.
7. Klicke auf **Edit virtual machine settings → CD/DVD**. Entferne den Haken bei **Connect at power on** und klicke auf **OK**.
8. Starte **RTR-ISP** mit **Power on this virtual machine**.
9. Melde dich mit `vyos` und deinem vorläufigen Passwort an.

**So prüfst du:**

Version anzeigen:

```text
show version
```

Bei **Version** steht `2026.11`.

Interfaces anzeigen:

```text
show interfaces
```

Du siehst `eth0`, `eth1`, `eth2` und `eth3` mit je einer MAC-Adresse. Notiere sie.

<img width="734" height="178" alt="image" src="https://github.com/user-attachments/assets/9ce53e94-b1ee-472e-888a-4cd23a8d1e4b" />

## Teil 1e – RTR-A und RTR-B erstellen und installieren

1. Klicke auf **File → New Virtual Machine…** → **Typical (recommended)** → **Next**.
2. **I will install the operating system later** → **Next**.
3. **Linux** → **Debian 12.x 64-bit** → **Next**.
4. **Virtual machine name:** `RTR-A`. **Location:** dein Ordner `S2S` plus `\RTR-A` → **Next**.
5. **Maximum disk size:** `10 GB`, **Store virtual disk as a single file** → **Next**.
6. **Customize Hardware…**:
   - **Memory:** `1024 MB`
   - **Processors:** `1`
   - **New CD/DVD:** **Use ISO image file** → `vyos-2026.11-generic-amd64.iso`, Haken bei **Connect at power on** gesetzt
   - **Network Adapter:** **Custom → WAN-A**
   - **Add…** → **Network Adapter** → **Finish** → **Network Adapter 2:** **Custom → LAN-A**
   - **Add…** → **Network Adapter** → **Finish** → **Network Adapter 3:** **Custom → MGMT**
   - Entferne **Sound Card**, **Printer** und **USB Controller** mit **Remove**.
7. **Close** → **Finish**.

   <img width="310" height="157" alt="image" src="https://github.com/user-attachments/assets/0d28eff0-1049-481f-b41f-8b0bafc3331c" />
8. Nun Installiere VyOS genau wie in Teil 1d: Live-System starten, `install image`, Fragen gleich beantworten, `poweroff`, Haken bei **Connect at power on** entfernen und neu starten.
9. Interfaces anzeigen:

   ```text
   show interfaces
   ```

   <img width="743" height="179" alt="image" src="https://github.com/user-attachments/assets/58c2a8c5-d9bf-4063-bba7-8309a81100ac" />

### Nun RTR-B erstellen und installieren

1. Nun Installiere VyOS genau wie in Teil 1d: Live-System starten, `install image`, Fragen gleich beantworten, `poweroff`, Haken bei **Connect at power on** entfernen und neu starten.

   <img width="311" height="168" alt="image" src="https://github.com/user-attachments/assets/b31f900a-ce16-4797-a4a0-dbdea1d024aa" />
2. Interfaces anzeigen:

   ```text
   show interfaces
   ```

   <img width="736" height="179" alt="image" src="https://github.com/user-attachments/assets/74c12453-5791-48b0-a42a-9e2b1ca8e43e" />

## Teil 1f: MGMT-Adresse und SSH auf den Routern einrichten

1. Starte **RTR-ISP** und melde dich mit `vyos` und dem vorläufigen Passwort an.
2. Gib diese Befehle ein, jeden einzeln mit <kbd>Enter</kbd>:

   ```text
   configure
   set interfaces ethernet eth3 address 10.99.0.11/24
   set service ssh
   commit
   save
   exit
   ```
3. Starte **RTR-A**, melde dich an und gib ein:

   ```text
   configure
   set interfaces ethernet eth2 address 10.99.0.12/24
   set service ssh
   commit
   save
   exit
   ```
4. Starte **RTR-B**, melde dich an und gib ein:

   ```text
   configure
   set interfaces ethernet eth2 address 10.99.0.13/24
   set service ssh
   commit
   save
   exit
   ```

### Per SSH vom Laptop (zuerst RTR-ISP)

5. Öffne auf dem Laptop das Windows-Terminal (Rechtsklick auf **Start → Terminal**).
6. Verbinde dich mit **RTR-ISP**:

   ```powershell
   ssh vyos@10.99.0.11
   ```
7. Bei `Are you sure you want to continue connecting` gibst du `yes` ein. Dann kommt das vorläufige Passwort.
8. Erstelle im Passwortmanager ein starkes Passwort für **RTR-ISP**. Verwende kein einfaches Anführungszeichen `'` darin.
9. Gib diese Befehle einzeln ein. `<NEUES_PASSWORT>` ersetzt du durch das Passwort aus dem Passwortmanager, die Anführungszeichen bleiben stehen:

   ```text
   configure
   set system host-name RTR-ISP
   set interfaces ethernet eth3 description MGMT
   set service ssh listen-address 10.99.0.11
   set system login user vyos authentication plaintext-password '<NEUES_PASSWORT>'
   commit
   save
   exit
   exit
   ```

### Dasselbe für RTR-A und RTR-B

10. Erstelle für **RTR-A** ein eigenes Passwort im Passwortmanager. `ssh vyos@10.99.0.12`, dann:

    ```text
    configure
    set system host-name RTR-A
    set interfaces ethernet eth2 description MGMT
    set service ssh listen-address 10.99.0.12
    set system login user vyos authentication plaintext-password '<NEUES_PASSWORT>'
    commit
    save
    exit
    exit
    ```
11. Erstelle für **RTR-B** ein eigenes Passwort. `ssh vyos@10.99.0.13`, dann:

    ```text
    configure
    set system host-name RTR-B
    set interfaces ethernet eth2 description MGMT
    set service ssh listen-address 10.99.0.13
    set system login user vyos authentication plaintext-password '<NEUES_PASSWORT>'
    commit
    save
    exit
    exit
    ```

**So prüfst du:**

Teste im Windows-Terminal die Erreichbarkeit:

```powershell
ping 10.99.0.11
ping 10.99.0.12
ping 10.99.0.13
```

Alle drei antworten.

Melde dich bei jedem Router neu an, zum Beispiel `ssh vyos@10.99.0.11`. Das neue Passwort funktioniert und die Eingabezeile zeigt den Namen, zum Beispiel `vyos@RTR-ISP:~$`.

Interfaces anzeigen:

```text
show interfaces
```

Beim MGMT-Interface stehen die richtige Adresse, die Beschreibung `MGMT` und der Status `u/u`.

## Teil 1g – CLIENT-A und CLIENT-B installieren

### VM CLIENT-A erstellen

1. **File → New Virtual Machine…** → **Typical (recommended)** → **Next**
2. **I will install the operating system later** → **Next**
3. **Linux** → **Ubuntu 64-bit** → **Next**
4. **Virtual machine name:** `CLIENT-A`. **Location:** dein Ordner `S2S` plus `\CLIENT-A` → **Next**
5. **Maximum disk size:** `20 GB`, **Store virtual disk as a single file** → **Next**
6. **Customize Hardware…**:
   - **Memory:** `2048 MB`
   - **Processors:** `1`
   - **New CD/DVD:** **Use ISO image file** → dein `ubuntu-26.04…-live-server-amd64.iso`, Haken bei **Connect at power on** gesetzt
   - **Network Adapter:** **Custom → LAN-A**
   - Entferne **Sound Card** und **Printer** mit **Remove**.
7. **Close** → **Finish**
8. Starte **CLIENT-A**. Im Boot-Menü wählst du **Try or Install Ubuntu Server**.
9. Gehe die Installation so durch:

   | Bildschirm | Deine Eingabe |
   |------------|---------------|
   | Language | **English** → <kbd>Enter</kbd> |
   | Installer update available | **Continue without updating** |
   | Keyboard configuration | Layout und Variant: **Switzerland** → **Done** |
   | Choose the type of installation | **Ubuntu Server** → **Done** |
   | Network configuration | Wähle das Interface (meist `ens33`) → **Edit IPv4** → **IPv4 Method:** **Manual**:<br>**Subnet:** `10.1.1.0/24`<br>**Address:** `10.1.1.10`<br>**Gateway:** `10.1.1.1`<br>**Name servers:** `10.1.1.1`<br>**Search domains:** leer<br>→ **Save** → **Done** |
   | Proxy configuration | leer lassen → **Done** |
   | Ubuntu archive mirror configuration | warten, bis der Test fehlschlägt → **Done** bzw. **Continue** |
   | Guided storage configuration | **Use an entire disk** und **Set up this disk as an LVM group** → **Done** |
   | Storage configuration | **Done** → **Continue** |
   | Profile configuration | **Your name:** `Lab Admin`<br>**Your servers name:** `client-a`<br>**Pick a username:** `labadmin`<br>**Password:** neues Passwort<br>→ **Done** |
   | Upgrade to Ubuntu Pro | **Skip for now** → **Continue** |
   | SSH configuration | Haken bei **Install OpenSSH server** nicht setzen → **Done** |
   | Featured server snaps | nichts auswählen → **Done** |
10. Die Installation läuft. Bleibt sie bei **Downloading and installing security updates** hängen, klicke auf **Cancel update and reboot**. Sonst klicke am Ende auf **Reboot Now**.
11. Bei `Please remove the installation medium` klickst du in VMware auf **VM → Removable Devices → CD/DVD → Disconnect**. Dann drückst du in der VM <kbd>Enter</kbd>.
12. Geh in **VM → Settings… → CD/DVD** und entferne den Haken bei **Connect at power on**.

### CLIENT-B erstellen und installieren

Wiederhole die Schritte für **CLIENT-B**. Nur diese Werte sind anders:

| Feld | Wert |
|------|------|
| Virtual machine name | `CLIENT-B` |
| Network Adapter | **LAN-B** |
| Subnet | `10.2.2.0/24` |
| Address | `10.2.2.10` |
| Gateway | `10.2.2.1` |
| Name servers | `10.2.2.1` |
| Your servers name | `client-b` |

**So prüfst du (auf beiden Clients):**

Melde dich mit `labadmin` und deinem Passwort an.

Adresse anzeigen:

```bash
ip -br address
```

Bei `ens33` steht `10.1.1.10/24` (CLIENT-A) bzw. `10.2.2.10/24` (CLIENT-B).

Standard-Route anzeigen:

```bash
ip route
```

Dort steht `default via 10.1.1.1` bzw. `default via 10.2.2.1`.

Ein Ping auf den Router klappt noch nicht. Die LAN-Seite der Router richten wir erst in TP2 ein.
