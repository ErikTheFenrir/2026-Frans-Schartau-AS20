# Applied Script (AS20) – Övningsrepository

Detta repository samlar skript och laborationer för kursen **Applied Script (20p)** inom utbildningen **IT- och cybersäkerhetsspecialist (CS26)**. Fokus ligger på automatisering med Bash och Python i Linux-miljö, versionshantering med Git/GitHub samt praktisk cybersäkerhet.

## Översikt över övningar

| Katalog | Övning | Huvudskript | Beskrivning |
| --- | --- | --- | --- |
| [`1-mini-linux/`](./1-mini-linux/) | Övning 0 & 1: Linux Recon & GitHub | `script.sh` | Bash-skript för lokal informationsinsamling (användare, OS, hårdvara, nätverk) samt konfiguration av Git, `.gitignore` och GitHub. |
| [`2-mini-hash/`](./2-mini-hash/) | Övning 2: MD5 Hash Cracker | `safe-hash.py`, `crack-hash.sh` | Generering av kryptografiskt slumpade numeriska lösenord och MD5-hashar i Python, analys av rainbow tables samt mask-attacker med Hashcat och samarbete via Fork & Pull Request. |

## Katalogstruktur

text
as20/
├── README.md
├── 1-mini-linux/
│   ├── .gitignore
│   ├── README.md
│   ├── dump.png
│   └── script.sh
└── 2-mini-hash/
    ├── README.md
    ├── crack-hash.sh
    ├── my_passwords.txt
    ├── pwned.png
    └── safe-hash.py

# Linux Recon Script (AS20 – Övning 1)

Ett Bash-skript som automatiserar grundläggande lokal systemrekognosering (recon) i Linux-miljöer. Skriptet samlar in information om användare, operativsystem, hårdvara och nätverk för att ge en snabb överblick över systemets status och eventuella säkerhetsbrister.

## Filer i katalogen

| Fil | Beskrivning |
| --- | --- |
| `script.sh` | Bash-skript som samlar in systeminformation (minst 10 kommandon). |
| `dump.png` | Skärmdump som visar utdata när skriptet körs i terminalen. |
| `.gitignore` | Exkluderar genererade utdatafiler (`*.txt`) från att laddas upp till GitHub. |
| `README.md` | Dokumentation och körinstruktioner för övningen. |

## Vad skriptet samlar in

Skriptet automatiserar informationsinsamling inom följande kategorier:
* **Användare:** Aktuell användare (`$USER`), konton med aktivt shell (`/etc/passwd`) samt senaste inloggningar (`last`).
* **Program & System:** OS- och kernelinformation (`uname -a`), värdnamn och maskintyp (`hostnamectl`) samt drifttid (`uptime`).
* **Hårdvara:** CPU- och RAM-information (`lscpu`, `free`), diskutrymme och monterade partitioner (`df`, `lsblk`) samt eventuella sensortemperaturer (`sensors`).
* **Nätverk:** Lyssnande TCP/UDP-portar och tillhörande processer (`ss -tulnp`), etablerade anslutningar (`ss -tunp`) samt ARP-tabell (`ip neighbour`).

## Användning

Gör skriptet körbart och starta det i terminalen:

bash
chmod +x script.sh
./script.sh

## `2-mini-hash/README.md` (Övning 2)


# MD5 Hash Cracker med Hashcat (AS20 – Övning 2)

I denna övning undersöks hur MD5-hashar genereras, var gränsen går för uppslag i rainbow tables (CrackStation) och hur man knäcker hashade lösenord med hjälp av mask-attacker i Hashcat. Övningen inkluderar även en *Crack Challenge* med samarbetsflöde via GitHub (Fork & Pull Request).

> **Säkerhetsnotering:** MD5 är kryptografiskt osäkert och används här uteslutande i utbildningssyfte. I produktionsmiljöer bör moderna lösenordshashfunktioner som Argon2 eller bcrypt användas.

## Filer i katalogen

| Fil | Beskrivning |
| --- | --- |
| `safe-hash.py` | Python-skript som använder `secrets` för att generera 10 kryptografiskt slumpade numeriska lösenord och skriva ut rena MD5-hashar. |
| `my_passwords.txt` | Textfil innehållande 10 genererade MD5-hashar (en per rad) för utmaningen. |
| `crack-hash.sh` | Bash-skript som kör en mask-attack med Hashcat (`-m 0 -a 3`) och visar knäckta lösenord. |
| `pwned.png` | Skärmdump från labbpartner (inmergad via Pull Request) som visar `Recovered: 10/10`. |
| `README.md` | Dokumentation, lösenordspolicy, körinstruktioner och bevisbild. |

## Lösenordspolicy (Password Policy)

Hasharna i `my_passwords.txt` följer följande policy för att ligga utanför vanliga rainbow tables men samtidigt kunna knäckas inom rimlig tid i en virtuell maskin:
* **Antal hashar:** 10 st
* **Algoritm:** MD5 (osaltad)
* **Format:** 11 siffror `[0-9]`
* **Hashcat-mask:** `?d?d?d?d?d?d?d?d?d?d?d`

### Observation: Rainbow Tables (CrackStation)
Vid tester med ökande numerisk lösenordslängd i CrackStation slutade uppslagstabellerna hitta matchningar vid **9 siffror**. Längre lösenord gör att antalet möjliga kombinationer växer exponentiellt ($10^n$), vilket snabbt gör förgenererade tabeller opraktiska i lagringsutrymme.

## Användning

### 1. Generera hashar
Gör Python-skriptet körbart, generera 10 hashar och spara dem till `my_passwords.txt`:

bash
chmod +x safe-hash.py
./safe-hash.py > my_passwords.txt
wc -l my_passwords.txt
