# Data Model


```
Post

* id: String    [[to be generated from crawled website URL to ensure uniqueness between crawling activities]]
* title: String    
* categories: Array<String>    [[based on tag ontology]]
* location: String    [["Einsatzort"]]
* task: HTML String    [["Aufgabe/Aufgabenfeld", as HTML text from crawled website]]
* target_group: HTML String    [["Zielgruppe"]]
* timing: HTML String    [[e.g., when to start]]
* effort: HTML String    [["Zeitaufwand", e.g., 1 day per week]]
* opportunities: HTML String    [["Möglichkeiten/Chancen, wie bieten an"]]
* organization: HTML String    [[Name, address, phone, email etc. as HTML string from crawled website]]
* contact: HTML String [[Name, address, phone, email etc. of contacting person as HTML string from crawled website]]
* link: URL  [[linked of crawled website]]
* source: string [[ e.g., www.ehrenamtssuche-hessen.de ]]
* image: URL
* map_address: JSON  [[result of request from map provider, e.g., Google maps or OSM. Use heuristics to determine best source for address, e.g., contact, organization or location]]
* lat: ﬂoat  [[latitude; should be part of map_address. Only use as additional attribute if needed by ElasticSearch
* lon: ﬂoat [[longitude]]
```