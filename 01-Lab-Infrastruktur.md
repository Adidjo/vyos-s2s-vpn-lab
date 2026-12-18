## Schritte
1a ISOs herunterladen und Ordner anlegen
1b Virtuelle Netze anlegen
1c VM RTR-ISP erstellen
1d VyOS auf RTR-ISP installieren
1e RTR-A und RTR-B erstellen und installieren
1f MGMT-Adresse und SSH auf den Routern einrichten
1g CLIENT-A und CLIENT-B installieren
1h Abschlussprüfung und Snapshot

## Teil 1a – ISOs herunterladen und Ordner anlegen
Öffne im Browser https://vyos.net/get/stream/.
Klicke unter VyOS Stream 2026.11 auf vyos-2026.11-generic-amd64.iso und speichere die Datei in deinem ISO-Ordner.
Öffne https://ubuntu.com/download/server.
Klicke bei Ubuntu Server 26.04 LTS auf Download und speichere die Datei im selben Ordner.
Öffne den Explorer und geh in den Ordner, in dem deine VMs liegen.
Mach einen Rechtsklick → Neu → Ordner und nenne ihn S2S.

## Teil 1b – Virtuelle Netze anlegen
Öffne VMware Workstation Pro.
Klicke oben auf Edit → Virtual Network Editor.
Klicke unten rechts auf Change Settings und bestätige die Benutzerkontensteuerung mit Ja.
Klicke auf Add Network…, wähle VMnet10 und klicke auf OK.
Markiere VMnet10 in der Liste und stelle unten Folgendes ein:
Host-only (connect VMs internally in a private network) auswählen
Connect a host virtual adapter to this network: Haken setzen
Use local DHCP service to distribute IP address to VMs: Haken entfernen
Subnet IP: 10.99.0.0
Subnet mask: 255.255.255.0
Klicke auf Apply.
Wiederhole die Schritte 4 bis 6 für die vier anderen Netze. Hier entfernst du den Haken bei Connect a host virtual adapter:

VMnet	Name	Subnet IP	Subnet mask	Host-Adapter	DHCP
VMnet10	MGMT	10.99.0.0	255.255.255.0	an	aus
VMnet11	WAN-A	198.51.100.0	255.255.255.0	aus	aus
VMnet12	WAN-B	203.0.113.0	255.255.255.0	aus	aus
VMnet13	LAN-A	10.1.1.0	255.255.255.0	aus	aus
VMnet14	LAN-B	10.2.2.0	255.255.255.0	aus	aus

<img width="531" height="88" alt="image" src="https://github.com/user-attachments/assets/d11f9a0c-9efd-4001-b04b-ead9150244f3" />


Klicke zum Schluss auf OK.


## Teil 1c – VM RTR-ISP erstellen
Klicke in VMware auf File → New Virtual Machine….
Wähle Typical (recommended) und klicke auf Next.
Wähle I will install the operating system later und klicke auf Next.
Guest operating system: Linux. Version: Debian 12.x 64-bit. Klicke auf Next.
Virtual machine name: RTR-ISP. Location: Klicke auf Browse…, wähle deinen Ordner S2S und hänge am Ende \RTR-ISP an. Klicke auf Next.
Maximum disk size: 10 GB. Wähle Store virtual disk as a single file und klicke auf Next.
Klicke auf Customize Hardware… und stelle Folgendes ein:
Memory: 1024 MB
Processors: 1
New CD/DVD: Use ISO image file → Browse… → vyos-2026.11-generic-amd64.iso. Der Haken bei Connect at power on muss gesetzt sein.
Network Adapter: Custom: Specific virtual network → VMnet8 (NAT)
Klicke unten auf Add… → Network Adapter → Finish. Stelle beim neuen Network Adapter 2 Custom → WAN-A ein.
Wiederhole Schritt 8 noch zweimal:
Network Adapter 3: Custom → WAN-B
Network Adapter 4: Custom → MGMT
Markiere Sound Card und klicke auf Remove. Mach dasselbe mit Printer und USB Controller. Ein Router braucht das nicht.

<img width="325" height="252" alt="image" src="https://github.com/user-attachments/assets/28238add-91ce-477a-a820-61147bda8d8f" />

Klicke auf Close und dann auf Finish.

Markiere Network Adapter und klicke auf Advanced…. Notiere die MAC Address. Mach das für alle vier Adapter. In Teil 1d prüfen wir damit, ob eth0 bis eth3 richtig zugeordnet sind.










