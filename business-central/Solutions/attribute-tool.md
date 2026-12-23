---
title: Attribute Tool
description: Attribute Tool - nová verze dokumentace
author: pustka
ms.service: dynamics-365-business-central
ms.search.keywords: Czech, Attribute Tool, additional functions
---

> Aktualizace: 22.12.2026

# Správa atributů

Modul **Správa atributů** je rozšíření pro hromadnou práci s atributy zboží tak, aby uživatel nemusel zadávat atributy zboží u jednotlivých produktů, ale aby je mohl přidat, upravit či smazat pro všechny produkty na jedné stránce. Součástí nástroje je i export a import atributů do souboru excel. Nástroj umožňuje pracovat nejen s atributy zboží, ale také s atributy **kategorií zboží**, a hodnoty atributů lze automaticky **synchronizovat s poli na kartě zboží**.

Funkcionalita je dostupná na stránce **Správa atributů**, odkud se spouští jednotlivé funkce pro práci s atributy. Na stránce jsou k dispozici také informační panely **Detail zboží**, **Obrázek** a **Atributy zboží** pro aktuálně vybraný řádek.

> [!NOTE]
> Na stránce **Správa atributů** se pracuje s daty načtenými do dočasné tabulky. Změny se do atributů zapíší až po výběru ikony **Zápis dat**.

Správa atributů je dostupná také v navigační nabídce modulů ARICOMA, kde je v sekci **Attribute Tool** odkaz na stránku **Správa atributů** a podsekce **Reporty** s reportem **Export atributů**.

## Vytváření nových atributů

1. Vyberte ikonu ![Žárovky, která otevře funkci Řekněte mi](media/ui-search/search_small.png "Řekněte mi, co chcete dělat"), zadejte **Správa atributů** a poté vyberte související odkaz.
2. Na stránce **Správa atributů** vyberte ikonu **Nový**.
3. V poli **Typ cíle pro nové řádky** vyberte, zda nové řádky patří ke **Zboží**, nebo ke **Kategorii zboží**.
4. Zadejte **Číslo zboží** (u kategorie zboží kód kategorie), **Název atributu** a **Hodnotu atributu**. Měrná jednotka se doplní z definice atributu.
5. Do pole **Akce** se automaticky přidá hodnota **Vytvořit**.
6. Nyní vyberte ikonu **Zápis dat**.

![Create New](media/CreateNew.png)

Pro kontrolu si můžete zobrazit stránku **Zboží** (případně **Kategorie zboží**) a ověřit atributy, které jste zadali.

> [!NOTE]
> Pokud typ cíle nevyberete, systém nový řádek nepřidá a zobrazí chybu. Po načtení dat se typ cíle nastaví automaticky podle načtených záznamů.

## Úprava existujících atributů

Po vytvoření atributů je možné atributy upravovat nebo je smazat.
Nejprve je ale potřeba existující atributy zobrazit následovně (atributy zboží a atributy kategorií zboží se načítají samostatně):

1. Vyberte ikonu ![Žárovky, která otevře funkci Řekněte mi](media/ui-search/search_small.png "Řekněte mi, co chcete dělat"), zadejte **Správa atributů** a poté vyberte související odkaz.
2. Na stránce **Správa atributů** vyberte ikonu **Načtení dat zboží** a nyní si můžete zafiltrovat, které atributy zboží chcete načíst podle zboží či názvu atributu.
3. Po vyfiltrování klikněte na tlačítko **OK**.

![Filter Attributes](media/FilterAttributes.png)

Zobrazená data můžete libovolně upravovat. Pokud si přejete u daného atributu zboží změnit hodnotu, změníte hodnotu v poli **Hodnota atributu** a systém automaticky změní hodnotu pole akce na **Upravit**. Pokud si přejete daný atribut smazat, změníte hodnotu pole akce na **Smazat**. Akci lze u vybraných řádků nastavit hromadně ikonami **Nastavit na upravit** a **Nastavit na smazat**. Jakmile máte všechny úpravy provedené, vyberete ikonu **Zápis dat** čímž změny aplikujete na data u zboží.

