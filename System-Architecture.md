# System Architecture
- [General System Architecture](#general-system-architecture)
  * [Data Model](#data-model)
    * [Example](#example)
- [Detailed System Architecture](#detailed-system-architecture)
  * [Backend System Architecture](https://github.com/hochschule-darmstadt/einander-helfen/wiki/System-Architecture---Backend)
  * [Frontend System Architecture](https://github.com/hochschule-darmstadt/einander-helfen/wiki/System-Architecture---Frontend)



# General System Architecture
![System Architecture](images/Diagram.png)

## Data Model
The following shows the data model, which is available in elasticsearch and is used for the communication between the frontend and the backend.

```
Post(JSON Object)
* id: String    [[to be generated from crawled website URL to ensure uniqueness between crawling activities]]
* title: String    
* categories: Array<String>    [[based on tag ontology]]
* location: String    [["Einsatzort"]]
* task: HTML String    [["Aufgabe/Aufgabenfeld", as HTML text from crawled website]]
* target_group: HTML String    [["Zielgruppe"]]
* prerequisites: HTML String [["Führerschein"]]
* language_skills: HTML String [["Englisch, Franzözisch"]]
* timing: HTML String    [[e.g., when to start]]
* effort: HTML String    [["Zeitaufwand", e.g., 1 day per week]]
* opportunities: HTML String    [["Möglichkeiten/Chancen, wir bieten an"]]
* organization: HTML String    [[Name, address, phone, email etc. as HTML string from crawled website]]
* contact: HTML String [[Name, address, phone, email etc. of contacting person as HTML string from crawled website]]
* link: URL  [[linked of crawled website]]
* source: string [[ e.g., www.ehrenamtssuche-hessen.de ]]
* geo_location: JSON Object [
                             lat: float,
                             lon: float
                            ]
* post_struct: JSON Object[
			* id: String    [[copy of Post id]]
			* title: String [[copy of Post title, but cleaned up]] 
			* categories: Array<String>    [[based on tag ontology]]
			* location: JSON Object[
                                                country: String
						zipcode: String
						city: String
						street: String
						continent: String
						]
			* task: String    [[copy of Post-attribute, but cleaned up]]
			* target_group: String		[[copy of Post-attribute, but cleaned up]]
			* timing: String	[[copy of Post-attribute, but cleaned up]]
			* effort: String    [[copy of Post-attribute, but cleaned up]]
			* opportunities: String    [[copy of Post-attribute, but cleaned up]]
			* organization: JSON Object[[Name, address, phone, email etc. as cleaned up json]
						name: String
						zipcode: String
						city: String
						street: String
						phone: String
						email: string
						]
			* contact: JSON Object[[Name, address, phone, email etc. of contacting person as cleaned up json]
						name: String
						zipcode: String
						city: String
						street: String
						phone: String
						email: string
						]
			* link: URL  [[linked of crawled website]]
			* source: string [[ e.g., www.ehrenamtssuche-hessen.de ]]
			* geo_location: JSON Object[
						lat: float
						lon: float
						]
			*map_address: JSON  [[result of request from map provider, e.g., Google maps or OSM. Use heuristics to determine best source for address, e.g., contact, organization or location]]
			]
```
### Example

<details>
  <summary>Json object according to data model - Click to expand!</summary>


```
{
   "title":"\"55plus\" - Aktive Senioren, Vorruheständler oder Frührentner als brotZeit-Frühstückshelfer für Kinder an Frankfurter Grundschulen gesucht \r\n        ",
   "categories":[
      "Macher/in",
      "Soziale",
      "Denker/in",
      "Kommunikative"
   ],
   "location":"\r\n                    Frankfurt am Main \r\n            ",
   "task":"<span>Laut den Vereinten Nationen (UN) kommt jeder vierte Grundschüler in Deutschland ohne Frühstück in die Schule, leidet dort Hunger und kann sich nicht konzentrieren.</span>\n<span>\n<strong class=\"copyright22 c2524 shameOnYouIfYouRemove\"> Ehrenamtssuche Hessen  - \r\n    \t\t\r\n\t\t\t</strong>\n</span>\r\n                         Aus diesem Grund entschloß sich die Schauspielerin Uschi Glas 2009, diesen Kindern zu helfen. Daraus entstand in der Folge der Verein brotZeit e.V., der mittlerweile in 10 Förderregionen in Deutschland tätig ist. Nun sollen auch in Frankfurt bis zu 25 Grundschulen vom Verein mit einem kostenlosen Schulfrühstück versorgt werden. \r\n\r\nHierfür werden dringend Frühstückshelfer gesucht! Vor Unterrichtsbeginn bereiten aktive Senioren, Vorruheständler, Frührentner (\"55 plus\") in den Räumen der Schule ein ausgewogenes und reichhaltiges Frühstücksbüfett, bestehend aus Tee, Milch, Müsli, Obst, Vollkornbrot, Wurst, Käse, Marmelade, Gurke, Apfel und vielem mehr, zu. \r\nGesucht werden engagierte und flexible Menschen, die Spaß und Freude daran haben, bei der Frühstücksausgabe für die Kinder mitzuhelfen. Sie bereiten das Frühstück vor und nach, unterstützen die Kinder liebevoll und geben Hilfestellung. Zeitaufwand ca. 2 Std., Anzahl der Einsatztage in Abstimmung. \r\nEs wird für die ehrenamtliche Tätigkeit eine Aufwandsentschädigung im Rahmen der so genannten Übungsleiterpauschale gezahlt.\r\n\r\nWeitere Informationen zur Aufgabe, Zeitrahmen, Vergütung, persönliche Voraussetzungen, erhalten Interessierte von der Projektleiterin Martha Musterfrau unter Telefon 01234 / 567890 oder per E-Mail an MarthaMusterfrau@brotzeit.schule",
   "organization":"<p>brotZeit e.V.<br/>\n</p>\n<p>\n<a class=\"\" href=\"https://www.ehrenamtssuche-hessen.de/index.cfm?searchTab=organization_detail&amp;organizationId=69040&amp;\" rel=\"noopener\" target=\"_blank\" title=\"zur Organisation\">\n<strong class=\"copyright44 c1543 shameOnYouIfYouRemove\"> Ehrenamtssuche Hessen  - <br/><br/>\n</strong>\r\n    Zur Detailansicht der Organisation\r\n\t\t\t\t\t</a>\n</p>",
   "contact":"<div>\n Frau Martha Musterfrau\n <br/>\n<p>\n<a href=\"http://www.brotzeitfuerkinder.com\" rel=\"noopener\" target=\"_blank\">\n<i class=\"fa fa-globe\">\n</i>\n   www.brotzeitfuerkinder.com\n  </a>\n</p>\n<i class=\"fa fa-at\">\n</i>\n<a href=\"mailto:MarthaMusterfrau@brotzeit.schule\">\n  MarthaMusterfrau@brotzeit.schule\n </a>\n<br/>\n<i class=\"fa fa-phone\">\n</i>\n 012345 / 6789012\n <br/>\n</div>\n",
   "link":"https://www.ehrenamtssuche-hessen.de/index.cfm?searchTab=job_entry_detail&jobEntryId=102688&searchLocationId=0&searchDistance=0&searchSectorIds=&searchSearchterm=&backLink=%3Fparam%26searchTab%3Dentries%26countyId%3D23%26locationId%3D423",
   "source":"www.ehrenamtssuche-hessen.de",
   "geo_location":{
      "lat":51.0667,
      "lon":8.8
   },
   "post_struct":{
      "title":"\"55plus\" - Aktive Senioren, Vorruheständler oder Frührentner als brotZeit-Frühstückshelfer für Kinder an Frankfurter Grundschulen gesucht",
      "categories":[
         "Macher/in",
         "Soziale",
         "Denker/in",
         "Kommunikative"
      ],
      "location":{
         "Country":"Deutschland",
         "zipcode":"",
         "city":"Frankfurt am Main",
         "street":""
      },
      "task":"Laut den Vereinten Nationen (UN) kommt jeder vierte Grundschüler in Deutschland ohne Frühstück in die Schule, leidet dort Hunger und kann sich nicht konzentrieren. Aus diesem Grund entschloß sich die Schauspielerin Uschi Glas 2009, diesen Kindern zu helfen. Daraus entstand in der Folge der Verein brotZeit e.V., der mittlerweile in 10 Förderregionen in Deutschland tätig ist. Nun sollen auch in Frankfurt bis zu 25 Grundschulen vom Verein mit einem kostenlosen Schulfrühstück versorgt werden. Hierfür werden dringend Frühstückshelfer gesucht! Vor Unterrichtsbeginn bereiten aktive Senioren, Vorruheständler, Frührentner (\"55 plus\") in den Räumen der Schule ein ausgewogenes und reichhaltiges Frühstücksbüfett, bestehend aus Tee, Milch, Müsli, Obst, Vollkornbrot, Wurst, Käse, Marmelade, Gurke, Apfel und vielem mehr, zu. Gesucht werden engagierte und flexible Menschen, die Spaß und Freude daran haben, bei der Frühstücksausgabe für die Kinder mitzuhelfen. Sie bereiten das Frühstück vor und nach, unterstützen die Kinder liebevoll und geben Hilfestellung. Zeitaufwand ca. 2 Std., Anzahl der Einsatztage in Abstimmung. Es wird für die ehrenamtliche Tätigkeit eine Aufwandsentschädigung im Rahmen der so genannten Übungsleiterpauschale gezahlt. Weitere Informationen zur Aufgabe, Zeitrahmen, Vergütung, persönliche Voraussetzungen, erhalten Interessierte von der Projektleiterin Kirstin Leonhardt unter Telefon 01590 / 1837960 oder per E-Mail an Leonhardt@brotzeit.schule",
      "organization":{
         "name":"brotZeit e.V.",
         "zipcode":"",
         "city":"",
         "street":"",
         "phone":"",
         "email":"",
         "link":"https://www.ehrenamtssuche-hessen.de/index.cfm?searchTab=organization_detail&amp;organizationId=69040&amp;"
      },
      "contact":{
         "name":"Frau Martha Musterfrau",
         "zipcode":"",
         "city":"",
         "street":"",
         "phone":"012345679901",
         "email":"MarthaMusterfrau@brotzeit.schule"
      },
      "link":"https://www.ehrenamtssuche-hessen.de/index.cfm?searchTab=job_entry_detail&jobEntryId=102688&searchLocationId=0&searchDistance=0&searchSectorIds=&searchSearchterm=&backLink=%3Fparam%26searchTab%3Dentries%26countyId%3D23%26locationId%3D423",
      "source":"www.ehrenamtssuche-hessen.de",
      "geo_location":{
         "lat":51.0667,
         "lon":8.8
      },
      "map_address":{
         
      }
   }
}
```

</details>



# Detailed System Architecture

[**Frontend System Architecture**](https://github.com/hochschule-darmstadt/einander-helfen/wiki/Frontend-(WebApp)-System-Architecture)

[**Backend System Architecture**](https://github.com/hochschule-darmstadt/einander-helfen/wiki/Backend-(ETL)-System-Architecture)