# DWQFlexRemote
Node-red application for remote control of the Flexradio with club multiuser Control of access, usability and statistics

# OL6D Remote Station – Node-RED Dashboard (ver. 2.2)

🇬🇧 **[Read in English](#english-version)**

Kompletní ovládací, monitorovací a ochranné rozhraní v **Node-RED** pro dálkově ovládanou radioamatérskou stanici **OL6D**. Projekt běží na **Raspberry Pi** a zajišťuje správu operátorů s individuálními oprávněními, integraci s transceiverem **FlexRadio**, softwarovou ochranu koncového zesilovače (ALC), řízení anténního systému včetně propojení se **Stream Deckem**, sledování aktivity na pásmu, ovládání napájení, dlouhodobé statistiky využití stanice i monitoring teplot z jednoho webového dashboardu.

![OL6D Dashboard Preview](images/dashboard-preview.png)

---

## Struktura menu dashboardu

Rozhraní dashboardu je rozděleno do 8 přehledných sekcí v levém navigačním menu:

* **`Powers`** – hlavní přehledová obrazovka: centrální zapínání/vypínání stanice, napájení periferií, přihlašování operátorů, limity výkonu a aktivita uživatele (Login/Idle).
* **`Radio`** – ovládání a stavové informace transceiveru FlexRadio.
* **`Antennas`** – ovládání 1:3 výkonového splitteru (4O3A) a směrování anténního systému 4SQ na 40 m.
* **`Temperature`** – monitoring teplot z čidel DS18B20 (aktuální hodnoty, grafy vývoje a podklad pro automatizaci).
* **`RF-KIT amp`** – telemetrie, stav a řízení koncového zesilovače RF-KIT 1,5 kW včetně integrovaného anténního přepínače.
* **`Settings`** – konfigurační parametry stanice a dashboardu.
* **`Version`** – informace o aktuální verzi dashboardu a přehled změn.
* **`HAM Databáze`** – dlouhodobé statistiky využití stanice jednotlivými operátory.

![Struktura menu dashboardu](images/MenuStructure.png)

---

## Hlavní funkce a vlastnosti

### 1. Správa operátorů a autentizace (`User activity`)
* **Výběr a ověření operátora:** Přihlášení konkrétního operátora ze seznamu (např. `OK1DWQ`, `OK7PJ`, `SP4WRF`, režim `Contest`) nebo uvolnění stanice stavem `Free`.
* **Heslo pro povolení výkonu (`Password! – necessary for power`):** Odemknutí plného oprávnění a vyšších výkonových limitů je chráněno individuálním heslem operátora.
* **Globální stav stanice:** Aktivní operátor je uložen v globální proměnné `userActive`, na kterou navazují pravidla oprávnění, načítání profilů rádia i zápis do statistik.

### 2. Hlídání oprávnění – výkon, druh provozu a pásmo
* **Individuální limity podle druhu provozu:** Každý operátor má přiděleny maximální povolené výkony zvlášť pro jednotlivé druhy provozu (např. `DIGI: 850 W | SSB: 1600 W | CW: 1500 W`).
* **Kontrola oprávnění pásma a módu:** Systém průběžně vyhodnocuje aktuálně naladěné pásmo a zvolený druh provozu na transceiveru a porovnává je s oprávněním přihlášeného operátora (např. dle povolovacích podmínek nebo klubových pravidel).
* **Okamžitá zpětná vazba na dashboardu:** Aktuálně platné výkonové limity se zobrazují přímo v panelu `User activity` a při změně nebo kontrole oprávnění vyskočí upozornění **Allowed Power Limit**.

![Allowed Power Limit](images/RestrictionAccess.png)

### 3. Softwarové ALC a ochrana koncového zesilovače (PA)
* **Průběžný dohled nad výstupním výkonem:** Node-RED v reálném čase sleduje aktuální výstupní výkon koncového zesilovače a porovnává jej s povoleným limitem pro daného operátora a druh provozu.
* **Okamžitý zásah při překročení limitu:** Jakmile výstupní výkon překročí stanovenou mez, systém zasáhne ve dvou krocích:
  1. **Ihned zastaví vysílání (TX Stop)**, aby nedošlo k přebuzení koncového stupně nebo porušení povoleného výkonu.
  2. **Automaticky sníží budící výkon transceiveru FlexRadio o 30 %**, takže při dalším zaklíčování operátor vysílá s bezpečným buzením.

### 4. Sledování aktivity operátora – Login & Idle Time (`User activity`)
* **Přehled v reálném čase:** Na hlavní záložce dashboardu (`Powers`) se každou sekundu aktualizuje:
  * **Login:** celková doba od přihlášení aktuálního operátora,
  * **Idle:** doba nečinnosti od posledního zaklíčování (PTT) nebo změny kmitočtu (VFO).
* **Automatický reset nečinnosti:** Jakýkoliv impuls z logiky rádia (zaklíčování PTT nebo přeladění VFO přes uzel `TX_FREQ_UPDATE`) okamžitě vynuluje Idle časovač. Ostatní operátoři tak na první pohled poznají, zda je stanice aktivně využívána.

### 5. Integrace s FlexRadio – Přepínání Globálních profilů
* **Načtení profilu na jedno kliknutí:** Tlačítko **NAČÍST PROFIL** (`Force Global Profile`) vygeneruje a odešle příkaz `profile global load <JménoProfilu>` přímo do FlexRadia.
* **Automatický výchozí profil:** Při uvolnění stanice (stav `Free`) skript automaticky načte profil `Default`; u přihlášeného operátora načte profil odpovídající jeho volací značce.

### 6. Řízení napájení a periferií (`Powers`)
* **Central ON/OFF:** Hlavní spínač pro centrální zapnutí/vypnutí napájení stanice.
* **Ovládání a indikace klíčových prvků:**
  * `FLEX POWER` – napájení transceiveru FlexRadio
  * `AMP1 PWR` – napájení koncového zesilovače
  * `Operate` – přepnutí zesilovače do režimu Operate / Standby
  * `Rotator Ctrl` – napájení a stav ovládání anténního rotátoru

### 7. Ovládání anténního systému (`Antennas`)
* **4O3A 1:3 výkonový splitter (`Splitter1/3`):** Ovládání přepínače **4O3A** pro distribuci výstupního výkonu koncového zesilovače do jedné, dvou nebo všech tří antén (zobrazení aktivní cesty např. `TRX-ANT1`, `Split ANT1/2`, `TRX-ANT2`).
* **Směrování 4SQ na pásmu 40 m (`-- 4SQ 40m --`):** Na stejném panelu je umístěna přehledná směrová růžice pro přepínání jednotlivých směrů anténního systému 4-Square s vizuální indikací aktuálně zvoleného směru.
* **Automatické přepínání ostatních antén:** Ostatní antény jsou přepínány automaticky integrovaným čtyřcestným anténním přepínačem v lineárním zesilovači **RF-KIT 1,5 kW**.
* **Softwarový PTT interlock:** Přepínání antén je jištěno softwarovým PTT interlockem, který zabraňuje přepnutí anténního systému pod výkonem během vysílání.

![Ovládání anténního systému – Splitter 1/3 a 4SQ 40m](images/antennas.png)

### 8. Integrace se Stream Deckem (Web Services pro contest provoz)
* **Web Services API:** Node-RED vystavuje webové služby (HTTP endpointy), které umožňují obousměrnou komunikaci s hardwarovou klávesnicí **Stream Deck**.
* **Přepínání a indikace bez opuštění deníku:** Přímo na tlačítkách Stream Decku se zobrazuje aktuální stav směrování antény a jedním stiskem lze směr okamžitě přepnout.
* **Ideální pro contestový provoz:** Operátor nemusí myší překlikávat z okna contestového deníku do prohlížeče s dashboardem, takže neztrácí fokus při zapisování spojení ani tempo v závodě.

### 9. Dlouhodobé statistiky využití stanice (`HAM Databáze`)
* **Přehled po operátorech a obdobích:** Záložka `HAM Databáze` zobrazuje dlouhodobé statistiky formou přehledného sloupcového grafu pro jednotlivé operátory a režimy (např. `Contest`, `OK1DWQ`, `OK7PJ`, `SP4WRF`). Pomocí rozbalovacího menu **Zobrazit statistiku za** lze přepínat sledované časové období (např. *Minulý měsíc*).
* **Poměrové vyhodnocení vytížení stanice:** Statistika slouží jako praktický podklad pro vyhodnocení, v jakém poměru jednotliví operátoři stanici během sledovaného období využívali (např. pro klubový přehled aktivity nebo spravedlivé rozpočítání provozních nákladů).
* **Poznámka k metodice:** Sledovaný údaj představuje kumulativní součet vzorků okamžitého vyzářeného výkonu v čase. Jedná se **výhradně o poměrový ukazatel** vzájemného využití stanice, nikoli o přesně měřenou fyzikální veličinu (nejde o kalibrované měření spotřeby energie v kWh).

![Dlouhodobé statistiky – HAM Databáze](images/ham-database-stats.png)

### 10. Monitoring teploty a možnosti automatizace (`Temperature`)
* **Škálovatelné měření až z 256 čidel:** Systém umožňuje současně sledovat teplotu až z **256 digitálních čidel DS18B20** (např. po sběrnici 1-Wire) rozmístěných po stanici – od teploty v hamshacku (`HamShack`) přes rozvaděče, zdroje až po venkovní teplotu nebo vybrané části anténní techniky.
* **Vizualizace v reálném čase i v historii:** Každé sledované místo lze zobrazit jak na přehledném budíku (gauge) s aktuální teplotou, tak v liniovém grafu vývoje teploty v čase.
* **Připraveno pro navazující automatizaci:** Naměřené hodnoty v Node-RED lze snadno využít jako spouštěče pro automatické řízení zázemí stanice, například:
  * **aktivní chlazení / větrání** hamshacku nebo rozvaděče při překročení nastavené letní teploty,
  * **zimní přihřívání** (temperování) nevytápěné remote kóty proti mrazu a kondenzaci vlhkosti,
  * **bezpečnostní alarmy a notifikace** při nebezpečném přehřátí nebo poklesu teploty pod kritickou mez.

![Monitoring teploty – DS18B20 HamShack](images/temperature.png)

---

## Požadavky

* **Hardware:** Raspberry Pi (nebo jiný Linux server v síti stanice), FlexRadio transceiver, koncový zesilovač **RF-KIT 1,5 kW** (se 4cestným anténním přepínačem), anténní přepínač **4O3A** (1:3 splitter) a přepínač pro 4SQ, síťová relé / ovládání napájení, teplotní čidla DS18B20 (1-Wire), volitelně **Stream Deck**
* **Software:**
  * Node-RED
  * `node-red-dashboard`
  * *(doplň další použité palety ze souboru `~/.node-red/package.json`, např. `node-red-contrib-flexradio`, 1-Wire / DS18B20 uzel, databázový uzel apod.)*

---

## Instalace a zprovoznění

### 1. Import skriptu do Node-RED
1. Stáhni soubor `flows.json` z tohoto repozitáře.
2. Otevři editor Node-RED v prohlížeči.
3. V pravém horním menu zvol **Import** (nebo `Ctrl + I`), vlož obsah `flows.json` a klikni na **Import**.
4. Klikni na **Deploy**.

### 2. Přizpůsobení pro vlastní stanici
* **Operátoři, hesla a limity:** V záložce `User_login` uprav seznam operátorů, jejich hesla a výkonové/pásmové limity pro `DIGI`, `SSB` a `CW`. Názvy operátorů by měly odpovídat názvům Globálních profilů ve FlexRadiu.
* **Softwarové ALC:** Ověř napojení vstupu aktuálního výstupního výkonu z měřiče/PA a výstupu pro ovládání TX a budícího výkonu FlexRadia.
* **Anténní přepínání a Stream Deck:** Nastav IP adresy/ovládací výstupy pro 4O3A splitter a 4SQ přepínač a ověř URL endpointy Web Services v konfiguraci tlačítek Stream Decku.
* **Propojení událostí aktivity:** V záložce `Station master` zkontroluj napojení uzlů `TX_FREQ_UPDATE` (vstup ze změny PTT/VFO) a `USER_LOGIN_UPDATE` (vstup z přihlášení uživatele).
* **Teplotní čidla:** Zkontroluj povolení 1-Wire rozhraní na Raspberry Pi (`raspi-config`) a přiřaď adresy svých čidel DS18B20.
* **Síťové parametry:** Nastav IP adresu svého FlexRadia, PA a reléových modulů.

### 3. Automatické spouštění po restartu Raspberry Pi
Aby se dashboard po výpadku napájení nebo restartu sám spustil, povol službu `systemd`:

```bash
sudo systemctl enable nodered.service
sudo systemctl start nodered.service
