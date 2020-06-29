# Web-Client
The Web-Client for the 'einander-helfen' project has been written using [vuejs](https://vuejs.org/) with the [vuetify](https://vuetifyjs.com/en/) component library.

The Client uses the [vue-router](https://router.vuejs.org/) plugin to implement the page as an [SPA](https://en.wikipedia.org/wiki/Single-page_application).

The following pages are implemented:
---

## Home

The default entrypoint of the application.
The main feature is the search input group. It consists of four Elements:
* Tag-Input: Here the user can hint for tags from an onthology or insert custom text to search for.
* Location-Input: This field tries to autocomplete the input to a german zip and city combination for geo queries
* Radius-Input: Here the user can set a radius to search around the selected location
* Search-Button: With this button the search is being startet. It redirects the user to the resultpage.


## ResultPage
This is the main page of the application. It consists of two sections. On desktop devices there is a list of found postings on the left and a map with the locations of this postings on the right. On mobile devices the map is on the top, the postings are below.
A toolbar with the input field from the homepage is on the top of the page enabling the user to change his search criteria.
To load the results dynamically the client sends an [ajax request](https://developer.mozilla.org/en-US/docs/Web/Guide/AJAX/Getting_Started) to an [ElasticSearch](https://www.elastic.co/elasticsearch/) index and receices the postings from there ([see data model](https://github.com/hochschule-darmstadt/einander-helfen/wiki/System-Architecture/#data-model)). The results are being paginated (10 per page) and loaded in chunks of 100 to be able to display more markers on the map at the same time.

## Privacy

A page where information about the privacy policy is being shown.

## Imprint

A page where legal texts are shown.

## About Us

A page where information about the project is being shown.


# ETL (Extract/Transform/Load)
To populate the ElasticSearch index an ETL batch process has been implemented.
* First a webscrapper scrapps the portals from where the data should be acquired (currently only ehrenamtsuche-hessen has been implemented)
* Then the crawled data gets processed
  * New tags are being search in the newly acquired data. These tags can be used to expand the current tag ontology
  * The tags then are being ranked according to their absolute frequency
* At last the enhanced data gets inserted into the ElasticSearch index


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
* geo_location: Object [[{lat: float, lon: float}]]
```


# Backend auto-complete Location

To provide the data for the autocomplete location component on the homepage, a script was written in python. This script generates a file containing the composite name (postal code, location name and state), location name, postal code, state, lat, lon and the rank. The rank is the area in square kilometer. The composite name is used for the auto-complete function. The script reads three files. The file 'postcode_placename_state.csv' contains the postal code, the location name and the state. This file is provided by https://www.suche-postleitzahl.org/downloads (zuordnung_plz_ort). The next file 'postcode_area.csv' contains the postal code and the area. It can be retrieved from https://www.suche-postleitzahl.org/plz-karte-erstellen (plz-5stellig-daten.csv). The last file 'postcode_lat_lon.csv' contains the postal code, lat and lon. This file is hosted by the project OpenGeoDB, which provides a database that contains the geocoordinates and postal codes. The file can be found here: http://www.fa-technik.adfc.de/code/opengeodb/PLZ.tab.

First the script reads the three files. Then the script iterates over all the elements in the file containing the postal code, location name and state. In each step the script searches for the respective entry in the other two files using the postal code. If there is no entry for lat and lon, the script queries the OpenStreetMap API to get the location.

Second, the script generates aggregated locations. That is, the script searches all items that contain the same location name and state. Then the ranking (area) is summed up and the string " (alle)" is appended to the location name. To get the lat and lon of the center of the location, the OpenStreetMap API is queried which returns the center.

Finally, the script saves all elements in a csv. The csv is placed into the public/files directory where it can be read by Vue.js.

The script is executed once to create the final file. Since the postal codes changes over time (see https://www.deutschepost.de/de/d/deutsche-post-direkt/datafactory/download_postleitdaten.html), all files should be updated once a year.