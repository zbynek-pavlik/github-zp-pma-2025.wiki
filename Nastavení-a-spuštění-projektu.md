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

1.2 po nainstalování je potřeba si vytvořit novou databázi v PostgreSQL s názvem pma_project (lze vytvořit v nějakém databázovém nástroji (pgAdmin nebo Dbeaver).

## 2. Instalace a nastavení backendu
2.1 Backend je napsán v jave ve frameworku spring boot -> proto bych doporucil si otevrit projekt v rámci vývojového prostředí IntelliJ IDEA, pro spusteni spring bootu by mela stacit edice ktera je zdarma, pripadne pouzit jine vyvojove prostredi (napriklad VS code), nemělo by to vadit, ale já jsem používal IntelliJ IDEA.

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
k databázi pma_project běžící lokálně na standardním portu 5432. Pokud jste provedli standardtní instalaci a vytvořili databázi s názvem pma_project, tak by mělo vše fungovat validně a nic není potřeba měnit

spring.datasource.username - zde se nastavuje uzivatelske jmeno pro pripojeni k databázi, já mám username postgres, pokud máte jiné je potřeba změnit, jinak se aplikace nespustí

spring.datasource.password= zde se nastavuje heslo pro pro pripojeni k databázi, já mám password root, pokud máte jiné je potřeba změnit, jinak se aplikace nespustí

Takto by konfigurace pro spusteni mela stacit.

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

3.3 otevrit terminal v projektove slozce a zadat prikaz: npm install

3.4 Frontendová aplikace komunikuje s backendem prostřednictvím REST API. Adresa backendu je definována pomocí proměnné prostředí.

V kořenovém adresáři frontendového projektu je proto nutno vytvořit soubor .env do kteréhoje potřeba vložit proměnná:

```text
EXPO_PUBLIC_API_BASE_URL=http://ipv4:8080
EXPO_PUBLIC_API_URL=http://ipv4:8080/api
```

za ipv4 je potreba vlozit hodnotu ipv4 adresy pocitace v internetové síti na kterem je spusten backend aplikace. Je to z důvodu aby pak aplikace, kterou si pustíme na telefonu pres expo go komunikovala s backendem.
(ip adresa se da zjistit na windows například pomocí příkazu ipconfig který spustíme v terminálu na počítači)

3.5 spusti aplikaci s prikazem npx expo start

v terminalu by se mel zobrazit qr kod ktery kdyz nacteme pomoci telefonu a otevreme ho v aplikaci expo go, tak bychom se meli pres telefon napojit na frontend aplikace (je potřeba aby telefon i pocitac s aplikaci byly oba dva pripojeny ke stejne internetove siti)












