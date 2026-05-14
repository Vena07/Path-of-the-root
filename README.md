# 🌿 Path of the Roots

> **2D minimalistická "cute" hra, ve které se prolíná realita s magií.** 
> Staň se farmářem, obchodníkem i dobrodruhem zároveň. Vybuduj prosperující farmu, ovládni místní ekonomiku a s pomocí magie přežij nástrahy, které přicházejí po setmění.

---

## 📖 Hlavní vize (GDD)

* **Dynamika dne a noci:** Hra se dělí na klidný den (farmaření, budování, interakce s NPC) a nebezpečnou noc (tahové souboje v jeskyních pro zisk vzácných surovin).
* **Skill-based magie:** Používání kouzel není jen prosté kliknutí. Magie vyžaduje hráčův skill skrze rychlé minihry (např. obkreslení runy nebo trefení se do rytmu).
* **Hlavní cíl hráče:** Vybudovat plně automatizovanou farmu s magickými pomocníky, ovládnout ekonomiku a postupně objevit a posbírat na 100 % všechny vzácné rostliny a tajné tvory.

## 🏗️ Architektura projektu (OOP Návrh)

Hra je postavena na principu **State Machine (Stavový automat)**, což zajišťuje čistý a rozšiřitelný kód bez zbytečných komplikací. Kód využívá knihovnu `pygame`.

* **Game Manager:** Hlavní třída udržující okno hry a hlavní smyčku (`while running:`). Stará se o plynulé přepínání mezi stavy.
* **Herní stavy (States):** Oddělené třídy pro různé části hry. Každý stav má vlastní logiku `update()` a vykreslování `draw()`.
  * `FarmingState` - pohyb po světě a farmaření
  * `CombatState` - tahový boj
  * `MinigameState` - systém kouzlení
* **Entity:** Systém dědičnosti založený na `pygame.sprite.Sprite`. Nadřazená třída `Entity` slouží jako základ pro hráče, nepřátele, zvířata i NPC.
* **Systémy:** Nezávislé moduly pro logiku na pozadí:
  * `TimeSystem` - Počítá herní čas a střídání dne/noci.
  * `InventorySystem` - Správa batohu a surovin.
  * `EconomySystem` - Dynamická změna cen na trhu.

## 📂 Struktura složek

```plaintext
path_of_the_roots/
│
├── main.py                # Spouštěcí soubor (vytváří okno a spouští Game Manager)
├── settings.py            # Globální konstanty (FPS, TILE_SIZE, barvy, rozlišení)
│
├── assets/                # Externí multimediální soubory
│   ├── graphics/          # Cute minimalistické sprity a textury
│   ├── audio/             # Denní a noční hudební podkres
│   └── fonts/             # Fonty pro čisté uživatelské rozhraní
│
├── src/                   # Zdrojový kód (OOP logika)
│   ├── core/              # Jádro: game logic, camera system
│   ├── states/            # Třídy pro Farming, Combat, Minigames
│   ├── entities/          # Třídy pro Player, NPC, Enemy, Animal
│   ├── systems/           # Inventář, crafting, cyklus dne a noci
│   └── ui/                # Menu, HUD, dialogová okna
│
└── data/                  # Konfigurace a persistence
    ├── save_1.json        # Uložený postup hráče
    └── items.json         # Databáze předmětů a jejich atributů
