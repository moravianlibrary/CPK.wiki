V případě, že budete muset sami konfigurovat nastavení OAI-PMH v Alephu, může Vám přijít vhod následující ukázka.  

| **Jedná se pouze o vzorové řešení! Názvy setů , fixů, logických bází nastavte prosím dle svých specifik.** |
| :----: |

Pro účely CPK není nutné definovat set alternativně i v Dublin Core. Pokud se nebude dělat dublin core alternativa, tak to ušetří nějaké místo na discích.

**Úprava`alephe_tab/oai/oaipubconf.xml` (vyžaduje restart WWW serveru):**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<oairoot>
<set>
  <setSpec>MZK01-CPK</setSpec>
  <setName>MZK01 pro CPK</setName>
  <internalSet>MZK01-CPK:marc21</internalSet>
</set>
<repositoryName>Aleph MZK</repositoryName>
<baseURL>http://aleph.mzk.cz/OAI</baseURL>
<adminEmail>nekdo@mzk.cz</adminEmail>
<description>
     <oai-identifier>
...
```
**Nastavení logické báze, výběr toho co bude v daném setu - `alephe/tab/tab_base.lng`**
MZK01OAI_CPK        MZK OAI vufind       MZK01             MZK01 N alldocuments not (wst=suppressed or wft=AZ)

[Zpět na **Zpřístupnit fond pro sklízení - OAI-PMH**](3.-Zpřístupnit-fond-pro-sklízení---OAI-PMH)  
