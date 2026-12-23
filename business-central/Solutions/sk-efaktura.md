---
title: ARICOMA SOLUTIONS - SK eFaktura
description: Slovenská elektronická fakturace (SK eFaktura) v rámci SK Legislative Pack - odesílání a příjem e-faktur přes síť Peppol.
author: simik
date: 16/12/2026
reviewer: janousek
ms.service: dynamics-365-business-central
ms.search.keywords: Slovak, SK, e-invoicing, eFaktura, Peppol, Flowis, E-Documents
---

# SK eFaktura

> Aktualizace 23.12.2026

Od 1. 1. 2027 musí subjekty na Slovensku povinně vystavovat a přijímat elektronické faktury. SK Legislative Pack rozšiřuje modul **E-Documents** v Business Central o slovenské náležitosti e-faktury ve formátu **Peppol BIS Billing 3.0** a o integraci s e-poštárem **Flowis**, který doklady doručuje a přijímá prostřednictvím sítě **Peppol**.

## Přínosy

- Automatické odeslání e-faktury hned po zaúčtování dokladu.
- Slovenské náležitosti e-faktury včetně zálohových daňových dokladů a DPH v cizí měně.
- Přehled o stavu doručení přímo v Business Central.
- Příjem dodavatelských e-faktur a vytvoření nákupních dokladů.

## Podporované doklady

|Směr|Doklady|
|-|-|
|Odesílání|Prodejní faktura, prodejní dobropis, servisní faktura, prodejní zálohový daňový doklad, prodejní zálohový dobropis, samofakturační nákupní faktura a dobropis (BC 29)|
|Příjem|Nákupní faktura, nákupní dobropis|

Před prvním použitím je nutné provést nastavení podle stránky [SK eFaktura - nastavení](sk-efaktura-setup.md).

## Odeslání dokladu

Prodejní doklady vytvářejte a účtujte obvyklým způsobem. Po zaúčtování (akcí **Účtovat** i **Účtovat a odeslat**) se automaticky vytvoří elektronický dokument, vygeneruje se XML a odešle se do služby Flowis.

Na fakturách a dobropisech jsou k dispozici tato pole:

