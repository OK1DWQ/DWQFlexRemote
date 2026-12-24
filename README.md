# DWQFlexRemote
Node-red application for remote control of the Flexradio with club multiuser Control of access, usability and statistics

# OL6D Remote Station – Node-RED Dashboard

Kompletní ovládací a monitorovací rozhraní v **Node-RED** pro dálkově ovládanou radioamatérskou stanici **OL6D**. Projekt běží na **Raspberry Pi** a zajišťuje přehlednou správu operátorů, integraci s transceiverem **FlexRadio**, sledování aktivity na pásmu a ovládání staničního zázemí z jednoho webového dashboardu.

![Dashboard Preview](images/dashboard-preview.png)
*(Sem vlož screenshot svého hlavního dashboardu `Powers`.)*

---

## Hlavní funkce a vlastnosti

### 1. Správa operátorů a přihlašování (`User_login`)
* **Výběr aktivního operátora:** Přepínání mezi registrovanými operátory (např. `OK1DWQ`, `OK7PJ`, režim `Contest`) nebo uvolnění stanice stavem `Free`.
* **Globální stav stanice:** Aktuálně přihlášený operátor je uložen v globální proměnné `userActive`, na kterou reagují ostatní části flow (např. nastavení limitů výkonu nebo profilů rádia).

### 2. Sledování aktivity operátora – User Idle Time & Uptime (`Powers` / `Master Central`)
* **Přehled v reálném čase:** Na hlavní záložce dashboardu (`Powers`, skupina `Master Central`) se každou sekundu aktualizuje stav aktuálního operátora:
  * volací značka přihlášeného uživatele,
  * **Přihlášen:** celková doba od přihlášení operátora,
  * **Idle:** doba nečinnosti od posledního zaklíčování (PTT) nebo změny kmitočtu (VFO).
* **Automatický reset nečinnosti:** Jakýkoliv impuls z logiky rádia (zaklíčování PTT nebo přeladění VFO přes uzel `TX_FREQ_UPDATE`) okamžitě vynuluje Idle časovač. Ostatní operátoři tak na první pohled vidí, zda je stanice skutečně aktivně využívána, nebo ji někdo zapomněl uvolnit.

### 3. Integrace s FlexRadio – Přepínání Globálních profilů
* **Načtení profilu na jedno kliknutí:** Tlačítko **Načíst Profil** (`Force Global Profile`) ve skupině `User activity` vygeneruje a odešle příkaz `profile global load <JménoProfilu>` přímo do FlexRadia.
* **Automatický návrat na výchozí profil:** Pokud je stanice uvolněna (stav `Free`), skript automaticky načte profil `Default`. Jinak načte profil odpovídající volací značce aktuálně přihlášeného operátora.

### 4. Řízení napájení a staničních periferií *(k doplnění z `flows.json`)*
* **Napájení (`Powers`):** *(doplň např. ovládání relé, zdrojů, zapínání rádia/PA)*
* **Antény a rotátory:** *(doplň např. přepínání antén, ovládání rotátorů, azimutální mapu)*
* **Telemetrie a ochrany:** *(doplň např. měření výkonu, SWR, teploty, napětí, limity výkonu)*

---

## Požadavky

* **Hardware:** Raspberry Pi (nebo jiný Linux server v síti stanice) + FlexRadio transceiver
* **Software:**
  * Node-RED
  * `node-red-dashboard`
  * *(doplň další použité palety, např. `node-red-contrib-flexradio`, MQTT, GPIO apod.)*

---

## Instalace a zprovoznění

### 1. Import skriptu do Node-RED
1. Stáhni soubor `flows.json` z tohoto repozitáře.
2. Otevři editor Node-RED v prohlížeči.
3. V pravém horním menu zvol **Import** (nebo stiskni `Ctrl + I`), vlož obsah `flows.json` a klikni na **Import**.
4. Klikni na **Deploy**.

### 2. Přizpůsobení pro vlastní stanici
* **Operátoři a profily:** V záložce `User_login` uprav seznam volacích značek v přihlašovací roletce tak, aby názvy odpovídaly názvům Globálních profilů uložených ve tvém FlexRadiu (případně uprav mapování ve function nodu `Vytvoř příkaz pro profil`).
* **Propojení událostí aktivity:** V záložce `Station master` zkontroluj napojení uzlů `TX_FREQ_UPDATE` (vstup ze změny PTT/VFO) a `USER_LOGIN_UPDATE` (vstup z přihlášení uživatele).
* **IP adresy a porty:** Nastav IP adresu svého FlexRadia a případných dalších síťových periferií.

### 3. Automatické spouštění po restartu Raspberry Pi
Aby se dashboard po výpadku proudu nebo restartu Raspberry Pi sám spustil, povol systémovou službu `systemd`:

```bash
sudo systemctl enable nodered.service
sudo systemctl start nodered.service
