# Úvod do problematiky

## 1. Proč React Native místo nativního Androidu
V rámci předmětu PMA je standardně využíván nativní vývoj v Android Studiu pomocí jazyka Kotlin. Alternativním přístupem je však multiplatformní vývoj, který umožňuje vytvářet jednu aplikaci pro více platforem (Android, iOS) z jedné kódové základny.

React Native umožňuje:

* rychlejší vývoj díky hotovým komponentám,

* sdílení logiky napříč platformami,

* snadnější integraci s webovými technologiemi (TypeScript, REST API).

## 2. Přehled architektury aplikace
Aplikace je rozdělena do několika základních vrstev:

* UI vrstva – React Native komponenty (obrazovky, formuláře, seznamy)

* Navigační vrstva – řešena pomocí Expo Router

* Stav aplikace – správa přihlášeného uživatele

* API vrstva – komunikace s backendem přes REST API

* Backend – serverová část aplikace poskytující data (např. inzeráty)

Architektura je navržena tak, aby byla:

* přehledná,

* rozšiřitelná,

* snadno udržovatelná.

## 3. Expo vs čistý React Native
Framework Expo výrazně zjednodušuje práci s React Native.

Výhody Expo:

* žádná složitá konfigurace Android/iOS projektu,

* jednoduchý start aplikace (npx create-expo-app),

* hotová podpora API (kamera, galerie, lokace),

* rychlé testování pomocí Expo Go.

Nevýhody:

* omezení u velmi specifických nativních knihoven,

* větší velikost aplikace.

Pro účely semestrálního projektu je Expo ideální volbou.