> [!NOTE]
> Pokud nevyberete ikonu **Zápis dat**, data zůstanou nezměněna. Načtením dat přes ikonu **Načtení dat zboží** nebo **Načtení dat kategorií zboží** se automaticky přepíšou data již zapsané na stránce a neaplikují se na atributy zboží.

![Changes](media/Changes.png)

Pokud si přejete hromadně smazat několik atributů zboží, klikněte u jednoho ze záznamů na **Tři tečky** a klikněte na tlačítko **Vybrat více**. To Vám umožní vybrat více záznamů kliknutím na **Kroužek** před požadovaným záznamem. Jakmile máte vybrané všechny požadované záznamy, vyberte ikonku **Nastavit na smazat**, čímž se u vybraných záznamů nastaví hodnota pole akce na **Smazat**. Pro aplikování změn opět vyberete ikonku **Zápis dat**.

![Set To Delete](media/SetToDelete.png)

## Atributy kategorií zboží

Kromě atributů zboží lze stejným způsobem spravovat také atributy **kategorií zboží**.

1. Na stránce **Správa atributů** vyberte ikonu **Načtení dat kategorií zboží**.
2. Zadejte filtry podle **Kódu**, **Popisu** nebo **Nadřazené kategorie** a případně podle **Názvu atributu** a **Hodnoty atributu**.
3. Klikněte na tlačítko **OK**.

Na stránce se zobrazí atributy zadané u vybraných kategorií zboží. V poli **Číslo zboží** je v tomto případě uveden kód kategorie zboží. Zobrazená data upravujete stejně jako u zboží: změnou hodnoty se akce nastaví na **Upravit**, akcí **Smazat** nebo ikonou **Nastavit na smazat** atribut odstraníte a nové atributy přidáte ikonou **Nový** s typem cíle **Kategorie zboží**. Změny se opět potvrdí ikonou **Zápis dat**.

> [!NOTE]
> Na jedné stránce **Správa atributů** lze pracovat buď se zbožím, nebo s kategoriemi zboží. Typ cíle se po načtení dat nastaví automaticky a nelze jej změnit, dokud jsou na stránce načtená data.

## Úprava atributů v Excelu

Další možností úpravy atributů je pomocí aplikace Excel.

Podle předchozí části si opět můžete vyfiltrovat a načíst data v Business Central. Tyto data si pomocí ikony **Export dat** můžete vyexportovat do excelového souboru. Popřípadě můžete dát **Export dat** bez předešlého filtrování a načtení dat, čímž získáte excel soubor s rozložením pro správu atributů.

![Excel Attributes](media/ExcelAttributes.png)

V Excel souboru si můžete upravit hodnoty podle potřeby a poté kliknout na ikonu **Import dat atributů zboží** (pro kategorie zboží na ikonu **Import dat atributů kategorií zboží**) v Business Central a vložit zde excelový soubor. Po vložení se zobrazí data v Business Central. Hodnota pole **Akce** bude určena podle hodnoty, kterou jste zadali v Excelu. Pokud jste žádnou nezadali, tak se upraví podle změn provedených s daným atributem. Například pokud zadáte číslo zboží a název atributu existujícího atributu zboží, ale zadáte jinou hodnotu atributu než tu, která u něj teď je, hodnota pole bude automaticky změněna na hodnotu **Upravit**.

Při importu systém řádky zkontroluje. Pokud číslo zboží, kategorie zboží nebo atribut v Business Central neexistuje, nastaví se v poli **Akce** hodnota **Číslo zboží neexistuje**, **Kategorie zboží neexistuje** nebo **Atribut neexistuje**. Takové řádky je potřeba před zápisem opravit nebo odstranit.

