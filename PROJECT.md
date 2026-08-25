# PROJECT.md — Svadobný web Veronika & Matúš

> Tento súbor je **kontextový dokument pre AI agentov** (a ľudí), ktorí prichádzajú do projektu bez histórie. Obsahuje to, čo nie je možné odvodiť priamo z kódu — zámery, dohody, kontakty, termíny a pravidlá pre vlastnú údržbu.

---

## 1. O projekte

Statická HTML webstránka — svadobná pozvánka pre hostí svadby **Veroniky a Matúša**.

- **Termín svadby:** sobota **29. 8. 2026**, obrad o **15:00**
- **Miesto:** Statek Opajda · Horní Rožínka 4 · 592 51 Dolní Rožínka · Kraj Vysočina, ČR
- **Jazyky webu:** **slovenčina (primárny)** a **čeština (sekundárny)**. Pri prvej návšteve sa jazyk určí podľa regiónu hosťa (ČR → CZ, SR → SK, inak SK) — viď [Sekcia 8](#8-i18n-workflow--dvojjazyčné-texty). Preferencia sa ukladá do `localStorage` pod kľúčom `lang`.
- **Jazyk pre komunikáciu s ľudským vývojárom:** slovenčina

### Cieľ webu
Hostia majú na jednom mieste nájsť všetko potrebné: kde a kedy to je, ako sa tam dostať, kde prespať, čo si obliecť a na koho sa obrátiť, keď treba niečo nahlásiť.

---

## 2. Technický stack

- **Čistý statický web** — žiadny build, žiadny framework, žiadne `node_modules`.
- HTML 5 + CSS 3 + jeden `assets/script.js` (vanilla JS).
- **Google Fonts:** Cormorant Garamond (nadpisy) + Inter (telo).
- **Externé služby:**
  - Google Maps embed (mapa miesta).
  - Synology NAS ženícha — zdieľaný priečinok na nahrávanie fotiek a videí od hostí (viď Sekcia 5).
- **Hosting:** GitHub Pages z repozitára <https://github.com/Euklidex/wedding20260829> (branch `master`), doména **hromadkastesti.eu** je nastavená cez súbor `CNAME` v roote — **nemazať ho**, inak doména prestane fungovať. Push do `master` = zverejnenie zmeny hosťom.

### Ako spustiť lokálne
Stačí otvoriť `index.html` v prehliadači, alebo:
```powershell
# voliteľne pre lepšiu kontrolu fontov a relatívnych ciest
python -m http.server 8000
# potom http://localhost:8000
```

---

## 3. Štruktúra súborov

```
wedding20260829/
├── index.html        # Domovská stránka — hero, countdown, prehľad sekcií
├── program.html      # Časový plán dňa (13:00 → 19:00 a voľná zábava)
├── doprava.html      # Mapa, ako sa dostať, ubytovanie
├── prakticke.html    # Dress code, darčeky, FAQ, kontakty (#kontakt)
├── fotky.html        # Zdieľanie fotiek a videí po svadbe — QR kód + odkaz
├── favicon.svg       # Favicon — dva spojené svadobné prstene (cream + žltý) na tmavozelenom rounded square. Path-only (žiadny &lt;text&gt;), aby fungoval vo všetkých prehliadačoch.
├── assets/
│   ├── style.css     # Všetky štýly, CSS premenné na začiatku (paleta)
│   └── script.js     # i18n + detekcia jazyka, mobilné menu, countdown, lightbox, fade-in
├── files/
│   ├── wedding_edited.png   # Hero foto na domovskej stránke
│   └── qr-fotky.svg         # QR kód na nahrávanie fotiek (viď Sekcia 5)
└── Opajda_files/     # Fotografie miesta (webp) — © opajda.cz
    ├── Opajda_files/
    ├── Krcma_files/
    ├── Pokoje_files/
    ├── Statek_files/
    ├── svatby_files/
    └── ikony/
```

### Nasadenie

Web je **plne nasadený** — `index.html` je skutočná domovská stránka. Dočasná „pracujeme na webe" placeholder stránka bola **zrušená 2026-08-04** (ak by ju niekto potreboval, je v `git log`).

Nasadzuj **všetky** HTML stránky spolu s `assets/`, `files/`, `Opajda_files/`, `favicon.svg` a `CNAME`.

### Spoločné prvky všetkých HTML stránok
Každá stránka má **rovnakú navigáciu** (`<nav class="nav">`) a **rovnakú pätu** (`<footer>`). Pri zmene v jednej stránke (napr. pridanie novej sekcie do navigácie) musíš zmenu **premietnuť do všetkých 5 HTML súborov**.

Aktívny odkaz v navigácii sa vyznačuje cez `class="active"` — každá stránka má `active` len pri svojom odkaze.

### Prepínač jazyka v navigácii
V navigácii je `<div class="lang-switch">` s dvomi `<button class="lang-btn">` — inline SVG vlajočky:
- **SK** — biela/modrá/červená vodorovne **+ štátny znak SR** (červený štít, modré trojvršie, biely dvojkríž). Pásy bez znaku = nie je vlajka SR.
- **CZ** — biela/červená vodorovne + modrý trojuholník z hoist strany.

Aktívny jazyk má `class="active"` a `aria-pressed="true"`. Logiku prepínania má `assets/script.js`.

---

## 4. Kľúčové údaje (zatiaľ platné)

| Údaj | Hodnota | Kde sa objavuje |
|---|---|---|
| Mená | Veronika & Matúš | všade — nav, hero, footer, title |
| Dátum | 29. 8. 2026 (sobota) | všade |
| Čas obradu | 15:00 | `program.html`, countdown v `script.js` |
| Príchod hostí zo Slovenska | 13:00 (hodina navyše na ubytovanie a prezlečenie; obed odporúčame cestou) | `program.html` |
| Príchod hostí z Česka | 14:00 | `program.html` |
| Miesto | Statek Opajda, Horní Rožínka 4 | `doprava.html` (mapa + adresa), footer |
| Druhé ubytovanie | Hostinec u Augustina, Rožná 27, 592 52 Rožná — <https://uaugustina.cz>, 8 km / ~11 min od statku. Rezervácie riešia novomanželia, hostia si nič nezariaďujú. | `doprava.html` |
| Telefón nevesty | +420 606 574 276 (veronikavrbkova10@gmail.com) | `prakticke.html` (sekcia `#kontakt`) |
| Telefón ženícha | +420 727 965 742 (hromadkam@gmail.com) | `prakticke.html` (sekcia `#kontakt`) |
| Cieľový čas countdownu | `2026-08-29T15:00:00+02:00` | `assets/script.js` (blok „Countdown") |
| Doména | hromadkastesti.eu | `CNAME` |

---

## 5. Externé služby / placeholdery

Momentálne **nič nečaká na doplnenie** — hosting aj doména sú vyriešené (viď Sekcia 2).

### Nahrávanie fotiek a videí od hostí (`fotky.html`)

| Čo | Hodnota |
|---|---|
| Cieľová URL (v QR kóde a v tlačidle) | `https://hromadkam.synology.me:5001/sharing/tO08ifgz3` |
| Krátka adresa na prepísanie z papiera | `tinyurl.com/opajda` — presmerúva na tú istú cieľovú URL |
| QR kód | `files/qr-fotky.svg` — **dodaný ženíchom** (ozdobný štýl s guľatými modulmi a srdiečkami v očiach), prefarbený na `#4F6B38` (`--accent-2-dark`) s pozadím `#FAF6E7` (`--bg`). Kontrast 5,55:1, overené dekodérom. **Neťahaj QR z online generátora za behu** — obrázok je zámerne súčasťou repozitára. |

Ak sa zdieľací odkaz na NAS zmení, **musí sa vygenerovať QR nanovo** — nestačí prepísať text na stránke. Ozdobný QR vytvoril ženích externým generátorom, takže si vyžiadaj nový obrázok od neho; ako núdzové riešenie sa dá vygenerovať obyčajný QR lokálne:
```powershell
pip install segno
python -c "import segno; segno.make('NOVA_URL', error='q').save('files/qr-fotky.svg', scale=1, border=2, dark='#4F6B38', light='#FAF6E7')"
```
Po každej výmene QR **over, čo je v ňom naozaj zakódované** (nie len že sa zobrazí) — inak hostia skončia na cudzej adrese.


Ak sem niečo pribudne (analytics, mail provider, fotogaléria od fotografa…), zapíš to aj do Sekcie 2.

---

## 6. Dizajn / paleta

CSS premenné v `assets/style.css` (`:root`):

- `--bg: #FAF6E7` (krémová)
- `--surface: #FAF6E7` — **zámerne rovnaká ako `--bg`**. Celý web má jednotné pozadie; karty, bloky a countdown pruh oddeľuje len rámik `--border`. Nedávaj sem svetlejší odtieň, inak nadpisy sekcií a kvietkové oddeľovače opäť vytvoria viditeľné pruhy (riešené 2026-08-04).
- `--accent-1: #C7B458` (slnečná žltá)
- `--accent-2: #6B8E4E` (lúčna zeleň)
- `--text: #3D3225` (hnedá)
- `--border: #E5DCC3` — jediné, čo vizuálne ohraničuje karty a bloky
- Fonty: `Cormorant Garamond` (nadpisy, kurzíva pre `&`), `Inter` (telo)

Štýl: prírodný, „lúka + slnko", letná svadba na statku. Vyhýbať sa formálnym/plesovým prvkom.

---

## 7. Pravidlá pre úpravy (čítaj predtým, než niečo zmeníš)

1. **Zachovaj konzistentnosť naprieč stránkami.** Navigácia, pätka, fonty a `<link rel="stylesheet">` musia byť identické. Pri zmene v jednej stránke premietni do všetkých.
2. **🌐 DVOJJAZYČNOSŤ JE POVINNÁ.** Web má SK aj CZ verziu. **Každý nový text musí byť pridaný v oboch jazykoch** — viď [Sekcia 8: i18n workflow](#8-i18n-workflow--dvojjazyčné-texty).
3. **Slovenčina je primárny jazyk.** HTML súbor má `<html lang="sk">`, viditeľný (default) text v HTML je slovenský. Český preklad je v `data-cs` atribútoch.
4. **Žiadny build krok.** Neinštaluj `npm`/`webpack`/Tailwind atď. Projekt je úmyselne statický.
5. **Obrázky** ukladaj do `Opajda_files/` (existujúca štruktúra) alebo vytvor novú podsložku. Preferuj `.webp`.
6. **Kredity fotografií** — fotky sú © `opajda.cz`. Web momentálne **nemá galériu** (zrušená 2026-08-05), fotky sa používajú len ako pozadia hero sekcií a kariet, a atribúcia nie je nikde zobrazená. Ak niekedy pridáš galériu späť, **vráť aj kredit** — CSS pre `.gallery` aj lightbox v `script.js` sú stále pripravené a stačí vložiť `<div class="gallery">` s `.gallery-item` prvkami.
7. **„Statek Opajda" vs „statok"** — vlastný názov miesta sa píše **po česky „Statek Opajda"** aj v slovenskej verzii (tak sa podnik oficiálne menuje). Ako všeobecné podstatné meno vo vetách sa však používa slovenské **„statok"** („na statku", „na dvore statku"). Rozhodnuté 2026-08-04, neprepisuj vlastný názov na „Statok".
8. **Žiadne emoji v kóde, len v UI** kde sú zámerne (ikony v `info-block h3 .icon`).
9. **Komentáre v kóde** — minimum, len ak je dôvod „prečo" nezrejmý.
10. **Citlivé údaje** — telefónne čísla a e-maily sú zámerne uvedené v `prakticke.html` (svadobní hostia). Necommituj iné súkromné údaje (interné poznámky, finančné info, zoznamy hostí s adresami).
11. **🚫 ŽIADNY RSVP FORMULÁR.** Web zámerne **nemá** RSVP stránku, Google Forms ani deadline na potvrdenie účasti — zrušené na výslovné želanie ženícha (2026-08-04). Namiesto toho hostia kontaktujú novomanželov priamo (telefón/e-mail v `prakticke.html#kontakt`) — či ide o alergie, vegetariánsku stravu, ubytovanie alebo dopravu. **Nepridávaj RSVP späť ani „pre poriadok"**, kým to ženích výslovne nevyžiada.

---

## 8. i18n workflow — dvojjazyčné texty

**Web je SK + CZ. Každý nový alebo zmenený text musí mať obe verzie. Bez výnimky.**

### Ako funguje prepínanie

- HTML obsahuje **default text v slovenčine** (kvôli `lang="sk"` a aby SK návštevník nevidel žiadny „flash" pri načítaní).
- Slovenský aj český preklad je v `data-*` atribútoch na tom istom elemente:
  - `data-sk="..."` a `data-cs="..."` — pre **čistý text** (JS nastaví `textContent`).
  - `data-sk-html="..."` a `data-cs-html="..."` — pre **HTML obsah** (`<strong>`, `<br>`, `<a>`, …); JS nastaví `innerHTML`. **Vnútorné úvodzovky musia byť escapované cez `&quot;`** (HTML atribút).
- Pre `<title>` a `<meta name="description">` použi `data-sk` / `data-cs` — JS to vie spraviť cez `document.title` / `setAttribute('content', …)`.

### Určenie počiatočného jazyka (priorita)

Pri načítaní stránky JS určí jazyk v tomto poradí:

1. **URL parameter** — `?lang=sk`, `?lang=cs`, alebo skrátene `?l=sk`, `?l=cs`. Najvyššia priorita.
2. **localStorage** — uložený jazyk z predchádzajúcej návštevy (kľúč `lang`).
3. **Región hosťa** (funkcia `getLangFromRegion()` v `assets/script.js`):
   - **časová zóna** — `Europe/Prague` → `cs`, `Europe/Bratislava` → `sk` (tabuľka `TZ_LANG`).
   - ak zóna nie je ani jedna z nich, rozhoduje **jazyk prehliadača** (`navigator.languages`) — pre hostí, čo pristupujú zo zahraničia. Berie sa `cs*`/`sk*` aj región v tagu (`en-CZ`, `de-SK`).
4. **Default** — `sk` (keď región nie je ani český, ani slovenský).

**Prečo nie IP geolokácia:** vedome sa nepoužíva žiadna externá geo-API. Znamenala by cudzí request pri každom načítaní, čakanie na odpoveď (a teda blikanie textu) a IP adresy hostí by putovali tretej strane. Časová zóna dá rovnaký výsledok offline a okamžite. Ak by v budúcnosti pribudol tretí jazyk s nejednoznačnou zónou, doplň riadok do `TZ_LANG`.

Vybraný jazyk sa **vždy uloží do `localStorage`**, takže ak hosť otvorí stránku cez QR (`?lang=cs`) a potom prejde na inú podstránku bez parametra, jazyk pretrvá. Klik na vlajočku v navigácii tiež uloží voľbu do `localStorage`.

### QR kódy pre svadobné pozvánky

Pripravte si **dva varianty** QR kódu — jeden pre slovenských hostí, jeden pre českých:

| Verzia pozvánky | URL pre QR generátor |
|---|---|
| Slovenská | `https://<vasa-domena>/?lang=sk` (alebo `?l=sk`) |
| Česká     | `https://<vasa-domena>/?lang=cs` (alebo `?l=cs`) |

**Tip pre kratšie QR kódy:** používaj `?l=sk` / `?l=cs` — kratšia URL = jednoduchší QR kód = lepšia čitateľnosť na papieri pri menšej veľkosti.

Parameter v QR má stále zmysel aj po zavedení detekcie regiónu: prebije ju (je vyššie v priorite) a poistí správny jazyk aj u hosťa, čo má napr. telefón nastavený na inú zónu.

### Príklady

**Jednoduchý text:**
```html
<h2 data-sk="Berieme sa." data-cs="Bereme se.">Berieme sa.</h2>
```

**Text s HTML vnútri (`<strong>`, `<br>`):**
```html
<p data-sk-html="Obrad začína o <strong>15:00</strong>, príďte prosím o chvíľku skôr."
   data-cs-html="Obřad začíná v <strong>15:00</strong>, přijďte prosím o chvilku dřív.">
  Obrad začína o <strong>15:00</strong>, príďte prosím o chvíľku skôr.
</p>
```

**Text s odkazom (úvodzovky cez `&quot;`):**
```html
<p data-sk-html="Pozri <a href=&quot;https://idos.cz&quot;>IDOS.cz</a>."
   data-cs-html="Podívej se na <a href=&quot;https://idos.cz&quot;>IDOS.cz</a>.">
  Pozri <a href="https://idos.cz">IDOS.cz</a>.
</p>
```

**Title a meta:**
```html
<title data-sk="Program — Svadba" data-cs="Program — Svatba">Program — Svadba</title>
<meta name="description"
      data-sk="Pozvánka na svadbu."
      data-cs="Pozvánka na svatbu."
      content="Pozvánka na svadbu.">
```

### Checklist pri pridávaní/zmene textu

- [ ] Element má `data-sk` ALEBO `data-sk-html` (podľa toho, či obsahuje HTML).
- [ ] Element má aj zodpovedajúci `data-cs` / `data-cs-html`.
- [ ] Default text v elemente je **slovenský** (rovnaký ako `data-sk`).
- [ ] Ak je to nadpis stránky alebo meta, je aj `<title>` a `<meta name="description">` dvojjazyčné.
- [ ] Test: v prehliadači klikni na CZ vlajočku — zmení sa všetko? Reload — preferencia ostane?
- [ ] Test: localStorage.clear() v dev tools, reload — vidím SK (default)?

### Čo NIE JE potrebné prekladať

- Vlastné mená, dátumy ako `29 · 08 · 2026`, telefónne čísla, e-maily, adresy (Statek Opajda, Horní Rožínka 4 atď.).
- Emoji ikony (`🚗`, `🛏`).
- Kódové bloky, `<code>`.
- Ak chceš mať istotu, daj `data-sk` aj `data-cs` s rovnakou hodnotou — engine to bezpečne zvládne.

### Keby si chcel pridať 3. jazyk (napr. EN)

1. V `assets/script.js` doplň `'en'` do poľa `SUPPORTED`.
2. V navigácii každej stránky pridaj `<button class="lang-btn" data-lang="en">…</button>` s vlajočkou.
3. Ku každému `data-sk` doplň `data-en="..."`; ku každému `data-sk-html` doplň `data-en-html="..."`.

---

## 9. 🔄 Auto-update tohto súboru (DÔLEŽITÉ pre AI agentov)

**Keď meníš projekt, zároveň aktualizuj `PROJECT.md`, aby zostal pravdivý.** Konkrétne:

### Kedy MUSÍŠ tento súbor upraviť:

| Zmena v projekte | Čo aktualizovať v `PROJECT.md` |
|---|---|
| Zmena dátumu / času svadby / miesta | Sekcia 4 (Kľúčové údaje) + skontroluj countdown v `script.js` |
| Zmena kontaktov (telefón, e-mail) | Sekcia 4 + `prakticke.html#kontakt` |
| Pridanie / odobranie HTML stránky | Sekcia 3 (Štruktúra súborov) + skontroluj, či je v navigácii vo všetkých stránkach |
| Pridanie novej externej služby (analytics, mail provider, hosting…) | Sekcia 2 (Technický stack) + Sekcia 5 |
| Zmena palety farieb / fontov | Sekcia 6 |
| Nasadenie na hosting + doména | Sekcia 2 — dopíš URL a hosting provider |
| Zmena štruktúry priečinkov / premenovanie zložky obrázkov | Sekcia 3 |
| Nová dohoda s nevestou/ženíchom o postupe (napr. „obrázky vždy zmenši pred commitom") | Sekcia 7 (Pravidlá pre úpravy) |
| Pridanie ďalšieho jazyka (EN, DE…) | Sekcia 1 + Sekcia 8 (doplň návod, vrátane `TZ_LANG`) + Sekcia 2 |
| Zmena logiky určenia jazyka (`TZ_LANG`, priorita, detekcia) | Sekcia 8 — uprav zoznam priority aj vysvetlenie |
| Pridanie nového textu / sekcie / stránky | **POVINNÉ:** texty v SK aj CZ podľa pravidiel v Sekcii 8 |
| Zmena prekladového kľúča / atribútu (`data-sk`, `data-cs`…) | Sekcia 8 — uprav príklady aj checklist |

### Ako aktualizovať:

1. **Najprv** sprav samotnú zmenu v kóde / obsahu.
2. **Hneď potom** v tej istej úprave (commit-e) doplň/oprav príslušnú sekciu v `PROJECT.md`.
3. Ak pribudne **nový druh informácie**, ktorý sa nikde nevpíše, **pridaj novú sekciu** a v sekcii 9 doplň riadok do tabuľky.
4. Ak nejaká informácia **prestane platiť**, **vymaž ju** — neudržiavaj stálu históriu, súbor má byť pravdivý ku dnešnému dňu. Históriu drží `git log`.

### Čo do `PROJECT.md` **nepatrí**:

- Detaily, ktoré sú zrejmé z kódu (napr. „v `index.html` je `<h1>`")
- Bežná git/CI história (od toho je `git log`)
- Dočasné poznámky k aktuálnej úlohe (od toho je TODO/issue tracker)
- Zoznam hostí, finančné údaje, súkromné správy

---

## 10. Kontakt na majiteľov projektu

- **Nevesta:** Veronika — +420 606 574 276, veronikavrbkova10@gmail.com
- **Ženích:** Matúš — +420 727 965 742, hromadkam@gmail.com (technický kontakt pre web)

---

*Posledná aktualizácia tohto súboru: 2026-08-05 — pridaná stránka `fotky.html` (QR kód + odkaz na nahrávanie fotiek a videí hostí), zrušená galéria na `prakticke.html`, dokončená jazyková revízia SK/CZ.*
*Pri každej zmene v projekte aktualizuj aj tento dátum.*
