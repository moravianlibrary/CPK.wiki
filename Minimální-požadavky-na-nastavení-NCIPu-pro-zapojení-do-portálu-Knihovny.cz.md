| **Každá z následujících služeb musí umět zpracovat příchozí NCIP zprávu a vrátit validní NCIP odpověď**. |
| :----: |

| *č. ze standardu* | *název* | *stručný popis* | *vzorový vstup* | *vzorový výstup* | 
| :----- | :----- | :----- | :----- | :----- |
| 5.3.1 | **Lookup Agency** | údaje o knihovně | [vstup](https://raw.githubusercontent.com/moravianlibrary/CPKwiki/master/ncip-input/lookup-agency.xml) | [výstup](https://raw.githubusercontent.com/moravianlibrary/CPKwiki/master/ncip-output/lookup-agency.xml) |
| 5.3.2 | **Lookup Item** | údaje o exempláři (dostupnost, lokace, rezervační fronta) | [vstup](https://raw.githubusercontent.com/moravianlibrary/CPKwiki/master/ncip-input/loookup-item-itemid.xml) | [výstup](https://raw.githubusercontent.com/moravianlibrary/CPKwiki/master/ncip-output/lookup-item-itemid.xml) |
| 5.3.3 | **Lookup Request** | údaje o rezervaci či objednávce | [vstup](https://raw.githubusercontent.com/moravianlibrary/CPKwiki/master/ncip-input/lookup-request-itemid.xml)<br>[vstup](https://raw.githubusercontent.com/moravianlibrary/CPKwiki/master/ncip-input/lookup-request-requestid.xml)  | [výstup](https://raw.githubusercontent.com/moravianlibrary/CPKwiki/master/ncip-output/lookup-request-itemid.xml) |
| 5.3.4 | **Lookup User** | údaje o uživateli | [vstup](https://raw.githubusercontent.com/moravianlibrary/CPKwiki/master/ncip-input/user-lookup-by-UserId.xml) <br>[vstup (ne)prodlužování výpůjček](https://raw.githubusercontent.com/moravianlibrary/CPKwiki/master/ncip-input/prolongace/user-lookup-by-UserId.xml)<br>[vstup pro Shibboleth IdP](https://raw.githubusercontent.com/moravianlibrary/CPKwiki/master/ncip-input/authorize_user_by_lookup_user.xml) | [výstup](..blob/master/ncip-output/user-lookup-by-UserId.xml)<br>[výstup pro (ne)prodlužování výpůjček](https://raw.githubusercontent.com/moravianlibrary/CPKwiki/master/ncip-output/user-ext-notloanable.xml)<br>[výstup pro Shibboleth IdP](https://raw.githubusercontent.com/moravianlibrary/CPKwiki/master/ncip-output/authorize_user_by_lookup_user.xml) |
| 5.3.6 | **Lookup Item Set** | údaje o titulu (obsahuje seznam exemplářů) | [vstup](https://raw.githubusercontent.com/moravianlibrary/CPKwiki/master/ncip-input/luis-bib-itemid-only.xml)<br>[vstup pro přihlášeného uživatele](https://raw.githubusercontent.com/moravianlibrary/CPKwiki/master/ncip-input/luis-ext-userId.xml) | [výstup](https://raw.githubusercontent.com/moravianlibrary/CPKwiki/master/ncip-output/luis-bib-itemid-only.xml)<br>[výstup pro přihlášeného uživatele](https://raw.githubusercontent.com/moravianlibrary/CPKwiki/master/ncip-output/luis-not-for-loan.xml) |
| 5.4.13 | **Renew Item** | prodloužení výpůjčky | [vstup](https://raw.githubusercontent.com/moravianlibrary/CPKwiki/master/ncip-input/renew-item-by-User-id.xml) | [výstup](https://raw.githubusercontent.com/moravianlibrary/CPKwiki/master/ncip-output/request-item-by-User-id.xml) |
| 5.4.15 | **Request Item** | vytvoření objednávky či rezervace | [vstup](https://raw.githubusercontent.com/moravianlibrary/CPKwiki/master/ncip-input/lookup-request-itemid.xml) | [výstup](https://raw.githubusercontent.com/moravianlibrary/CPKwiki/master/ncip-output/request-item-by-User-id.xml) |
| 5.4.16 | **Cancel Request Item** | zrušení objednávky či rezrevrace | [vstup](https://raw.githubusercontent.com/moravianlibrary/CPKwiki/master/ncip-input/cancel-request-item.xml) | [výstup](https://raw.githubusercontent.com/moravianlibrary/CPKwiki/master/ncip-output/renew-item-by-User-id.xml) |
 
Služby pracují s informacemi v prvcích, které jsou buďto povinné, nebo jsou vyžadovány jen za určitých okolností. Jejich podrobný rozpis je obsažen v této **[průběžně aktualizované dokumentaci](https://docs.google.com/document/d/1yzXOjSzl56jK_K5A9TgYpz4ddPsIHEvnrzUdf0dO8eQ/edit?usp=sharing) (odkaz vede na dokument v Google Drive)**.

### Projekt xcncip2toolkit
Pokud používáte Open Source knihovní systém a budete si NCIP nastavovat sami, může se Vám hodit i Open Source nástroj **xcncip2toolkit**, který pomůže Vašemu OPACu komunikovat s discovery systémy, mezi které patří i portál Knihovny.cz.  
Související odkazy:
* [O projektu](https://code.google.com/p/xcncip2toolkit/)
* [Oficiální xcncip2toolkit repozitář](https://code.google.com/archive/p/xcncip2toolkit/source)
* [xcncip2toolkit repozitář MZK](https://github.com/moravianlibrary/xcncip2toolkit) (k dispozici i dockerfile)
* [Využití ILSDIv1_1 JAXB bindingu pro zpracování Ext prvků](https://docs.google.com/document/d/1d1ebJcxp7FOsJi_vIfWI1nX3wLwrBjUCun-w7c4R3CY/edit?usp=sharing)

### Další podrobná dokumentace

* **[Minimální NCIP požadavky](https://docs.google.com/document/d/1yzXOjSzl56jK_K5A9TgYpz4ddPsIHEvnrzUdf0dO8eQ/edit?usp=sharing)** - průběžně aktualizovaný dokument na Google Drive
* [Dokumentace NCIP](http://www.niso.org/workrooms/ncip) a jeho [XSD schéma](http://www.niso.org/schemas/ncip/v2_02/ncip_v2_02.xsd)


[Zpět na **Zpřístupnit služby - NCIP**](4.-Zpřístupnit služby---NCIP)
