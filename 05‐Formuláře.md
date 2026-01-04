# Práce s formuláři

Formuláře představují základní způsob interakce uživatele s mobilní aplikací. Umožňují zadávání vstupních dat, jejich validaci a následné odeslání ke zpracování na backend. V rámci mobilních aplikací je kladen důraz nejen na funkčnost formulářů, ale také na jejich přehlednost, jednoduché ovládání a uživatelský komfort.

V tomto projektu jsou formuláře využívány zejména pro:
- přihlášení uživatele,
- vytváření a úpravu dat (např. inzerátů),
- filtrování zobrazených položek,
- zadávání uživatelských nastavení.

---

## Specifika formulářů v mobilní aplikaci

Oproti webovým aplikacím mají mobilní formuláře určitá specifika, která je nutné při vývoji zohlednit:
- omezená velikost obrazovky,
- práce s virtuální klávesnicí,
- potřeba jasné a jednoduché struktury,
- minimalizace počtu vstupních polí.

Z těchto důvodů je cílem návrhu formulářů především **co nejjednodušší a intuitivní ovládání**.

---

## Základní stavební prvky formulářů

Formuláře jsou v aplikaci sestaveny z běžných komponent React Native, zejména:
- `TextInput` pro textové vstupy,
- `Pressable` nebo `Button` pro odesílání formuláře,
- pomocné komponenty pro zobrazení chybových hlášení,
- kontejnerové komponenty pro rozložení prvků.

Jednotlivé vstupy jsou řízeny pomocí lokálního stavu komponenty.

---

## Správa hodnot formuláře

Hodnoty formulářových polí jsou ukládány do stavu komponenty pomocí hooku `useState`. Tento přístup umožňuje okamžitě reagovat na změny vstupů a kontrolovat jejich hodnoty.

Ukázka práce s formulářovým vstupem:

```ts
const [email, setEmail] = useState('');
const [password, setPassword] = useState('');

<TextInput
  value={email}
  onChangeText={setEmail}
  placeholder="E-mail"
/>

<TextInput
  value={password}
  onChangeText={setPassword}
  placeholder="Heslo"
  secureTextEntry
/>
```
## Validace vstupních dat

Validace vstupních dat je důležitou součástí formulářů, protože zabraňuje odesílání neplatných nebo neúplných údajů na backend. V projektu je validace řešena především na straně klienta.

Mezi základní validační pravidla patří:

kontrola povinných polí,

ověření správného formátu (např. e-mail),

základní kontrola délky textu.

Ukázka jednoduché validace:
```ts
if (!email || !password) {
  Alert.alert('Chyba', 'Vyplňte všechna povinná pole');
  return;
}
```
Tímto způsobem je uživatel okamžitě informován o chybě a může vstupy opravit.

## Odeslání formuláře
Po úspěšné validaci jsou data z formuláře odeslána na backend pomocí REST API. Odeslání je obvykle navázáno na stisk tlačítka.

```ts
const onSubmit = async () => {
  try {
    await login({ email, password });
  } catch (error) {
    Alert.alert('Chyba', 'Nepodařilo se přihlásit');
  }
};
```
Oddělení logiky formuláře od API komunikace přispívá k lepší přehlednosti kódu.

## Formuláře pro filtrování dat

Specifickým typem formulářů jsou formuláře určené pro filtrování dat. Tyto formuláře obvykle neodesílají data ke zpracování, ale slouží k úpravě zobrazených výsledků.

Typickými prvky filtračních formulářů jsou:

* textová pole,

* přepínače,

* výběrové seznamy,

* tlačítko pro aplikaci nebo reset filtru.

Hodnoty filtrů jsou následně předány jako parametry HTTP požadavku.

## Uživatelská zkušenost (UX) při práci s formuláři

Při návrhu formulářů je kladen důraz na uživatelskou přívětivost:

* jasně označená vstupní pole,

* srozumitelné chybové hlášky,

* logické uspořádání prvků,

* minimalizace nutnosti opakovaného zadávání údajů.

Dobře navržené formuláře výrazně zvyšují použitelnost aplikace a snižují počet chyb při zadávání dat.

## Shrnutí
Formuláře tvoří důležitou součást mobilní aplikace a umožňují interakci uživatele se systémem. V rámci tohoto projektu jsou formuláře navrženy s ohledem na specifika mobilních zařízení, jednoduchost ovládání a přehlednost kódu. Správná správa stavu, validace vstupů a oddělení logiky formulářů od komunikace s backendem přispívají ke kvalitní a udržovatelné implementaci.

