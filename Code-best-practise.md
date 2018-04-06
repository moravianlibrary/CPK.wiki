# Obecné
* Řádné odsazení. Nemíchat tabulátory a mezery. Správné odsazení jsou **4 mezery** s vyjímkou CSS šablon a view - soubory s koncovkou pthml, kde se používají **2 mezery**.
* Správné pojmenování proměnných, tříd. Proměnné a členské atributy tříd vždy začínají vždy malým písmenem, třídy velkým.
* Guard conditions - omezení zanoření. Místo:
```php
if ($this->valid()) {
    // normální zpracování
} else {
    throw new Exception();
}
```
použít:
```php
if (!$this->valid()) {
    throw new Exception();
}
// normální zpracování
```
# Šablony
* Šablony slouží pro zobrazení dat, komplikovaná logika by se měla řešit mimo ně (v controlleru či record driveru či jiném vhodném místě).
Příklad špatného kódu - řazení záznamů podle priority - mělo by se řešit v Record driveru: [CPK/themes/bootstrap3/templates/RecordDriver/SolrDefault/result-list.phtml](https://github.com/moravianlibrary/CPK/blob/a97127790c263da586a460b03fde1c067523d627/themes/bootstrap3/templates/RecordDriver/SolrDefault/result-list.phtml#L17)
* Používat short tags v PHP místo echo:
```php
<a href="/Record/<?=$this->driver->getUniqueID()?>" class="title">
```
* Vhodně escapovat výstup v šablonách