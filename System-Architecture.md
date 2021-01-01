![System Architecture](images/Diagram.png)

# WebApp
The Web-Client for the 'einander-helfen' project has been written using [vuejs](https://vuejs.org/) with the [vuetify](https://vuetifyjs.com/en/) component library.

The client uses the [vue-router](https://router.vuejs.org/) plugin to implement the page as a [SPA](https://en.wikipedia.org/wiki/Single-page_application).

The following pages are implemented:
* Home
* ResultPage
* About Us
* Imprint
* Privacy

## Home

![Home](images/Home.png)

The default entrypoint of the application.
The main feature is the search input group. It consists of four elements:
* [Searchbar](https://github.com/hochschule-darmstadt/einander-helfen/wiki/System-Architecture#searchbar-component): Here the user can hint for tags from an onthology or insert custom text to search for.
* [Location-Input](https://github.com/hochschule-darmstadt/einander-helfen/wiki/System-Architecture#autocomplete-location-component): This field tries to autocomplete the input to a german postal code and city combination for geo queries
* [Radius-Input](https://github.com/hochschule-darmstadt/einander-helfen/wiki/System-Architecture#radius-component): Here the user can set a radius to search around the selected location
* Search-Button: With this button the search is being started. It redirects the user to the resultpage.

The header is placed on the top of the page. It contains the logo from einander-helfen.org, a caption, a menu and an image carousel. Below the search input group are four cards. Every card represents one category. They are clickable and can be used for searching the shown tag.

## ResultPage

![ResultPage](images/ResultPage.png)

This is the main page of the application. It consists of three sections. On desktop devices there is a list of found postings on the left and a map with the locations of this postings on the right. On mobile devices the map is on the top, the postings are below.
A toolbar with the input field from the homepage is on the top of the page enabling the user to change his search criteria.
To load the results dynamically the client sends an [ajax request](https://developer.mozilla.org/en-US/docs/Web/Guide/AJAX/Getting_Started) to an [Elasticsearch](https://www.elastic.co/elasticsearch/) index and receives the postings from there ([see data model](https://github.com/hochschule-darmstadt/einander-helfen/wiki/System-Architecture/#data-model)). The results are being paginated (10 per page) and loaded in chunks of 100 to be able to display more markers on the map at the same time.

The map view shows the location of the loaded posts. You can hover every pin to see the title of the corresponding post. The detail view shows all information of a post. The displayed data matches the [data model](https://github.com/hochschule-darmstadt/einander-helfen/wiki/System-Architecture/#data-model).

## About Us

A page that displays information about the use and background of the project.

## Imprint

A page where legal texts are shown. [e-recht24](https://www.e-recht24.de/) was used to create the page.

All image sources are also referenced.

## Privacy

A page where information about the privacy policy is being shown. [e-recht24](https://www.e-recht24.de/) was used to create the page.


# ETL (Extract/Transform/Load)

Elasticsearch is a query engine for document-based data, which can be accessed via REST API and supports near real-time full text search. The data entries in Elasticsearch are called documents. Documents contain a JSON object and can be indexed by Elasticsearch. Documents have to be part of an index, which is a collection of documents. Because documents are not forced to have a specific set of attributes, queries across different categories of documents can be constructed.

The Elasticsearch instance for the einander-helfen project, is hosted under https://cai-einander-helfen.fbi.h-da.de/. It contains an index for all the posts. In order to store the source data from ehrenamtsuche-hessen to this index, the data is preprocessed to JSON format using python scripts.

## Overview
To populate the Elasticsearch index an ETL batch process has been implemented.
* First a webscrapper scrapps the portals from where the data should be acquired (currently only ehrenamtsuche-hessen has been implemented)
* Then the crawled data gets processed
  * New tags are being searched in the newly acquired data. These tags can be used to expand the current tag ontology
  * The tags then are being ranked according to their absolute (term) frequency
* Finally the enhanced data gets inserted into the Elasticsearch index

This process is shown in the following BPMN diagram.
![ETL BPMN diagram](images/einanderhelfen_etl_bpmn.png)

## Data extraction

The extraction process starts with checking the file system of the scraper directory. Every scraper instance extends a base class from Scraper.py and is automatically executed on each execution of the main scraping function, which is imported and called in the main.py with `run_extraction()`. 

The scraper instances are located in a sub folder of the data extraction directory (data_extraction/scraper). Adding more domains to the scraping process can be done by adding the new file to the sub directory as well as overriding the base scraper class and its functions (`parse` and `add_urls`). Every domain starts independently in its own thread. 

The scraping process for ehrenamtsuche-hessen takes about an hour, since a lot of delay, which is defined in a variable and can be changed on demand, between each page crawl is needed so the backend of ehrenamtsuche-hessen has enough time to respond with correct data. The data is then saved to the data directory on the filesystem with the name of the scraper as the filename in JSON format - For each scraper instance, a file is written.

## Data enhancement

`OUT OF DATE`

The first step of the enhancement process is to read the data from the extraction process and manipulate it.

Like the data_extraction process, every domain has its own data_enhancement instance, which enhances the crawled data specifically for each domain. A enhancement file for a new domain needs to be added to the data_enhancement/domain folder. The `default.py` does enhancements which can be applied to every domain like the tag_ontology related processing. 

The `default.py` execution scans the categories of the crawled data from ehrenamtsuche-hessen and writes those possible new values to a file in the output directory, which are not yet stored in the tag ontology. This needs to be extended for every new domain.

Currently, the data enhancement process fixes the hyperlinks of the organisations and adds a placeholder for the map address which is to be generated from the OpenStreetMap API. This was not needed right now, since the lat and lon of the job offers are already scraped from ehrenamtsuche-hessen. 

Another function is the ranking of the tags from the tag-ontology file. The task section of the crawled data is scanned and the occurences (term frequencies) of each tag in each post are accumulated which results in the rankings based on occurences for tags.

The modified data of the enhancement process is also stored in its own data folder with the scraper name as a file name in the JSON format.

## Upload to an Elasticsearch index

The first thing to check is whether the `posts` index exists. If this is the case, this index will be removed. This is done so that no remnants of the previous record exist. After that the index is created again, where the `geo_location` is set to the type `geo_point`. This value must be valid or `null`.

The upload process to the Elasticsearch server reads the enhanced data from the filesystem and generates unique IDs based on the original link of the posts by hashing it as a md5 hash.

## Automatic Cron Job Execution
The ETL process is executed by a crontab which is registerd for the `etl` user on the live server. It is executed every day at `01:00`. It executes the whole ETL process. There is no automatic execution on the staging server. The ETL process can be started with the `run_etl.sh` script which can be found in the `etl/scripts` directory.

During the execution of the ETL process log files are created. They are stored in the `etl/logs` directory. The are multiple log files. The is a genreal ETL log file (`general_etl.log`) and one log file for every scraped website. The log is named after the domain name (`domain_name.log`). The log file contain all possible log levels (More information in the chapter Logging).

DEPRECATED (But still existing):
On the production server, the script `get_data_from_staging.sh` can be executed to get the archived data from the staging server and extract it to the right location. If the production index should get updated, the `upload_to_elastic.sh` script can be executed.

## Logging

Logging is done by using singleton instances of the default logging class of python. The project uses different logger instances to better structure the logging output. Certain modules share a logging instance while other have individual logging instances. There are 4 types of logging instances:
* general_etl : logs the general etl process like starting / stopping the etl process as well as functions that don't have a clear area of responsibility (like reading / writing json files) and is shared amongst these modules
* enhancement: logs everything relating to the enhancement process and is shared across all enhancement modules
* elastic: logs everything relating to the elastic search component of the etl process
* individual loggers named after crawlers: these crawler log everything relating to the crawling process of the associated crawler
The individual logging instances can be requested via the methods provided in the LoggerFactory module.

In addition to the individual loggers, there are different levels associated with each log message. The levels that are relevant to this project in ascending order and their uses are:
* DEBUG - A debug level logging call should be at the start of every function. General progress messages like the finishing of crawling a site or URL should be under DEBUG level as well since overall progress is tracked and displayed separately.
* INFO - For general information that might be interesting at runtime, like the completion of the etl process, start of the elastic search upload.
* WARNING - For errors that are detected but can be mitigated without aborting the current process.
* ERROR - For errors that are detected that force to abort a task or process without recovery.
* Exception - While strictly speaking not a different level, it is essentially an ERROR level message. This should be used whenever an exception is caught as it will store the stacktrace in the log file together with the exception.

The writing of logfile and displaying of log messages is separated. Default behaviour is only messages with level INFO or above will get displayed to the default output while all messages of level DEBUG or above will be logged in the corresponding logfile.

# Data Model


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

# Frontend

## Autocomplete Location
To provide the data for the autocomplete location component on the homepage, a script was written in python. This script generates a file containing the composite name (postal code, location name and state), location name, postal code, state, lat, lon and the rank. The rank is the area in square kilometer. The composite name is used for the auto-complete function. The script reads three files. The file 'postcode_placename_state.csv' contains the postal code, the location name and the state. This file is provided by https://www.suche-postleitzahl.org/downloads (zuordnung_plz_ort). The next file 'postcode_area.csv' contains the postal code and the area. It can be retrieved from https://www.suche-postleitzahl.org/plz-karte-erstellen (plz-5stellig-daten.csv). The last file 'postcode_lat_lon.csv' contains the postal code, lat and lon. This file is hosted by the project OpenGeoDB, which provides a database that contains the geocoordinates and postal codes. The file can be found here: http://www.fa-technik.adfc.de/code/opengeodb/PLZ.tab.

First the script reads the three files. Then the script iterates over all the elements in the file containing the postal code, location name and state. In each step the script searches for the respective entry in the other two files using the postal code. If there is no entry for lat and lon, the script queries the OpenStreetMap API to get the location.

Second, the script generates aggregated locations. That is, the script searches all items that contain the same location name and state. Then the ranking (area) is summed up and the string " (alle)" is appended to the location name. To get the lat and lon of the center of the location, the OpenStreetMap API is queried which returns the center.

Finally, the script saves all elements in a csv. The csv is placed into the public/files directory where it can be read by Vue.js.

The script is executed once to create the final file. Since the postal codes changes over time (see https://www.deutschepost.de/de/d/deutsche-post-direkt/datafactory/download_postleitdaten.html), all files should be updated once a year.

## Components

### Searchbar component
The searchbar is placed in the header component of all pages, except on the Home.vue page. On that page it is clustered with the location component, the radius component and the search button on the center of the screen.
 
The searchbar is implemented via a v-combobox. Searching for user inputs is being done by matching the search term with the posts made available by Elasticsearch via search query. In particular, the fields "task", "title" and "categories" from posts are matched against the search query. Multiple search terms are connected via 'OR' to find any matching posts (especially relevant for the header embedded searchbar). Utilizing Elasticsearch for searching, the functions implemented in Dataservice.ts, particularly DataService.findBySelection(), are used. Matched posts are shown as result at the ResultPage.vue. 

Items available for autocompletion are loaded from the file tags-einander-helfen.csv. In general, the "label" field from tags-einander-helfen.csv is used for representing items for autocompletion. When the user inputs a term in the searchbar, that would match with the "synonyms" field of an item. The items are repesented as a concatinated string of the label and the synonym in brackets (e.g. "Aufsicht (Beaufsichtigung)"). The items available for autocompletion are currently only ranked via placement of the search term: Does the beginning of the autocompleted item match with the search term (high priority, ranking: 2.0), is the search term a successive word of the autocompleted item (medium priority, ranking: 1.0) or is the search term just a substring of any other part from the autocompleted item (low priority, ranking 0.5)? Items displayed in the autocomplete dropdown are ordered based on this ranking, in descending order, from high to low. 

Autocompletion starts when at least two characters are present in the searchbar / inputted by the user. When no item matches with the users search input, the text "Drücken Sie Enter für eine Freitextsuche mit Ihrer Eingabe" is displayed instead. Items from autocompletion can be picked by pressing 'enter'. Additionally, pressing 'enter' while focusing the searchbar routes to ResultPage.vue to view all matched posts. 

There are future plans to integrate the term frequency of words in posts into the ranking process of autocompleted items. This will likely be done via the "occurences" field from the tags-einander-helfen.csv provided by the ETL process from backend site.

### Autocomplete location component
The component is based on a location service. At the beginning the generated csv file (as in 'Backend autocomplete location') is loaded. On the frontend side, the custom component uses an autocomplete component. When the user clicks on the location inputfield, no locations are displayed. Entering at least one character or number starts the autocomplete process. The user gets an overview of ten different sorted results in the dropdown list. With each character or number, the autocomplete is more precisely tailored to the users needs. The user can select one of the results with the mouse or alternatively by pressing 'enter'. After the user presses 'enter' again the search starts and redirects the user to the resultpage. 

The selected values will be transferred on the results page and remain filled in. It is not possible to select a free text. If free text is entered and the component loses focus, the value is deleted. The selection of items depends on the postal code, the name, or a combination of both, starting with the postal code. Only ten of the selected items are displayed in the drop-down menu. The items are sorted according to their rank. The ten highest ranks are displayed. Since the same city may be displayed more than once, because it may have several postal codes, only five of the same city are displayed. If there are no five results due to this diversity, the results are filled up with the discarded values. 

### Radius component
In addition to the location searchbar, the user can limit the search radius. For this purpose he/she can use the radius component. This is implemented as a dropdown list. The user can limit his radius to '5 km', '10 km', '25 km', '50 km' or 'Überall'. The default value is 'Überall'. 