|Pole|Popis|
|-|-|
|**Typ dokladu Peppol**|Typ dokladu podle číselníku [UNCL1001](https://docs.peppol.eu/poacc/billing/3.0/codelist/UNCL1001-inv/). Předvyplní se výchozí hodnotou (např. 380 pro fakturu). Změňte jej jen u specifických dokladů.|
|**Neodesílat SK eFakturu**|Vyřadí doklad z elektronické fakturace (například interní opravy).|

![Prodejní faktura s poli SK eFaktury](media/sk-efaktura-sales-invoice.png "Prodejní faktura - Typ dokladu Peppol a Neodesílat SK eFakturu")

> [!WARNING]
> Přepínač **Neodesílat SK eFakturu** nepoužívejte u dokladů s DPH, které podléhají povinné e-fakturaci. Doklad by nebyl odeslán, což je v rozporu se slovenskou legislativou.

Opravu zaúčtované faktury proveďte standardními akcemi **Opravit**, **Storno** nebo **Vytvořit opravný dobropis**. Vzniklý dobropis se odešle stejně jako faktura.

### Stav elektronického dokumentu

Elektronický dokument otevřete z panelu akcí zaúčtovaného dokladu nebo ze seznamu **Elektronické dokumenty**. Na kartě sledujete:

- **Stav** dokumentu v Business Central - *Probíhá*, *Zpracovaný*, *Chyba*.
- Stav vůči službě v informačním panelu - například *Exportováno*, *Odesláno*, *Schváleno*, *Chyba odeslání*.
- **Protokoly dokladu** (vznik XML a odeslání) a **Protokoly integrace** (komunikace se službou Flowis).

![Karta elektronického dokumentu](media/sk-efaktura-edocument.png "Karta elektronického dokumentu")

Potvrzení o doručení se načítá automaticky frontou úloh. Ručně jej můžete načíst akcí **Získat schválení**.

Pokud na zaúčtovaném dokladu spustíte znovu odeslání a doklad již byl úspěšně odeslán, systém jej podruhé neodešle a zobrazí upozornění.

## Zálohy

- Zálohový daňový doklad se vytvoří a odešle po zaúčtování platby zálohy (při zapnutém automatickém účtování DPH). Pokud automatické účtování nepoužíváte, zaúčtujte daňový doklad ručně.
- Konečná faktura s odpočtem záloh se odešle po zaúčtování prodejní faktury s připojenými zálohami. XML obsahuje odkaz na zálohové daňové doklady.
- Dobropis zálohy vytvořte na položkách prodejní zálohové faktury akcí **Účtovat daňový dobropis**.

> [!NOTE]
> Funkce **Uzavřít zálohu** elektronické dokumenty nepodporuje, pro dobropis zálohy ji nepoužívejte. Nákupní zálohy a vrácení přeplatku nákupní zálohy nejsou podporovány.

## Datum vystavení e-faktury

Finanční správa SR požaduje, aby datum vystavení elektronické faktury odpovídalo dni jejího odeslání.

- **Daňový doklad k přijaté platbě a dobropis k záloze** - datum vystavení v XML je vždy den odeslání. Datum zdanitelného plnění ani datum zaúčtování se nemění.
- **Faktury a dobropisy** - řídí se nastavením **Datum vystavení prodejní faktury** (datum dokumentu, nebo datum odeslání).
- Skutečně odeslané datum vidíte na elektronickém dokumentu v poli **Datum vystavení odeslaného dokladu**. Pokud se liší od dne odeslání, zobrazí se na dokumentu varování. Varování odeslání neblokuje.

## Samofakturace

Od Business Central verze 29 lze odesílat samofakturační doklady. Samofakturační fakturu vytvoříte jako nákupní fakturu u dodavatele se zapnutou smlouvou o samofakturaci, dobropis jako nákupní dobropis (ručně nebo akcí **Opravit**). Typ dokladu (389, resp. 261) se doplní automaticky.

U dobropisu vždy uveďte odkaz na původní samofakturační fakturu. Dodavatel musí mít u svého e-poštára aktivní příjem samofakturačních dokladů.

## Příjem dokladů

Přijaté doklady se stahují ze služby Flowis automaticky v nastaveném intervalu, nebo ručně akcí **Přijmout** na službě elektronických dokumentů. Najdete je v seznamu **Elektronické dokumenty** (filtr **Vstupní**).

Další zpracování probíhá standardně podle nastavení služby a karty dodavatele - z elektronického dokumentu se vytvoří nákupní faktura nebo se doklad spáruje s nákupní objednávkou. Postup najdete v článku [Použití elektronických dokumentů v nákupu](https://learn.microsoft.com/cs-cz/dynamics365/business-central/finance-how-use-edocuments-purchase).

- **Neznámý dodavatel** - dodavatel se hledá podle čísla dodavatele uvedeného v XML, GLN a IČ DPH (pole **DIČ**). Jen pokud XML neobsahuje IČ DPH ani GLN, hledá se podle IBAN, telefonu a nakonec názvu a adresy. IČO se při hledání nepoužívá. Pokud dodavatel neexistuje, systém jej nezaloží. Založte kartu dodavatele s IČ DPH podle faktury a na elektronickém dokumentu spusťte akci **Znovu zpracovat dokument**.
- **Řádky bez zboží** - účet se hledá nejprve v **Mapování textu na účet** pro daného dodavatele, pak v mapování bez dodavatele a nakonec se použije výchozí účet MD z Nastavení nákupů a závazků (u dobropisů a záporných řádků účet Dal).
- **Párování s objednávkou** - řádek zboží lze spárovat jen s množstvím, které je přijato a dosud nefakturováno. Příjemku proto zaúčtujte před párováním.

> [!NOTE]
> Elektronicky nelze přijímat daňové doklady k přijaté platbě a samofakturační doklady. Jejich příjem kontrolujte přímo v portálu e-poštára.

## Řešení problémů

Při **chybě exportu** se XML nevytvořilo - příčinou je téměř vždy chybějící údaj v nastavení nebo kmenových datech (detail v Chybových zprávách a Protokolech dokladu). Při **chybě odeslání** XML vzniklo, ale služba Flowis nebo síť Peppol jej odmítla (detail v Protokolech integrace).

Zaúčtovaný doklad nestornujte. Opravte příčinu, na kartě elektronického dokumentu spusťte akci **Znovu vytvořit dokument** a poté akci **Odeslat dokument** (workflow se při opětovném vytvoření nespouští).

Pokud z chybové zprávy není zřejmé, který údaj chybí, stáhněte XML z Protokolů dokladu a zkontrolujte jej ve validátoru Peppol (např. <https://epostak.sk/peppol-validator>).

|Příznak|Řešení|
|-|-|
|Elektronický dokument po zaúčtování nevznikl|Zkontrolujte profil odesílání zákazníka, přepínač **Neodesílat SK eFakturu** na dokladu a filtr v Nastavení financí.|
|Chybí kategorie daně nebo důvod osvobození|Doplňte **Kategorii daně** a **Doložku DPH** v Nastavení účtování DPH.|
|V XML je neplatný kód měrné jednotky|Doplňte **Mezinárodní standardní kód** u měrné jednotky.|
|Příjemce nenalezen v síti Peppol|Zkontrolujte **Daňové IČ** zákazníka (10 číslic bez prefixu SK), případně zapněte záložní doručení e-mailem.|
|Chyba kvůli prázdným kontaktním údajům|Vyplňte e-mail, telefon a kontaktní osobu v Informacích o společnosti.|
|Ověření připojení selže nebo vrací 403|Zkontrolujte, že ID účtu a přihlašovací údaje patří ke zvolenému prostředí (test/produkce) a k DIČ společnosti. Pak použijte **Obnovit přístupový token** a **Ověřit připojení**.|
|422 invalid_xml po aktualizaci|Aktualizujte definice výměny dat akcí **Importovat konfiguraci**.|
|Fronta úloh pro odeslání nebo příjem končí chybou|Úlohy musí běžet pod uživatelem s odpovídající licencí a oprávněními.|

## Omezení

- Přílohy e-faktury mohou být pouze ve formátu PDF, XLSX, CSV, PNG, JPEG nebo ODS. Celková velikost XML nesmí překročit 2 MB (přílohy cca do 1,4 MB).
- Samostatný textový řádek nelze odeslat jako řádek faktury. Textové řádky lze přenést do poznámky sousední položky (pole **Sloučit poznámky k řádkům** v Nastavení E-Postar Flowis).
- Řádky se stejným zbožím se v XML sloučí do jednoho řádku.
- Dávkový export není v síti Peppol podporován. Pro odložené odeslání upravte workflow tak, aby doklad pouze exportoval, a doklad pak odešlete ručně akcí **Odeslat dokument** na kartě elektronického dokumentu.

## Viz také

[SK eFaktura - nastavení](sk-efaktura-setup.md)  
[SK Legislative Pack](sk-legislative-pack.md)  
[ARICOMA Řešení](solutions.md)  
[Elektronické dokumenty - přehled (Microsoft Learn)](https://learn.microsoft.com/cs-cz/dynamics365/business-central/finance-edocuments-overview)