Takto naimportovaná data můžete zkontrolovat a upravit. Po kontrole vyberte ikonu **Zápis dat** a data se propíší ke zboží (nebo kategorii zboží).

Export atributů do Excelu je dostupný také jako report **Export atributů** v navigační nabídce modulů ARICOMA.

![Imported Attributes](media/ImportedAttributes.png)

## Překlad hodnot atributů

Na stránce **Hodnoty atributů zboží** je k dispozici akce **Překlad hodnoty**, která zobrazí textové hodnoty vybraného atributu na stránce **Hodnoty atributu zboží**, kde je možné doplnit jejich překlady. Zobrazují se pouze hodnoty typu text a výběr, číselné hodnoty a data se nezobrazují.

## Synchronizace atributů a polí na kartě zboží

Hodnoty vybraných atributů lze přenášet do konkrétních polí na kartě zboží (například do pole přidaného rozšířením) a naopak. Změna se tak zadává jen na jednom místě. Synchronizace funguje **jednosměrně v obou směrech** i **obousměrně**.

### Nastavení synchronizace

1. Vyberte ikonu ![Žárovky, která otevře funkci Řekněte mi](media/ui-search/search_small.png "Řekněte mi, co chcete dělat"), zadejte **Nastavení synchronizace atributů zboží** a poté vyberte související odkaz.
2. Pro každý atribut, který chcete synchronizovat, přidejte řádek.
3. V poli **ID atributu položky** vyberte atribut zboží. **Název atributu položky** se doplní automaticky.
4. V poli **Číslo pole** vyberte pole na kartě zboží (tabulka Zboží). **Název pole** se doplní automaticky. Pole **Číslo tabulky** se nastaví samo, synchronizace pracuje pouze s tabulkou Zboží.
5. V poli **Směr synchronizace** vyberte, kam se hodnota přenáší:
   - **Atribut do pole** – hodnota atributu se zapíše do pole na kartě zboží.
   - **Pole do atributu** – hodnota pole na kartě zboží se zapíše do atributu zboží.
   - **Obousměrně** – přenáší se oběma směry.
6. Podle směru případně upravte další pole řádku:

| Pole | Platí pro | Význam |
|---|---|---|
| **Chybějící hodnota možnosti** | Pole do atributu, atribut typu Možnost | Určuje, co se stane, když hodnota pole mezi hodnotami atributu neexistuje: **Chyba** (zobrazí se chyba), **Přeskočit** (zboží se nezmění), **Vytvořit** (hodnota se u atributu vytvoří). U atributů jiného typu se chybějící hodnota vždy vytvoří. |
| **Zdroj při dávce** | Obousměrně | Určuje, která strana je při hromadné synchronizaci správná: **Atribut** (přepíše se pole), nebo **Pole** (přepíše se atribut). |
| **Při odebrání atributu** | Atribut do pole, obousměrně | Prázdná hodnota pole při odebrání atributu od zboží vyprázdní. Hodnota **Ponechat hodnotu** pole nechá beze změny. |
| **Vypnout okamžitou synchronizaci** | Pole do atributu, obousměrně | Změna pole na kartě zboží se do atributu nepřenese hned, ale až při hromadné synchronizaci. |

![Nastavení synchronizace atributů zboží](media/attribut-tool-synchro.png)

> [!NOTE]
> Jedno pole lze plnit z jednoho atributu a jeden atribut lze plnit z jednoho pole. Systém také zkontroluje, že typ atributu odpovídá typu pole. Například desetinné číslo nelze zapsat do pole typu celé číslo. Při nesplnění se zobrazí chyba už při zadání řádku.

Jako pole lze vybrat pole typu text, kód, ano/ne, výběr (včetně výčtových typů), celé číslo, desetinné číslo a datum. Pole typu FlowField, FlowFilter, binární pole a pole označená jako odstraněná vybrat nelze. Hodnoty výběru se přiřazují podle názvu nebo popisku hodnoty.

### Z atributu do pole

