---
title: ARICOMA SOLUTIONS - SK eFaktura - Nastavení
description: Nastavení slovenské elektronické fakturace (SK eFaktura) v rámci SK Legislative Pack.
author: simik
date: 16/12/2026
reviewer: janousek
ms.service: dynamics-365-business-central
ms.search.keywords: Slovak, SK, e-invoicing, eFaktura, Peppol, Flowis, E-Documents
---

# SK eFaktura - nastavení

> Aktualizace 23.12.2026

Tato stránka popisuje nastavení, která jsou nutná pro odesílání a příjem elektronických faktur podle slovenské legislativy. Postup práce s doklady najdete na stránce [SK eFaktura](sk-efaktura.md).

## Předpoklady

- Business Central verze 28 nebo 29 s modulem **E-Documents** a nainstalovaným rozšířením SK Legislative Pack.
- Účet u e-poštára **Flowis** - pro testování v testovacím prostředí (registrace na <https://test.postarflowis.sk/register>), pro ostrý provoz v produkčním prostředí. Do produkce se registrujte přes [výběr certifikovaného poskytovatele doručovací služby](https://vpds.financnasprava.sk/vyber-certifikovaneho-poskytovatela?id=121) na portálu Finanční správy SR. Postup registrace popisuje [uživatelská příručka Flowis](https://postarflowis.sk/wp-content/uploads/2026/06/Flowis_pouzivatelska-prirucka.pdf).
- V portálu Flowis vytvořený API klíč (doporučujeme typ ověření OAuth2) - získáte **ID účtu**, **ID klienta** a **Tajný kód klienta**.

> [!WARNING]
> Testovací databáze často obsahují skutečné zákazníky a dodavatele. Při testování nikdy neodesílejte doklady na DIČ skutečných obchodních partnerů - doklad by mohl být doručen do jejich ostrého prostředí. Testujte pouze mezi společnostmi, jejichž DIČ máte pod kontrolou (například dvě testovací společnosti zaregistrované v testovacím prostředí Flowis).

## Povolení komunikace rozšíření

1. Vyberte ikonu ![Žárovky, která otevře funkci Řekněte mi](media/ui-search/search_small.png "Řekněte mi, co chcete dělat"), zadejte **Správa rozšíření** a poté vyberte související odkaz.
2. Vyberte rozšíření **SK Legislative Pack** a otevřete jeho detail.
3. Zapněte přepínač **Povolit požadavky HttpClient**.

> [!NOTE]
> V prostředí sandbox je nutné přepínač po každé aktualizaci zapnout znovu.

## Služba elektronických dokumentů

1. Vyberte ikonu ![Žárovky, která otevře funkci Řekněte mi](media/ui-search/search_small.png "Řekněte mi, co chcete dělat"), zadejte **Služby elektronických dokumentů** a poté vyberte související odkaz.
2. Vytvořte novou službu (například FLOWIS) a v poli **Formát dokumentu** zvolte **Výměna dat**. Při volbě formátu PEPPOL BIS 3 by se nepoužila slovenská specifika.
3. Spusťte akci **Nastavení integrace servisu**. Otevře se stránka **Nastavení E-Postar Flowis**.
4. V poli **Prostředí** zvolte testovací nebo produkční prostředí a vyplňte **ID účtu** a přihlašovací údaje z portálu Flowis.
5. Spusťte akci **Ověřit připojení**. V případě potřeby lze přístupový token obnovit akcí **Obnovit přístupový token**.
6. Spusťte akci **Importovat konfiguraci**. Akce připraví definice výměny dat a seznam podporovaných dokladů pro slovenskou e-fakturaci a vypne na službě **Automatické zpracování** přijatých dokladů.
7. Spusťte akci **Vytvořit periodický záznam ve frontě úloh pro kontrolu schválení**, aby se stav odeslaných dokladů ověřoval automaticky.

![Služba elektronických dokumentů](media/sk-efaktura-service.png "Služba elektronických dokumentů FLOWIS")

Na stránce Nastavení E-Postar Flowis můžete dále nastavit:

|Pole|Popis|
|-|-|
|**Odeslat e-mail jako záložní možnost**|Pokud příjemce není dostupný v síti Peppol, Flowis doručí doklad e-mailem na adresu z karty zákazníka.|
|**Datum vystavení prodejní faktury**|*Datum dokumentu* - v XML se použije datum dokladu z BC. *Datum odeslání* - v XML se použije den odeslání. Podrobnosti viz [SK eFaktura](sk-efaktura.md), kapitola Datum vystavení e-faktury.|

![Nastavení E-Postar Flowis](media/sk-efaktura-flowis-setup.png "Nastavení E-Postar Flowis")

Na stejné stránce lze nastavit přenos textových řádků dokladu do poznámek v XML (pole **Sloučit poznámky k řádkům** a **Umístění poznámky k řádku**).

> [!IMPORTANT]
> Příjem dokladů je podporován pouze ve **verzi 1.0** procesu importu. Po každé aktualizaci Business Central zkontrolujte, že je na službě stále nastavena verze 1.0 (pole může být nutné zobrazit přes přizpůsobení stránky). Zkontrolujte také seznam **Podporované typy zdrojových dokumentů** - aktualizace může doplnit typy dokladů, které slovenská e-fakturace nepodporuje, a ty je třeba odebrat.

Pokud upravíte definice výměny dat a chcete znovu použít akci Importovat konfiguraci, nejprve upravené definice smažte (případně si je zálohujte). Import přepíše definice do výchozího stavu.

## Workflow a profil odesílání

1. Vyberte ikonu ![Žárovky, která otevře funkci Řekněte mi](media/ui-search/search_small.png "Řekněte mi, co chcete dělat"), zadejte **Workflow** a poté vyberte související odkaz.
2. Spusťte akci **Nové workflow ze šablony** a vyberte šablonu pro elektronický dokument **Odeslat jedné službě**. Pokud šablonu nevidíte, na stránce Šablony workflow spusťte akci **Obnovit šablony Microsoft**.
3. V odezvě vyberte vytvořenou službu (například FLOWIS) a workflow zapněte přepínačem **Povoleno**.
4. Otevřete **Profily odesílání dokladů** a vytvořte profil, ve kterém je **Tiskárna**, **E-mail** a **Disk** nastaveno na *Ne* a **Elektronický doklad** na hodnotu *Workflow elektronického dokladu*. V poli **Workflow elektronického dokladu** vyberte workflow z předchozího kroku.
5. Pokud převažují tuzemští zákazníci, nastavte profil jako **Výchozí**. Pro zákazníky, kterým se e-faktura neodesílá, vytvořte druhý profil bez elektronického dokladu a přiřaďte jej na jejich kartu.

Další informace o workflow a profilech odesílání najdete v článku [Nastavení elektronických dokumentů](https://learn.microsoft.com/cs-cz/dynamics365/business-central/finance-how-setup-edocuments).

## Nastavení financí

1. Vyberte ikonu ![Žárovky, která otevře funkci Řekněte mi](media/ui-search/search_small.png "Řekněte mi, co chcete dělat"), zadejte **Nastavení financí** a poté vyberte související odkaz.
2. Zapněte přepínač **Povinná SK eFaktura**.
3. Volitelně nastavte filtr zákazníků, pro které se e-faktura vytváří (například **Kód země/oblasti** = SK). Doklady zákazníků mimo filtr se do e-fakturace nezahrnou.

> [!NOTE]
> Filtr může nechtěně vyřadit i zákazníky, kteří e-fakturu dostávat mají (například zahraniční plátce DPH registrované na Slovensku nebo subjekty bez DIČ). Pokud žádná omezení nepotřebujete, nechte filtr prázdný a jednotlivé doklady vyřazujte přepínačem přímo na dokladu.

## Kmenová data

Pro vytvoření platného XML ve formátu Peppol BIS Billing 3.0 zkontrolujte tato data:

|Kde|Co nastavit|
|-|-|
|Informace o společnosti, zákazníci, dodavatelé|**DIČ** = IČ DPH s prefixem SK (např. SK2120705829), **Daňové IČ** = slovenské DIČ, 10 číslic bez prefixu a mezer (např. 2120705829), **IČO** = 8 číslic. Z Daňového IČ se skládá Peppol ID ve tvaru 0245:DIČ.|
|Informace o společnosti|Vyplněný e-mail, telefon a kontaktní osoba, bankovní účet a adresa.|
|Zákazníci|Vyplněný e-mail (používá se pro záložní doručení e-mailem).|
|Země/oblasti|Pro Slovensko **Schéma DPH** 0245, **Kód ISO** SK a **Číselný kód ISO** 703.|
|Nastavení účtování DPH|U každé kombinace vyplněná **Kategorie daně**: S (sazby 23 %, 19 %, 5 %), AE (přenesení daňové povinnosti), K (dodání do EU), G (vývoz), E (osvobozeno), O (mimo předmět daně). U kategorií AE, K, G, E a O přiřaďte **Doložku DPH** s důvodem osvobození. Kód Z se na Slovensku nepoužívá.|
|Způsoby platby|Kód Peppol podle číselníku [UNCL4461](https://docs.peppol.eu/poacc/billing/3.0/codelist/UNCL4461/) - např. 30 bankovní převod, 49 inkaso, 59 SEPA inkaso.|
|Měrné jednotky|**Mezinárodní standardní kód** podle číselníku [UN/ECE Rec. 20](https://docs.peppol.eu/poacc/billing/3.0/codelist/UNECERec20/) - např. H87 nebo EA pro kusy.|

> [!NOTE]
> Pole GLN na kartě zákazníka a přepínač Použít GLN v elektronických dokumentech se pro SK eFakturu nepoužívají.

## Příjem dokladů

Chování při příjmu se nastavuje na kartě služby elektronických dokumentů na záložce **Importování** (automatický import a jeho interval, automatické zpracování, ověření přijímající společnosti, hledání zboží a účtů). Popis jednotlivých polí najdete v článku [Nastavení elektronických dokumentů](https://learn.microsoft.com/cs-cz/dynamics365/business-central/finance-how-setup-edocuments).

Doporučujeme:

- Na stránce **Nastavení nákupů a závazků** vyplnit výchozí účet MD pro řádky neobsahující zboží a pro dobropisy a záporné řádky také účet Dal. Bez nich se nákupní doklad z řádků bez zboží nevytvoří.
- Na kartě dodavatele zkontrolovat pole **Přijmout e-dokument do**. Výchozí hodnota je *Nákupní objednávka*, proto dodavatele služeb a režie přepněte na *Nákupní faktura*. Pro nákup zboží na objednávku ponechte *Nákupní objednávka*.
- Na začátku provozu nechat **Automatické zpracování** vypnuté (tak je nastaveno po akci Importovat konfiguraci). Účetní přijatý elektronický dokument zkontroluje a nákupní doklad vytvoří akcí **Znovu zpracovat dokument**.

> [!NOTE]
> Čas a interval automatického importu nastavte v polích **Čas zahájení importu** a **Minuty mezi spuštěními**, která se zobrazí po zapnutí **Automatického importu**. Pole Počáteční čas dávky patří k dávkovému exportu, který se pro SK eFakturu nepoužívá.

## Samofakturace

Samofakturace je podporována od Business Central verze 29 a pouze pro odesílání.

1. Pokud je služba již nastavená, spusťte na stránce Nastavení E-Postar Flowis znovu akci **Importovat konfiguraci**, aby se načetla definice pro samofakturaci.
2. Na kartě dodavatele zapněte **Smlouva o samofakturaci** a vyplňte číselnou řadu v poli **Č. faktur samofakturace**.
3. Na kartě dodavatele i v Informacích o společnosti otevřete **Účast na službě pro e-dokumenty**, vyberte službu FLOWIS a jako **Identifikátor účastníka** zadejte Daňové IČ (dodavatele, resp. vaší společnosti).
4. Ve **Výběru sestav - nákup** zkontrolujte sestavu pro použití *Faktura samoobslužného vyúčtování* se zapnutým **Použít pro přílohu e-mailu**.

## Oprávnění

Oprávnění pro e-fakturaci jsou součástí sad oprávnění SK Legislative Pack. Přehled sad najdete na stránce [SK Legislative Pack](sk-legislative-pack.md).

## Viz také

[SK eFaktura](sk-efaktura.md)  
[SK Legislative Pack](sk-legislative-pack.md)  
[ARICOMA Řešení](solutions.md)  
[Nastavení elektronických dokumentů (Microsoft Learn)](https://learn.microsoft.com/cs-cz/dynamics365/business-central/finance-how-setup-edocuments)
