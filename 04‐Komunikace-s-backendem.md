# Komunikace s backendem (Axios)

Moderní mobilní aplikace jsou ve většině případů závislé na komunikaci se serverovou částí systému. Backend poskytuje data, zajišťuje autentizaci uživatelů a zpracovává aplikační logiku, zatímco mobilní aplikace slouží jako klient, který tato data zobrazuje a odesílá uživatelské požadavky.

V rámci tohoto projektu je komunikace mezi mobilní aplikací a backendem realizována pomocí **REST API** a knihovny **Axios**, která slouží pro odesílání HTTP požadavků.

---

## REST API jako komunikační rozhraní

Backend aplikace vystavuje své funkce prostřednictvím REST API. Mobilní aplikace s backendem komunikuje pomocí standardních HTTP metod:

- **GET** – získání dat (např. seznam inzerátů),
- **POST** – vytvoření nového záznamu (např. přihlášení uživatele),
- **PUT / PATCH** – aktualizace existujících dat,
- **DELETE** – odstranění dat.

Tento přístup umožňuje jasné oddělení frontendové a backendové části aplikace a zajišťuje jejich nezávislý vývoj.

---

## Volba knihovny Axios

Pro práci s HTTP požadavky byla zvolena knihovna **Axios**, která je běžně využívána v JavaScriptových a TypeScriptových aplikacích.

Mezi hlavní výhody Axiosu patří:
- jednoduché a přehledné API,
- podpora práce s JSON daty,
- možnost centrální konfigurace,
- snadné zpracování chybových stavů,
- podpora timeoutů a interceptorů.

Díky těmto vlastnostem je Axios vhodným řešením pro komunikaci mobilní aplikace s backendem.

---

## Centrální konfigurace API klienta

Pro zajištění jednotné komunikace s backendem je v aplikaci vytvořena centrální instance API klienta. Tato instance obsahuje základní nastavení, které je společné pro všechny HTTP požadavky.

```ts
import axios from 'axios';

export const api = axios.create({
  baseURL: process.env.EXPO_PUBLIC_API_URL,
  timeout: 10000,
});
```

Použití centrální konfigurace přináší následující výhody:

* změna adresy backendu pouze na jednom místě,

* konzistentní chování všech požadavků,

* snazší údržba a rozšiřování aplikace.

## Odesílání požadavků na backend
Jednotlivé funkce pro komunikaci s backendem jsou odděleny do samostatných souborů podle aplikační logiky. Tento přístup zvyšuje přehlednost a čitelnost kódu.

Příklad přihlašovacího požadavku:

```ts
import { api } from './client';

export async function login(data: { email: string; password: string }) {
  const response = await api.post('/auth/login', data);
  return response.data;
}
```
Takto definované funkce lze opakovaně využívat napříč aplikací bez nutnosti psát HTTP logiku přímo v komponentách.

## Zpracování chyb a timeoutů
Při komunikaci se serverem je nutné počítat s chybovými stavy, jako jsou:

* nedostupný server,

* chybné přihlašovací údaje,

* pomalá síťová komunikace.

Axios umožňuje tyto situace jednoduše zachytit a vhodně na ně reagovat. Nastavení timeoutu zabraňuje tomu, aby aplikace neomezeně dlouho čekala na odpověď serveru.

Díky správnému zpracování chyb je možné uživateli zobrazit srozumitelnou chybovou hlášku a zachovat stabilitu aplikace.

## Výhody oddělení API logiky od UI

Oddělení logiky komunikace s backendem od uživatelského rozhraní přináší několik výhod:

* přehlednější komponenty,

* jednodušší testování,

* možnost opětovného využití kódu,

* snazší budoucí úpravy backendu.
## Shrnutí
Komunikace s backendem představuje zásadní součást mobilní aplikace. V tomto projektu je realizována pomocí REST API a knihovny Axios, která umožňuje jednoduché, přehledné a spolehlivé odesílání HTTP požadavků. Centrální konfigurace API klienta a oddělení komunikační logiky od uživatelského rozhraní přispívají k udržovatelnosti a kvalitní architektuře aplikace.