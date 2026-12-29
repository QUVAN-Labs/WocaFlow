# WocaFlow

<p>
  <img alt="Stav – Beta" src="https://img.shields.io/badge/Stav-Beta-7157D9?style=flat-square" />
  <img alt="Windows x64" src="https://img.shields.io/badge/Windows-x64-2675CF?style=flat-square" />
  <img alt="Plánované vydanie – Early 2027" src="https://img.shields.io/badge/Release-Early%202027-167565?style=flat-square" />
</p>

**WocaFlow je desktopový solver pre WocaBee.** Vyberieš balík slovíčok a stlačíš **Spustiť**. Solver vyhľadá správne preklady v textovom alebo obrázkovom slovníku, automaticky vyplní odpovede a priebežne zobrazuje stav WocaPoints.

> [!NOTE]
> **WocaFlow je v bete.** Vydanie plánujeme na **začiatok roka 2027**. V sekcii [Releases](https://github.com/QUVAN-Labs/WocaFuckOff/releases) je zatiaľ dostupná predchádzajúca verzia **WocaFuckOff 1.4**. Jej inštalátor aj priečinky vo Windows používajú pôvodný názov projektu.

[Stiahnuť verziu 1.4 pre Windows](https://github.com/QUVAN-Labs/WocaFuckOff/releases/download/1.4/WocaFuckOff-Setup-1.4.exe) · [Poznámky k vydaniu](https://github.com/QUVAN-Labs/WocaFuckOff/releases/tag/1.4) · [Licencia](./LICENSE)

## Ako solver funguje

| Krok | Čo robí WocaFlow |
| --- | --- |
| **Výber balíka** | Načíta balíky z účtu WocaBee a rozlíši splnené balíky od tých, ktoré ešte treba dokončiť. |
| **Hľadanie odpovede** | Pri textových úlohách používa lokálny slovník. Pri obrázkových úlohách hľadá zodpovedajúce slovíčko v obrázkovom slovníku. |
| **Automatické riešenie** | Vypĺňa odpovede vo vybranom balíku. Priebeh môžeš sledovať v okne prehliadača alebo nechať solver bežať na pozadí. |
| **WocaPoints** | Načíta stav bodov po prihlásení a aktualizuje ho počas riešenia. |

## Inštalácia a prvé spustenie verzie 1.4

Potrebuješ **64-bitový Windows**, internetové pripojenie a účet WocaBee. Inštalátor obsahuje aj Chromium.

1. Spusti `WocaFuckOff-Setup-1.4.exe` a dokonči inštaláciu.
2. Otvor aplikáciu a prihlás sa do WocaBee.
3. V ľavom menu otvor **Balíčky** a vyber balík, ktorý chceš vyriešiť.
4. Na hlavnej obrazovke stlač **Spustiť**. Priebeh nájdeš v časti **Udalosti**.

## Nastavenia verzie 1.4

| Funkcia | Možnosti |
| --- | --- |
| **AutoTranslate** | Voliteľný preklad cez API autora. Vlastný API kľúč nepotrebuješ. |
| **Double Points** | Pred spustením si môžeš zvoliť režim dvojnásobných bodov. |
| **Oznámenia** | Odosielanie stavu riešenia na vlastný server ntfy. |
| **Rozhranie** | Farebné témy a 18 jazykov. Jazyk rozhrania môžeš zmeniť aj počas riešenia. |
| **Aktualizácie** | Automatická kontrola pri štarte alebo ručná kontrola v nastaveniach. Inštaláciu novej verzie potvrdíš v aplikácii. |

## Dáta a súkromie

WocaFlow nevyžaduje samostatný účet. Verzia 1.4 ukladá prihlasovacie údaje, nastavenia, slovníky, históriu a profily prehliadača lokálne do `%LOCALAPPDATA%\WocaFuckOff`. Aplikácia nemá vlastnú telemetriu ani cloudovú synchronizáciu.

| Služba | Kedy ju aplikácia používa |
| --- | --- |
| WocaBee | Pri prihlásení, načítaní balíkov, kontrole bodov a odosielaní odpovedí. |
| API autora | Pri zapnutom AutoTranslate sa text určený na preklad odosiela na spracovanie. |
| GitHub | Pri kontrole a sťahovaní aktualizácií. |
| ntfy | Pri odosielaní oznámení, ak si ich nastavíš. |

## Časté otázky

<details>
<summary><strong>Čo ak sa vybraný balík nespustí?</strong></summary>

Otvor **Balíčky**, obnov výber a skontroluj **Udalosti**. Ak aplikácia nedokáže jednoznačne určiť ID balíka, zastaví sa, aby nespustila iný balík.

</details>

<details>
<summary><strong>Čo ak AutoTranslate neodpovedá?</strong></summary>

Skontroluj pripojenie, zapnutie funkcie v **Nastaveniach** a hlásenia v časti **Udalosti**. Ak je prekladové API dočasne nedostupné, skús to neskôr.

</details>

<details>
<summary><strong>Zostanú pri aktualizácii zachované moje dáta?</strong></summary>

Inštalátor verzie 1.4 zachová prihlásenie, nastavenia, slovníky aj profily prehliadača. Pred inštaláciou aktualizátor overí veľkosť súboru a jeho kontrolný súčet SHA-256. Po dokončení sa aplikácia znova spustí.

Ak staršia verzia hlási neplatnú adresu inštalátora, stiahni ho ručne zo sekcie **Assets** pri [vydaní 1.4](https://github.com/QUVAN-Labs/WocaFuckOff/releases/tag/1.4).

</details>

<details>
<summary><strong>Ktoré jazyky rozhrania sú dostupné?</strong></summary>

Slovenčina, čeština, angličtina, nemčina, francúzština, španielčina, taliančina, portugalčina, poľština, maďarčina, ukrajinčina, ruština, zjednodušená čínština, japončina, kórejčina, turečtina, arabčina a hindčina.

Jazyk zmeníš v časti **Nastavenia → Jazyk**. Zmena neovplyvní jazyk precvičovania ani názvy balíkov. Niektoré dlhšie texty sú preložené strojovo.

</details>

> [!IMPORTANT]
> Funkčnosť solvera závisí od webového rozhrania WocaBee. Kompatibilita verzie 1.4 s novým zoznamom balíkov bola overená na lokálnych ukážkach. Celý priebeh riešenia na živom účte nebol súčasťou tohto testu.

## Licencia

WocaFlow je proprietárny softvér na osobné, nekomerčné použitie. Projekt sa distribuuje ako inštalátor pre Windows. Zdrojový kód nie je verejný. Podrobnosti nájdeš v [licenčných podmienkach](./LICENSE).

---

© 2026 Alex Polák · [QUVAN](https://github.com/QUVAN-Labs)
