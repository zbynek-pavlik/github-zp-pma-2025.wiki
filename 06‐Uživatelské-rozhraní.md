# UI & UX – Implementace uživatelského rozhraní

Uživatelské rozhraní (UI) a uživatelská zkušenost (UX) jsou v mobilních aplikacích úzce propojeny s konkrétní implementací komponent. V rámci tohoto projektu je UI navrženo s důrazem na jednoduchost, konzistenci a přehlednost, přičemž jednotlivé prvky jsou realizovány pomocí standardních komponent knihovny React Native.

Následující kapitola se zaměřuje především na **praktickou implementaci UI prvků pomocí kódu**.

---

## Základní layout obrazovky

Každá obrazovka aplikace je obalena společným layoutem, který zajišťuje jednotné odsazení obsahu a správné chování na různých zařízeních.

```tsx
import { View, StyleSheet } from 'react-native';

export function Screen({ children }: { children: React.ReactNode }) {
  return <View style={styles.container}>{children}</View>;
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 16,
    backgroundColor: '#ffffff',
  },
});
```
Použití společného layoutu zajišťuje konzistentní vzhled všech obrazovek aplikace.
## Práce s textem a nadpisy
Textové prvky jsou realizovány pomocí komponenty Text. Pro lepší přehlednost jsou nadpisy a běžný text stylovány rozdílně.
```tsx
import { Text } from 'react-native';

<Text style={{ fontSize: 22, fontWeight: '600' }}>
  Přehled inzerátů
</Text>

<Text style={{ fontSize: 14, color: '#666' }}>
  Vyberte položku ze seznamu
</Text>
```
## Tlačítka a uživatelské akce
Uživatelské akce jsou v aplikaci realizovány pomocí komponenty Pressable.
```tsx
import { Pressable, Text, StyleSheet } from 'react-native';

<Pressable style={styles.button} onPress={onSubmit}>
  <Text style={styles.buttonText}>Přihlásit se</Text>
</Pressable>

const styles = StyleSheet.create({
  button: {
    backgroundColor: '#3b82f6',
    paddingVertical: 12,
    borderRadius: 8,
    alignItems: 'center',
  },
  buttonText: {
    color: '#ffffff',
    fontWeight: '600',
  },
});
```
## Formulářové prvky
Formuláře využívají komponentu TextInput.
```tsx
import { TextInput } from 'react-native';

<TextInput
  value={email}
  onChangeText={setEmail}
  placeholder="E-mail"
  keyboardType="email-address"
  autoCapitalize="none"
  style={styles.input}
/>

const styles = StyleSheet.create({
  input: {
    borderWidth: 1,
    borderColor: '#ddd',
    borderRadius: 6,
    padding: 10,
    marginBottom: 12,
  },
});
```
## Seznamy dat (FlatList)
Pro zobrazení většího množství položek je využita komponenta FlatList, která je optimalizovaná pro výkon.

```tsx
import { FlatList, Text } from 'react-native';

<FlatList
  data={listings}
  keyExtractor={(item) => item.id.toString()}
  renderItem={({ item }) => (
    <Text style={styles.item}>{item.title}</Text>
  )}
/>

const styles = StyleSheet.create({
  item: {
    paddingVertical: 12,
    borderBottomWidth: 1,
    borderBottomColor: '#eee',
  },
});
```
## Reakce na stav aplikace (loading, error)
UI reaguje na stav načítání dat a případné chyby.

```tsx
if (isLoading) {
  return <Text>Načítání dat...</Text>;
}

if (error) {
  return <Text>Došlo k chybě při načítání dat.</Text>;
}
```
Zobrazení stavových informací zvyšuje uživatelský komfort a srozumitelnost aplikace.

## Shrnutí
Uživatelské rozhraní aplikace je realizováno pomocí standardních komponent React Native, které umožňují vytvářet přehledné a konzistentní obrazovky. Ukázky kódu demonstrují praktickou implementaci základních UI prvků, jako jsou tlačítka, formuláře, seznamy a navigační ikony. Důraz na jednoduchost a konzistenci přispívá k pozitivní uživatelské zkušenosti a udržovatelnosti aplikace.
