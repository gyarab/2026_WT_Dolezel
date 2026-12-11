# Game Pexeso
 
**Autor:** [Antonín Doležel]
 
---
 
## 1. Herní logika
 
### Začátek hry
- Na ploše je **24 karet** (12 dvojic herních předmětů), všechny **rubem nahoru** (obrázek `img/rub.png`).
- Z 12 obrázků se vytvoří 12 dvojic a jejich pořadí se **náhodně zamíchá**.
- Počítadla: **Tahy 0**, **Páry 0 / 12**, **Čas 0:00**. Čas zatím neběží.
- Zobrazí se **Rekord** (nejmenší počet tahů z `localStorage`), nebo „–“, pokud ještě žádný není.
 
### Co hráč dělá
Klikáním otáčí karty rubem nahoru → lícem. V jednom tahu otočí **dvě karty**.
 
### Co se stane po kliknutí
1. **První kliknutí na kartu** – karta se otočí lícem a zůstane odkrytá. Je-li to úplně první klik ve hře, spustí se čas.
2. **Druhé kliknutí na jinou kartu** – karta se otočí, **tahy +1** a obě odkryté karty se porovnají:
   - **Shoda** → obě karty zůstanou odkryté, zvýrazní se zeleně a už je nelze klikat. **Páry +1**.
   - **Neshoda** → obě zůstanou 1 sekundu vidět, potom se otočí zpět rubem nahoru.
3. Během 1sekundové pauzy po neshodě jsou **kliky zablokované** (nelze otočit třetí kartu).
4. Klik na už odkrytou kartu, nebo dvakrát na tu samou kartu, se ignoruje.
 
### Co se počítá
- **Tahy** – každá dvojice otočených karet je 1 tah.
- **Páry** – počet nalezených dvojic (0–12).
- **Čas** – sekundy od prvního kliknutí do nalezení posledního páru.
- **Rekord** – nejmenší počet tahů při výhře, ukládá se do `localStorage`.
 
### Konec hry
- Hra končí, když je nalezeno všech **12 párů**. Čas se zastaví a zobrazí se hláška „Level dokončen! Tahy: X, čas: M:SS“. Je-li X menší než rekord, rekord se přepíše.
- Prohra neexistuje, počet tahů ani čas nejsou omezené.
 
### Tlačítko Nová hra
Zastaví a vynuluje čas, vynuluje tahy a páry, otočí všechny karty rubem nahoru, **znovu je zamíchá** a skryje hlášku o konci hry. Rekord zůstává.
 
---
 
## 2. Uživatelské rozhraní
 
### Sekce stránky
| Sekce | Obsah |
|---|---|
| **Navbar** | logo/název, odkazy Hra, Pravidla, tlačítko Nová hra |
| **Hero** | nadpis „Game Pexeso“, krátký podtitul, tlačítko „Start“ (skok na hru) |
| **Hra** | panel s počítadly (Tahy, Páry, Čas, Rekord), mřížka karet, tlačítko Nová hra, hláška o konci |
| **Pravidla** | 3 karty: Cíl hry, Jak hrát, Jak se počítá skóre |
| **Patička** | jméno autora, rok, odkaz na GitHub |
 
### Responzivita (Bootstrap)
- **Mobil (výchozí):** navbar sbalený do hamburgeru; počítadla ve 2 řádcích nad mřížkou; pexeso má **4 sloupce** (6 řad); karty jsou čtvercové a vyplní šířku obrazovky; tlačítko Nová hra přes celou šířku; pravidla pod sebou.
- **Od MD (≥ 768 px):** navbar rozbalený; pexeso má **6 sloupců** (4 řady); počítadla v jednom řádku; pravidla ve 3 sloupcích (`col-md-4`).
 
### Wireframy
![Wireframe desktop](wireframe-deskotp.png)
![Wireframe mobil](wireframe-mobile.png)
 
---
 
## 3. Assets
 
Všechny obrázky jsou ve složce `hra/img/`, ve formátu PNG/JPG, zmenšené na šířku ~400 px, s názvy malými písmeny bez diakritiky a mezer. **Zdroj a licenci u každého obrázku doplň** (např. kenney.nl nebo OpenGameArt.org, obojí s volnými licencemi).
 
| Soubor | K čemu slouží | Odkud |
|---|---|---|
| `img/gamepad.png` | líc karty – ovladač | doplnit |
| `img/joystick.png` | líc karty – arkádový joystick | doplnit |
| `img/trofej.png` | líc karty – trofej | doplnit |
| `img/mince.png` | líc karty – mince | doplnit |
| `img/srdce.png` | líc karty – život (srdce) | doplnit |
| `img/mec.png` | líc karty – meč | doplnit |
| `img/stit.png` | líc karty – štít | doplnit |
| `img/klic.png` | líc karty – klíč | doplnit |
| `img/lektvar.png` | líc karty – lektvar | doplnit |
| `img/koruna.png` | líc karty – koruna | doplnit |
| `img/raketa.png` | líc karty – raketa | doplnit |
| `img/duch.png` | líc karty – duch | doplnit |
| `img/rub.png` | rub všech karet | doplnit |
| `wireframe-desktop.jpg` | wireframe desktopové verze | vlastní kresba |
| `wireframe-mobil.jpg` | wireframe mobilní verze | vlastní kresba |
 
Každý líc se použije 2× (12 obrázků = 12 dvojic = 24 karet).