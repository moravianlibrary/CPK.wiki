# Novinky v2.7.0jelen

Filtr instituce 
* faseta instituce byla zcela přepracována
* výběr zvolených zdrojů (institucí) neprobíhá okamžitě po zvolení jednoho zdroje, ale teprve po kliknutí na _Aktualizovat výsledky_. Tato změna závažným způsobem snižuje nároky výkon serveru a tedy i dobu odezvy serveru při přepočítávání výsledků dotazu
* přihlášený uživatel má možnost ve filtru Instituce přepínat mezi dvěma volbami - mé registrované knihovny / mé oblíbené zdroje. Oblíbené zdroje může ukládat do svých preferencí.
* geolokace pro výběr nejbližších knihoven ( je ve vývoji)

Hledání a filtrování
* redesign celého mechanismu vyhledání včetně pokročilého hledání ve snaze sjednotit a zjednodušit celý proces použití portálu
* omezení našeptávače zapnutými fasetami ve výsledcích dotazů
* asynchronní dotahování faset  a výsledků dotazů
* tlačítko _Hledat_ lze otevřít v nové záložce
* obohacování o nepreferované termíny z báze Národních autority u autorů, korporací, akcí, témat a žánrů

Fasety
* při otevírání do samostatného tabu zůstanou i hierarchické fasety rozbalené tak jak byly v původním okně 
* smazání některých hodnot z fasety _Typ výpůjčky_
* úprava různých zápisů nejčastějších hodnot ve fasetě Vydavatel (issue 22 a 20)
* zrušeny fasety _Edice_ a _Období_

Zobrazení výsledků
* na prázdný dotaz portál vrací na začátku  seznamu výsledků předvybraný set “hezkých" záznamů
* přidání informace o zdrojovém dokumentu do výsledků vyhledávání (issue 89)

Zobrazení úplného záznamu
* přesunutí roletky pro výběr instituce nad Jednotky (issue 36)
* přidání permalinku záznamu (issue 83)
* záložky _MARC/UNIMARC_ a _Dublin Core_ přejmenovány na _Metadata_ (issue 95)
* odkaz zpět na výsledky hledání (issue 81)

Data
* odstraněny duplicitní jednotky a záznamy ze Souborného katalogu u přímo zapojených knihoven
* odfiltrovány všechny zdroje, které ještě nejsou z nějakého důvodu zapojeny komplexně (tj. včetně eduID, NCIP, API, …)
* zaindexovány fulltexty z Národní digitální knihovny (tj. Kramerius MZK)

Patička
* úprava patičky
* doplnění článků o portálu a knihovnách do patičky (děkujeme MKP za  jejich vytvoření)

Služby pro registrovaného uživatele
* historie výpůjček pro Alephy (v plánu ještě úprava zobrazení a proklik na záznam)
* možnost uložit si oblíbené zdroje ve fasetě Instituce
* úprava přihlašovacího okna, historie posledních přihlášení

Vzhled
* sjednocení a úprava barev, fontů, ikon a řádkování