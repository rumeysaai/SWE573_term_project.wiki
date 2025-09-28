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





