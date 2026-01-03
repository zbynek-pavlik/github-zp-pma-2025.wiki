# Stav aplikace (Auth Store)

Stav aplikace představuje data, která určují aktuální chování a vzhled aplikace. V mobilních aplikacích se jedná například o informace o přihlášeném uživateli, nastavení aplikace nebo data načtená z backendu. Správná práce se stavem aplikace je klíčová pro její stabilitu, přehlednost a udržovatelnost.

V rámci tohoto projektu je stav aplikace využíván především pro správu **autentizace uživatele**, tedy informace o tom, zda je uživatel přihlášen a jaká má oprávnění.

---

## Proč je potřeba centrální stav aplikace

Bez centrální správy stavu by bylo nutné předávat informace o přihlášeném uživateli mezi jednotlivými obrazovkami pomocí vlastností komponent (*props*). Tento přístup je však u větších aplikací nepřehledný a obtížně udržovatelný.

Použití centrálního stavu aplikace umožňuje:
- přístup k informacím o uživateli odkudkoliv v aplikaci,
- snadné řízení přihlášení a odhlášení,
- ochranu vybraných obrazovek před nepřihlášeným uživatelem,
- jednotné chování aplikace při změně stavu.

---

## Použití Auth Store

Pro správu autentizace je v aplikaci implementován tzv. **Auth Store**, který uchovává informace o přihlášeném uživateli. Store obsahuje zejména:
- identifikátor uživatele,
- e-mailovou adresu,
- autentizační token,
- funkce pro přihlášení a odhlášení.

Store je dostupný napříč celou aplikací a umožňuje jednoduchou práci se stavem bez nutnosti složité konfigurace.

---

## Ukázka implementace Auth Store

Následující ukázka demonstruje základní strukturu Auth Store:

```ts
import { create } from 'zustand';

type User = {
  id: number;
  email: string;
  token: string;
};

type AuthState = {
  user: User | null;
  signIn: (user: User) => void;
  signOut: () => void;
};

export const useAuthStore = create<AuthState>((set) => ({
  user: null,
  signIn: (user) => set({ user }),
  signOut: () => set({ user: null }),
}));
```
V případě úspěšného přihlášení je objekt uživatele uložen do store. Při odhlášení je stav resetován a aplikace se vrací do nepřihlášeného režimu.

## Využití Auth Store v aplikaci
Auth Store je využíván na několika místech aplikace:

* při přesměrování uživatele po spuštění aplikace,

* při ochraně chráněných obrazovek,

* při odhlášení uživatele,

* při rozhodování, které části uživatelského rozhraní mají být dostupné.

Díky tomu je logika autentizace centralizována na jednom místě a aplikace je přehlednější.

## Výhody zvoleného řešení
Použití centrálního Auth Store přináší následující výhody:

* jednoduchá a čitelná implementace,

* snadná rozšiřitelnost (např. role uživatele),

* minimalizace duplicitního kódu,

* lepší oddělení logiky od uživatelského rozhraní.

## Shrnutí
Stav aplikace představuje zásadní součást mobilního vývoje. V tomto projektu je využit Auth Store pro správu přihlášení uživatele, který umožňuje jednotné a přehledné řízení autentizace napříč celou aplikací. Centralizace stavu zvyšuje udržovatelnost kódu a přispívá ke kvalitní architektuře aplikace.