Při přidání nebo změně hodnoty atributu na zboží se hodnota ihned zapíše do nastaveného pole na kartě zboží. Čísla a data se přebírají z číselné hodnoty a hodnoty typu datum, takže nezáleží na regionálním nastavení uživatele. Hodnota se do pole zapíše jen tehdy, když se liší od stávající. Odebrání atributu pole vyprázdní (číselná pole se nastaví na nulu), pokud není na řádku nastaveno **Ponechat hodnotu**.

### Z pole do atributu

Při změně pole na kartě zboží se hodnota ihned zapíše do atributu zboží. Při založení nového zboží se přenesou všechna nastavená pole, při úpravě pouze pole, která se změnila.

- Pokud je pole prázdné, atribut se od zboží odebere. Za prázdné se považuje prázdný text, nula, prázdné datum a první hodnota výběru.
- Pokud pole obsahuje hodnotu, zboží dostane odpovídající hodnotu atributu. Když taková hodnota neexistuje, vytvoří se (u atributu typu Možnost podle nastavení **Chybějící hodnota možnosti**).
- Stávající hodnoty atributů se nepřejmenovávají, protože je mohou používat i jiné položky. Pokud se hodnota u zboží změní, přiřadí se jiná hodnota.
- Zablokované atributy se přeskakují.

> [!NOTE]
> Okamžitá synchronizace z pole do atributu se spouští při každé změně zboží, ale pro uživatele bez oprávnění sady oprávnění Attribute Tool se přeskočí. Dochází k ní i při zápisu z kódu a z importu. Zápis synchronizace sám další synchronizaci nespouští, takže u obousměrných řádků nevzniká smyčka.

### Hromadná a ruční synchronizace

- **Na kartě zboží** – akce **Synchronizovat atributy položek** provede synchronizaci jednoho zboží podle nastavení každého řádku. Akce **Naplnit atributy z polí** zapíše hodnoty polí do atributů. Zobrazuje se jen tehdy, pokud existuje alespoň jeden řádek se směrem **Pole do atributu** nebo **Obousměrně**.
- **Hromadně** – akce **Hromadná synchronizace všech položek** na stránce **Nastavení synchronizace atributů zboží** projde všechno zboží podle nastavení řádků. U obousměrných řádků rozhoduje **Zdroj při dávce**.
- **Pomocí reportu** – report **Synchronizovat atributy položek** umožňuje omezit zboží filtry podle čísla zboží, kategorie zboží, typu, čísla dodavatele nebo kódu výrobce. V poli **Směr** zvolte **Podle nastavení**, nebo jen jeden směr (atribut do pole, pole do atributu). Při volbě konkrétního směru se zpracují všechny řádky, které v tomto směru zapisují, včetně obousměrných. Report vyžaduje alespoň jeden řádek nastavení.
- **Pravidelně** – akce **Naplánovat periodickou synchronizaci** vytvoří záznam fronty úloh, který každý den v noci (mezi 3:00 a 4:59) provede synchronizaci všeho zboží podle nastavení. Po vytvoření lze záznam fronty úloh rovnou zobrazit. V poli **Parametr** záznamu lze směr omezit hodnotou `ATTR2FIELD` (atribut do pole) nebo `FIELD2ATTR` (pole do atributu). Prázdný parametr znamená směr podle nastavení řádků a jiná hodnota způsobí chybu.

Chyba u jednoho zboží hromadnou synchronizaci nezastaví. Zboží se zpracuje samostatně a chyba se zaznamená. Po dokončení se zobrazí počet zpracovaného zboží a při chybách lze zobrazit jejich seznam s číslem zboží, atributem, polem a hodnotou, kterou nešlo zapsat.

> [!NOTE]
> Synchronizace se týká pouze atributů zboží. Atributy kategorií zboží se s poli nesynchronizují.

**Viz také**

[Práce s atributy zboží](https://learn.microsoft.com/cs-cz/dynamics365/business-central/inventory-how-work-item-attributes)
