v2.7.0discovery

Filtr instituce 
* faseta instituce byla zcela přepracována
* výběr zvolených zdrojů (institucí) neprobíhá okamžitě po zvolení jednoho zdroje, ale teprve po zvolení volby _Aktualizovat výsledky_, tato změna závažným způsobem ušetří jak výkon serveru, tak dobu čekání na odpověď a přepočítávání výsledků dotazu
* přihlášený uživatel má možnost ve filtru Instituce přepínat mezi dvěma volbami - mé registrované knihovny / mé oblíbené zdroje. Oblíbené zdroje může uložit do svých preferencí.
* do budoucna chystáme ještě možnost využití geolokace pro výběr nejbližších knihoven, která bude fungovat i pro nepřihlášené uživatele 

Hledání a filtrování
* redesign celého mechanismu vyhledání včetně pokročilého hledání ve snaze sjednotit a zjednodušit celý proces použití portálu
* omezení našeptávače zapnutými fasetami ve výsledcích dotazů
* asynchronní dotahování faset  a výsledků dotazů
* tlačítko _Hledat_ lze otevřít v nové záložce
* obohacování o nepreferované termíny z báze Národních autority u autorů, korporací, akcí, témat a žánrů

Fasety
* otevírání i hierarchických faset do samostatného tabu
* smazání některých hodnot z fasety _Typ výpůjčky_
* úprava různých zápisů nejčastějších hodnot ve fasetě Vydavatel (issue 22 a 20)
* zrušeny fasety _Edice_ a _Období_

Zobrazení výsledků
* na prázdný dotaz portál vrací předvybraný set “líbivých záznamů”
* přidání informace o zdrojovém dokumentu do výsledků vyhledávání (issue 89)

Zobrazení úplného záznamu
* přesunutí roletky pro výběr instituce nad Jednotky (issue 36)
* přidání permalinku záznamu (issue 83)
* záložky _MARC/UNIMARC_ a _Dublin Core_ přejmenovány na _Metadata_ (issue 95)
* odkaz zpět na výsledky hledání (issue 81)

Data
* odstraněny duplicitní jednotky a záznamy ze Souborného katalogu, která nám posílají přímo zapojené knihovny
* odfiltrovány všechny zdroje, které ještě nejsou z nějakého důvodu zapojeny komplexně (eduID, NCIP, API, …)
* zaindexovány fulltexty z Národní digitální knihovny

Úvodní strana portálu 
* vyplněny šablony budoucích seznamů nejzajímavější literatury, novinek a akcí knihoven

 Patička
* úprava patičky
* doplnění článků o portálu a knihovnách do patičky (děkujeme MKP za  jejich vytvoření)

Služby pro registrovaného uživatele
* historie výpůjček pro Alephy (plánovaná úprava zobrazení a proklik na záznam)
* možnost uložit si oblíbené zdroje ve fasetě Instituce
* úprava přihlašovacího okno, historie posledních přihlášení

Vzhled
* sjednocení a úprava barev, fontů, ikon a řádkování