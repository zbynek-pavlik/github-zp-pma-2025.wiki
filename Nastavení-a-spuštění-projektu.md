# Nastavení a spuštění projektu

Tato kapitola popisuje kompletní postup nastavení a spuštění projektu, včetně konfigurace frontendové části, backendu a databáze. Cílem je umožnit lokální spuštění celé aplikace tak, aby byla plně funkční a připravená k dalšímu vývoji nebo testování.

Projekt je rozdělen na tři základní části:
- mobilní aplikaci (frontend),
- serverovou část (backend),
- databázi.

---

## Požadavky na vývojové prostředí

Pro spuštění celého projektu je nutné mít nainstalovány následující nástroje:

### Frontend
- **Node.js**
- **Expo Go** (mobilní zařízení)

### Backend
- **JDK 17+**
- **Maven**
- **IDE** (např. IntelliJ IDEA)

### Databáze
- **PostgreSQL**
- **rozšíření PostGIS (Z důvodu pro možnost filtrování a řazení dat dle polohy)**
- databázový nástroj (pgAdmin nebo Dbeaver)

## 1. Instalace a nastavení databáze
1.1 Je potřeba nainstalovat:
* PostgreSQL 17.6
* rozšíření PostGIS verze 3.6

1.2 Po nainstalování je potřeba si vytvořit novou databázi v PostgreSQL s názvem pma_project (lze vytvořit v nějakém databázovém nástroji (pgAdmin nebo Dbeaver)).

## 2. Instalace a nastavení backendu
2.1 Backend je napsán v jave ve frameworku spring boot -> proto bych doporučil si otevřít projekt v rámci vývojového prostředí IntelliJ IDEA, pro spuštění spring bootu by měla stačit edice která je zdarma, případně použít jiné vývojové prostředí (napriklad VS code), nemělo by to vadit, ale já jsem používal IntelliJ IDEA.

2.2 Naklonovat repozitář https://github.com/zbynek-pavlik/pma-projekt-be

2.3 Po naklonování projektu bude potřeba upravit konfiguraci projektu v souboru `application.properties`

## Ukázka konfiguračního souboru `application.properties`

```properties
spring.application.name=pma-project

spring.datasource.url=jdbc:postgresql://localhost:5432/pma_project
spring.datasource.username=postgres
spring.datasource.password=root
spring.datasource.driver-class-name=org.postgresql.Driver

spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=true

spring.flyway.enabled=true
spring.flyway.locations=classpath:db/migration

# velikosti uploadu
spring.servlet.multipart.max-file-size=30MB
spring.servlet.multipart.max-request-size=30MB

# kam ukládat soubory (relativně vůči rootu projektu)
app.upload.base-dir=uploads
app.upload.property-dir=property/app
```

Zde nás bude zajímat tato část:
```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/pma_project
spring.datasource.username=postgres
spring.datasource.password=root
```
spring.datasource.url - Tato část konfigurace definuje připojení k databázi PostgreSQL. Aplikace se připojuje
k databázi pma_project běžící lokálně na standardním portu 5432. Pokud jste provedli standardní instalaci a vytvořili databázi s názvem pma_project, tak by mělo vše fungovat validně a nic není potřeba měnit

spring.datasource.username - zde se nastavuje uživatélské jméno pro připoojení k databázi, já mám username postgres, pokud máte jiné je potřeba změnit, jinak se aplikace nespustí

spring.datasource.password= zde se nastavuje heslo pro pro pripojeni k databázi, já mám password root, pokud máte jiné je potřeba změnit, jinak se aplikace nespustí

Takto by konfigurace pro spuštění měla stačit.

2.4 Následně se může backend spustit ve třídě PmaProjectApplication pomocí metody public static void main


```java
package com.example.pma_project;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class PmaProjectApplication {

    public static void main(String[] args) {
        SpringApplication.run(PmaProjectApplication.class, args);
    }

}
```
Tato třída představuje hlavní spouštěcí třídu backendu a je první částí aplikace,
která se vykoná při jejím spuštění.

Automaticky by měla proběhnout databázová migrace pomocí flyway a backend aplikace se spustí.

## 3. Instalace a nastavení frontendu

3.1 naklonovat repozitář https://github.com/zbynek-pavlik/pma-projekt-fe

3.2 otevřít projekt ve vývojovém prostředí

3.3 otevřít terminál v projektové slozče a zadat příkaz: npm install

3.4 Frontendová aplikace komunikuje s backendem prostřednictvím REST API. Adresa backendu je definována pomocí proměnné prostředí.

V kořenovém adresáři frontendového projektu je nutné vytvořit soubor `.env`, do kterého se vloží proměnné prostředí používané aplikací.

```text
EXPO_PUBLIC_API_BASE_URL=http://ipv4:8080
EXPO_PUBLIC_API_URL=http://ipv4:8080/api
```

Hodnota <ipv4> musí být nahrazena IPv4 adresou počítače v lokální síti, na kterém je spuštěna backendová aplikace.

Toto nastavení je nezbytné z důvodu komunikace mobilní aplikace spuštěné na fyzickém zařízení (např. prostřednictvím Expo Go) s backendem běžícím
na jiném zařízení v síti. Použití localhost by v tomto případě nefungovalo, protože mobilní zařízení má vlastní síťové rozhraní.

IPv4 adresu počítače lze ve Windows zjistit například pomocí příkazu: ipconfig

Příkaz se spustí v příkazovém řádku nebo terminálu a výsledná hodnota IPv4 adresy se následně použije v konfiguračním souboru .env.

3.5 Spuštění frontendové aplikace
Frontendovou část aplikace lze spustit pomocí následujícího příkazu: npx expo start

Po spuštění vývojového serveru se v terminálu zobrazí QR kód. Tento kód lze
naskenovat pomocí mobilního telefonu a otevřít v aplikaci Expo Go.

Po úspěšném načtení QR kódu se mobilní zařízení připojí k běžící frontendové
aplikaci. Pro správnou funkčnost je nutné, aby mobilní telefon i počítač,
na kterém je aplikace spuštěna, byly připojeny ke stejné lokální síti.

Tímto způsobem je možné aplikaci spustit a testovat přímo na fyzickém
mobilním zařízení.












