# Wikidata Research
### What is Wikidata?
It is a free, collaborative, multilingual source of open data. Wikimedia foundation hosts this collaboratively knowledge media.
Editors and bots can create contents and edit them through a user interface or Wikidata APIs.
### How does Wikidata work?
Wikidata collects structured data and this structure mainly contains **items**, **properties** and **statements**. Each _item_ has a **label**, a **description** and some **aliases**.
_Statements_ contains a **property** and a **value** of an item. For example, [Douglas Adams (Q42)](https://www.wikidata.org/wiki/Q42)
* Each **item** has a unique ID with **Q** (e.g., Q42 = Douglas Adams)
* Each **property** has an ID with **P** (e.g., P31=instance of, P569=date of birth)
* Statements stored as triples:
* * Item->Property->Value
* Q42(Douglas Adams)->P569(date of birth)-> 11 March 1952

![Datamodel_in_Wikidata](https://github.com/user-attachments/assets/3785561b-e2cf-4457-80f3-e0083496669e)

**Data Access:** 
* Wikidata items can be queried through [Wikidata Query Service](https://query.wikidata.org/) and can be accessed the JSON versions of items through Entity Data APIs (e.g., https://www.wikidata.org/wiki/Special:EntityData/Q42.json)


```sparql


SELECT DISTINCT ?horse ?horseLabel ?mother ?motherLabel ?father ?fatherLabel (year(?birthdate) as ?birthyear) (year(?deathdate) as ?deathyear) ?genderLabel
WHERE
{
  ?horse wdt:P31/wdt:P279* wd:Q726 .     # Instance of and subclasses of Q726 (horse)

  OPTIONAL{?horse wdt:P25 ?mother .}     # mother
  OPTIONAL{?horse wdt:P22 ?father .}     # father
  OPTIONAL{?horse wdt:P569 ?birthdate .} # date of birth
  OPTIONAL{?horse wdt:P570 ?deathdate .} # date of death
  OPTIONAL{?horse wdt:P21 ?gender .}     # sex or gender

  SERVICE wikibase:label { #BabelRainbow
    bd:serviceParam wikibase:language "[AUTO_LANGUAGE],mul,fr,ar,be,bg,bn,ca,cs,da,de,el,en,es,et,fa,fi,he,hi,hu,hy,id,it,ja,jv,ko,nb,nl,eo,pa,pl,pt,ro,ru,sh,sk,sr,sv,sw,te,th,tr,uk,yue,vec,vi,zh"
  }
}
ORDER BY ?horse





