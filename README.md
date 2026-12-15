# 🎲 DICE BATTLE

**Roll. Score. Win.**

Jednoduchá a moderná webová hra s kockami pre jedného aj viacerých hráčov, vytvorená v čistom **HTML, CSS a JavaScripte** (bez externých knižníc alebo obrázkov).

---

## ✨ Funkcie

- **Multiplayer režim:**
  - Hra pre **2 až 5 hráčov** na jednom zariadení.
  - Nastaviteľný počet kôl (**1 až 10 kôl**) a počet kociek na hráča (**1 až 5 kociek**).
  - Možnosť upraviť mená jednotlivých hráčov.
  - Priebežná tabuľka skóre s farebným rozlíšením hráčov.
  - Automatické vyhodnotenie víťaza (vrátane podpory remízy).
- **Režim „Iba hodiť“ (Roll Only):**
  - Rýchly samostatný hod **1 až 5 kociek** s okamžitým výpočtom celkového súčtu.
- **Dvojjazyčné rozhranie (SK / EN):**
  - Okamžité prepínanie medzi **slovenčinou** a **angličtinou** priamo v menu alebo v nastaveniach.
- **Vzhľad (Svetlý / Tmavý / Auto režim):**
  - Podpora automatického prispôsobenia systému (**Auto**), **svetlého (Light)** a **tmavého (Dark)** režimu.
- **Plne responzívny dizajn:**
  - Optimalizované pre mobilné telefóny, tablety aj počítače.

---

## 🚀 Spustenie aplikácie

Aplikácia nevyžaduje žiadnu inštaláciu, server ani internetové pripojenie:

1. Ulož zdrojový kód do súboru s príponou `.html` (napríklad `index.html`).
2. Otvor súbor dvojklikom v ľubovoľnom modernom webovom prehliadači (Chrome, Safari, Firefox, Edge).

---

## 🎮 Ako hrať

1. **Výber režimu:** Na úvodnej obrazovke zvoľ **Multiplayer** alebo **Iba hodiť**.
2. **Prispôsobenie hry:** Kliknutím na ikonu ozubeného kolieska (**⚙️**) v pravom hornom rohu otvoríš **Nastavenia**, kde môžeš zmeniť jazyk, farebný režim, počet hráčov, počet kôl, počet kociek a mená hráčov.
3. **Priebeh hry (Multiplayer):** Hráči sa striedajú v hádzaní kockami. Súčet hodených kociek sa pripočíta k ich skóre. Po odohratí všetkých kôl vyhráva hráč s najvyšším počtom bodov.

---

## 🛠️ Použité technológie

- **HTML5** – štruktúra aplikácie a modálnych okien.
- **CSS3** – responzívne rozloženie, sklenený efekt (`backdrop-filter`) a podpora tém cez CSS premenné.
- **Vanilla JavaScript (ES6+)** – herná logika, animácia hádzania kociek, lokalizácia (SK/EN) a dynamické generovanie vektorových SVG kociek.
