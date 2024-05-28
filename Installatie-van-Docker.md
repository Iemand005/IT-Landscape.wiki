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

(Voor meer uitleg over het installeren van WSL 2, raadpleeg de [Microsoft documentatie](https://learn.microsoft.com/nl-be/windows/wsl/install).)

#### Docker met Hyper-V

1. Druk op <kbd>Win</kbd> + <kbd>R</kbd>.
2. Typ `optionalfeatures`.
3. Druk op <kbd>Enter</kbd>.
4. Zoek in de lijst naar Hyper-V.
5. Vink het aan en druk op OK (of <kbd>Enter</kbd>).
6. Wacht tot het installatieprogramma klaar is met de Windows componenten te installeren en herstart vervolgens.

### Docker Desktop starten

1. Klik op het zoek icoontje in de taakbalk en voer `Docker` in.

![image](https://docs.docker.com/desktop/install/images/docker-app-search.png)

2. Als u dit item te zien krijgt, klikt u er op of drukt u op <kbd>Enter</kbd>.
3. Lees de voorwaarden en klik op `Accept` als u deze aanvaard.

## Mac OS

#### Software vereisten

- Een van de 3 meest recente versies van Mac OS.

#### Hardware vereisten

- 4GB RAM geheugen



## Linux

### Docker downloaden voor Linux
