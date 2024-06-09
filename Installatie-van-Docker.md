# Hoe installeer je Docker

## Docker downloaden

|         |                                    x64                               |                                   AMD64                              |
|--------:|:--------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| Windows | [Download .exe](https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe)                                                 |
|  Mac OS | [Download .dmg](https://desktop.docker.com/mac/main/amd64/Docker.dmg)|[Download .dmg](https://desktop.docker.com/mac/main/arm64/Docker.dmg) |
|  Debian | [Download .deb]( https://desktop.docker.com/linux/main/amd64/149282/docker-desktop-4.30.0-amd64.deb)                                        |
|  Fedora | [Download .rpm](https://desktop.docker.com/linux/main/amd64/149282/docker-desktop-4.30.0-x86_64.rpm)                                        |

Alle downloads zijn ook beschikbaar in [het Docker download archief](https://download.docker.com/)


## Windows

### Vereisten

#### Software vereisten

|  Onderdeel | Minimum versie | Aangeraden versie | Architectuur |
|-----------:|:---------------|:------------------|:-------------|
|       WSL  | 1.1.3.0        | 1.1.3.0           | 64-bit       |
| Windows 11 | 21H2           | 21H2              | 64-bit       | 
| Windows 10 | 21H2 (19044)   | 22H2 (19045)      | 64-bit       |

#### Hardware vereisten

- 64-bit processor met [Second Level Address Translation (SLAT)](https://en.wikipedia.org/wiki/Second_Level_Address_Translation)
- 4GB RAM geheugen
- Hardware virtualisatie in BIOS. ([meer informatie](https://docs.docker.com/desktop/troubleshoot/topics/#virtualization))

### Onderdelen inschakelen voor Docker

Je mag kiezen tussen WSL en Hyper-V om Docker op te installeren. Als het niet uit maakt mag je WSL 2 gebruiken.

#### Docker met WSL 2

1. Druk op <kbd>Win</kbd> + <kbd>R</kbd>.
2. Typ `optionalfeatures`.
3. Druk op <kbd>Enter</kbd>.
4. Zoek in de lijst naar Windows Subsysteem voor Linux.
5. Vink het aan en druk op OK (of <kbd>Enter</kbd>).
6. Wacht tot het installatieprogramma klaar is met de Windows componenten te installeren en herstart vervolgens.

#### Docker met Hyper-V

1. Druk op <kbd>Win</kbd> + <kbd>R</kbd>.
2. Typ `optionalfeatures`.
3. Druk op <kbd>Enter</kbd>.
4. Zoek in de lijst naar Hyper-V.
5. Vink het aan en druk op OK (of <kbd>Enter</kbd>).
6. Wacht tot het installatieprogramma klaar is met de Windows componenten te installeren en herstart vervolgens.

### Installatie

1. Open `Docker Desktop Installer.exe`
<img width="232" alt="image" src="https://github.com/Iemand005/IT-Landscape/assets/65569591/6cb651af-8bbb-4f52-8b65-cb57051422e3">

2. Klik op `OK`

<img width="531" alt="image" src="https://github.com/Iemand005/IT-Landscape/assets/65569591/cde81f80-72a6-40fb-b25d-d0609b261e56">

3. Wacht tot de installatie voltooid is.

<img width="531" alt="image" src="https://github.com/Iemand005/IT-Landscape/assets/65569591/a1bbe738-a3aa-4605-916d-93ed08712c8a">

4. Nadat de installatie voltooid is moet je opnieuw opstarten om de installatie af te ronden.

<img width="531" alt="image" src="https://github.com/Iemand005/IT-Landscape/assets/65569591/6c7eb2cb-9e16-4730-bd7c-90079be46952">


### Docker Desktop starten

1. Klik op het zoek icoontje in de taakbalk en voer `Docker` in.

![image](https://docs.docker.com/desktop/install/images/docker-app-search.png)

2. Als u dit item te zien krijgt, klikt u er op of drukt u op <kbd>Enter</kbd>.
3. Lees de voorwaarden en klik op `Accept` als u deze aanvaard.

## Mac OS

### Vereisten

#### Software vereisten

- Een van de 3 meest recente versies van Mac OS.

#### Hardware vereisten

- 4GB RAM geheugen.

### Installatie

1. Open `Docker.dmg` en sleep Docker naar de `Applications` map.
![image](https://github.com/Iemand005/IT-Landscape/assets/65569591/49188c96-16db-415f-a6f1-ac083c770b81)

2. Open Docker in de `Applications` map.
3. Klik op `Accept` om door te gaan.
![image](https://github.com/Iemand005/IT-Landscape/assets/65569591/1c95cdf2-69b8-4ff5-89e9-2974a9292456)

4. Kies een van de opties:
    - Use recommended settings (Vereist beheerderswachtwoord).
    - Use advanced settings ([Meer informatie](https://docs.docker.com/desktop/settings/mac/#advanced)).

Klik op `Finish`.


## Linux

### Vereisten

#### Software vereisten

- 64-bit kernel and CPU support for virtualization.
- KVM virtualization support ([meer informatie](https://docs.docker.com/desktop/install/linux-install/#kvm-virtualization-support))
- QEMU must be version 5.2 or later. 
- systemd, init, system.
- Gnome, KDE, of MATE Desktop omgeving.
- Gnome ondersteund geen menubalk icoontjes. Hiervoor heb je een Gnome extensie nodig als [AppIndicator](https://extensions.gnome.org/extension/615/appindicator-support/).

#### Hardware vereisten

- 4GB RAM geheugen.

### Installatie

Gebruik het installatieprogramma voor je specifieke distributie.

Op Debian gebaseerde distributies (zoals Ubuntu en Kali Rolling) kan je dpkg gebruiken om het .deb bestand te installeren:

```sh
dpkg -i docker.deb
```

Op Redhat gebaseerde distrubties (zoals Fedora) kan je rpm gebruiken:

```sh
rpm -i docker.rpm
```

Je kan ook apt gebruiken om de installatie uit te voeren als je de repository van docker toevoegt. Op Kali Rolling is dit bijvoorbeeld:

```sh
sudo apt install -y docker.io
```

