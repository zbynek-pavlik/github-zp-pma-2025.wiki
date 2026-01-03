# Navigace (Routing)

Navigace v mobilní aplikaci je klíčovou součástí uživatelského rozhraní, protože určuje způsob pohybu uživatele mezi jednotlivými obrazovkami aplikace. V rámci tohoto projektu je navigace řešena pomocí knihovny **Expo Router**, která je součástí ekosystému frameworku Expo.

Expo Router využívá princip **souborově orientovaného routingu**, který je známý především z webových frameworků. Jednotlivé obrazovky aplikace jsou definovány jako soubory v adresáři `app`, přičemž jejich umístění a název určují výslednou navigační cestu.

---

## Princip souborového routingu

Základním principem Expo Routeru je mapování struktury složek na navigační cesty v aplikaci. Každý soubor s výchozím exportem React komponenty představuje jednu obrazovku.

Příklad základní struktury projektu:

```text
app/
├─ index.tsx
├─ login.tsx
├─ (tabs)/
│  ├─ home.tsx
│  └─ profile.tsx
└─ listing/
   └─ [id].tsx
```

- `index.tsx` představuje vstupní bod aplikace  
- `login.tsx` odpovídá přihlašovací obrazovce  
- složka `(tabs)` obsahuje obrazovky dostupné po přihlášení  
- soubor `[id].tsx` představuje dynamickou routu pro detail konkrétní položky  

Tento přístup zvyšuje přehlednost projektu a eliminuje nutnost ruční konfigurace navigačních map.

---

## Přesměrování a ochrana obrazovek

Expo Router umožňuje snadno řešit přesměrování uživatele na základě stavu aplikace, například podle toho, zda je uživatel přihlášen.

Vstupní obrazovka aplikace kontroluje stav autentizace a podle výsledku provede přesměrování:

```ts
import { Redirect } from 'expo-router';
import { useAuthStore } from '@/features/auth/auth.store';

export default function Index() {
  const user = useAuthStore((s) => s.user);

  return user
    ? <Redirect href="/(tabs)/home" />
    : <Redirect href="/login" />;
}
```

Tento mechanismus zajišťuje, že:

* nepřihlášený uživatel nemá přístup k chráněným částem aplikace,

* po úspěšném přihlášení je uživatel automaticky přesměrován do hlavní části aplikace.

## Typy navigace v aplikaci

V rámci projektu je využito více typů navigace, které odpovídají běžným mobilním aplikacím:

* Stack navigation – pro hierarchické obrazovky, například detail položky

* Tabs navigation – pro hlavní sekce aplikace

* Drawer navigation – pro doplňkové nabídky a nastavení

Expo Router umožňuje tyto typy navigace kombinovat bez složité konfigurace.

## Výhody použití Expo Router

Použití Expo Routeru přináší několik výhod:

* přehledná a intuitivní struktura projektu,

* žádná nutnost ručního mapování rout,

* snadná práce s dynamickými cestami,

* dobrá čitelnost kódu,

* podobnost s webovým vývojem, což usnadňuje přechod mezi platformami.

## Shrnutí

Expo Router poskytuje moderní a efektivní způsob řešení navigace v React Native aplikacích. Souborově orientovaný přístup zjednodušuje strukturu projektu a zvyšuje jeho přehlednost. V kombinaci s řízením stavu aplikace umožňuje snadno implementovat přesměrování, ochranu obrazovek a logickou navigaci uživatele.
