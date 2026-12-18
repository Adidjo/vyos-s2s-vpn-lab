## Schritte
1a ISOs herunterladen und Ordner anlegen
1b Virtuelle Netze anlegen
1c VM RTR-ISP erstellen
1d VyOS auf RTR-ISP installieren
1e RTR-A und RTR-B erstellen und installieren
1f MGMT-Adresse und SSH auf den Routern einrichten
1g CLIENT-A und CLIENT-B installieren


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


## Teil 1d: Live-System starten

Markiere RTR-ISP und klicke auf Power on this virtual machine.
Klicke in das Konsolenfenster, damit die Tastatur in der VM ist. Mit Ctrl + Alt kommst du wieder heraus.
Im Boot-Menü wartest du einfach, bis der erste Eintrag startet.
Bei vyos login: gibst du vyos ein, bei Password: ebenfalls vyos.

install image
Beantworte die Fragen so:
Frage	Deine Eingabe
Would you like to continue?	y
What would you like to name this image?	Enter
Please enter a password for the "vyos" user	vorläufiges Passwort
Please confirm password	vorläufiges Passwort
What console should be used by default?	K
Which one should be used for installation? (/dev/sda)	Enter
Installation will delete all data on the drive. Continue?	y
Would you like to use all the free space on the drive?	y
Which file would you like as boot config?	Enter
Warte, bis The image installed successfully erscheint.

Schalte die VM aus:
poweroff

Bestätige mit y.


Klicke auf Edit virtual machine settings → CD/DVD. Entferne den Haken bei Connect at power on und klicke auf OK.
Starte RTR-ISP mit Power on this virtual machine.
Melde dich mit vyos und deinem vorläufigen Passwort an.

So prüfst du:

Version anzeigen:
show version

Bei Version steht 2026.11.

Interfaces anzeigen:
show interfaces

Du siehst eth0, eth1, eth2 und eth3 mit je einer MAC-Adresse. Notiere sie.

<img width="734" height="178" alt="image" src="https://github.com/user-attachments/assets/9ce53e94-b1ee-472e-888a-4cd23a8d1e4b" />


## Teil 1e – RTR-A und RTR-B erstellen und installieren
Klicke auf File → New Virtual Machine… → Typical (recommended) → Next.
I will install the operating system later → Next.
Linux → Debian 12.x 64-bit → Next.
Virtual machine name: RTR-A. Location: dein Ordner S2S plus \RTR-A → Next.
Maximum disk size: 10 GB, Store virtual disk as a single file → Next.
Customize Hardware…:
Memory: 1024 MB
Processors: 1
New CD/DVD: Use ISO image file → vyos-2026.11-generic-amd64.iso, Haken bei Connect at power on gesetzt
Network Adapter: Custom → WAN-A
Add… → Network Adapter → Finish → Network Adapter 2: Custom → LAN-A
Add… → Network Adapter → Finish → Network Adapter 3: Custom → MGMT
Entferne Sound Card, Printer und USB Controller mit Remove.
Close → Finish.

<img width="310" height="157" alt="image" src="https://github.com/user-attachments/assets/0d28eff0-1049-481f-b41f-8b0bafc3331c" />

Nun Installiere VyOS genau wie in Teil 1d: Live-System starten, install image, Fragen gleich beantworten, poweroff, Haken bei Connect at power on entfernen und neu starten.

Interfaces anzeigen:
show interfaces

<img width="743" height="179" alt="image" src="https://github.com/user-attachments/assets/58c2a8c5-d9bf-4063-bba7-8309a81100ac" />

Nun RTR-B erstellen und installieren
Nun Installiere VyOS genau wie in Teil 1d: Live-System starten, install image, Fragen gleich beantworten, poweroff, Haken bei Connect at power on entfernen und neu starten.

<img width="311" height="168" alt="image" src="https://github.com/user-attachments/assets/b31f900a-ce16-4797-a4a0-dbdea1d024aa" />


Interfaces anzeigen:
show interfaces

<img width="736" height="179" alt="image" src="https://github.com/user-attachments/assets/74c12453-5791-48b0-a42a-9e2b1ca8e43e" />



## Teil 1f: MGMT-Adresse und SSH auf den Routern einrichten
Starte RTR-ISP und melde dich mit vyos und dem vorläufigen Passwort an.
Gib diese Befehle ein, jeden einzeln mit Enter:
configure
set interfaces ethernet eth3 address 10.99.0.11/24
set service ssh
commit
save
exit
Starte RTR-A, melde dich an und gib ein:
configure
set interfaces ethernet eth2 address 10.99.0.12/24
set service ssh
commit
save
exit
Starte RTR-B, melde dich an und gib ein:
configure
set interfaces ethernet eth2 address 10.99.0.13/24
set service ssh
commit
save
exit

Teil 1f-b: Per SSH vom Laptop (zuerst RTR-ISP)

Öffne auf dem Laptop das Windows-Terminal (Rechtsklick auf Start → Terminal).
Verbinde dich mit RTR-ISP:
ssh vyos@10.99.0.11
Bei Are you sure you want to continue connecting gibst du yes ein. Dann kommt das vorläufige Passwort.
Erstelle im Passwortmanager ein starkes Passwort für RTR-ISP. Verwende kein einfaches Anführungszeichen ' darin.
Gib diese Befehle einzeln ein. <NEUES_PASSWORT> ersetzt du durch das Passwort aus dem Passwortmanager, die Anführungszeichen bleiben stehen:
configure
set system host-name RTR-ISP
set interfaces ethernet eth3 description MGMT
set service ssh listen-address 10.99.0.11
set system login user vyos authentication plaintext-password '<NEUES_PASSWORT>'
commit
save
exit
exit

Teil 1f-c: Dasselbe für RTR-A und RTR-B

Erstelle für RTR-A ein eigenes Passwort im Passwortmanager. ssh vyos@10.99.0.12, dann:
configure
set system host-name RTR-A
set interfaces ethernet eth2 description MGMT
set service ssh listen-address 10.99.0.12
set system login user vyos authentication plaintext-password '<NEUES_PASSWORT>'
commit
save
exit
exit
Erstelle für RTR-B ein eigenes Passwort. ssh vyos@10.99.0.13, dann:
configure
set system host-name RTR-B
set interfaces ethernet eth2 description MGMT
set service ssh listen-address 10.99.0.13
set system login user vyos authentication plaintext-password '<NEUES_PASSWORT>'
commit
save
exit
exit

So prüfst du:

Teste im Windows-Terminal die Erreichbarkeit:
ping 10.99.0.11
ping 10.99.0.12
ping 10.99.0.13

Alle drei antworten.

Melde dich bei jedem Router neu an, zum Beispiel ssh vyos@10.99.0.11. Das neue Passwort funktioniert und die Eingabezeile zeigt den Namen, zum Beispiel vyos@RTR-ISP:~$.

Interfaces anzeigen:
show interfaces

Beim MGMT-Interface stehen die richtige Adresse, die Beschreibung MGMT und der Status u/u.




