# System Architecture - Frontend
- [WebApp](#webapp)
- [Pages](#pages)
   * [Home](#home)
   * [Posts](#posts)
   * [About Us](#about-us)
   * [Imprint](#imprint)
   * [Privacy](#privacy)
- [Store](#store)
  * [Post Module](#search-module)
  * [Search Module](#posot-module)
  * [Root Store](#root-store)
- [Components](#components)
  * [MainHeader and SearchHeade](#mainheader-and-searchheader)
  * [SearchComponent](#searchcomponent)
    - [Searchbar component](#searchbar-component)
    - [AreaSelect component](#areaselect-component)
    - [LocationSearchBar component](#locationsearchbar-component)
    - [Radius component](#radius-component)
 * [Posts](#posts)
    - [MapButton](#mapbutton)
    - [MapCard](#mapcard)
    - [PostCard](#postcard)
    - [PostListItem](#postlistitem)
    - [PostPagination](#postpagination)
- [Algorithms](#algorithms)
  * [Autocomplete Location](#autocomplete-location)



# WebApp
The Web-Client for the 'einander-helfen' project has been written using [vuejs](https://vuejs.org/) with the [vuetify](https://vuetifyjs.com/en/) component library.

The application is mainly split into two different functionalities, searching posts by entered search parameter and presenting the matching posts on the Posts page. The search can be triggered from the Home page or the searchbar in the header on the Posts page. 


## Pages
The client uses the [vue-router](https://router.vuejs.org/) plugin to implement the page as a [SPA](https://en.wikipedia.org/wiki/Single-page_application).

The following pages are implemented:
* Home
* Posts
* About Us
* Imprint
* Privacy


### Home
![Home](https://user-images.githubusercontent.com/73997608/106878905-cd684b00-66da-11eb-98e4-608d6b553ac7.png)

The default entrypoint of the application.
The main feature is the search input group. It consists of five elements:
* [Searchbar](https://github.com/hochschule-darmstadt/einander-helfen/wiki/System-Architecture---Frontend#searchbar-component): Here the user can hint for tags from an onthology or insert custom text to search for.
* [Area-Select-Dropdown](https://github.com/hochschule-darmstadt/einander-helfen/wiki/System-Architecture---Frontend#areaselect-component): This dropdown allows the user to switch between looking for national (Germany) or international posts.
* [Location-Input](https://github.com/hochschule-darmstadt/einander-helfen/wiki/System-Architecture---Frontend#locationsearchbar-component): This field tries to autocomplete the input to a german postal code and city combination if 'Deutschland' is selected in the Area-Select-Dropdown. If 'International' is selected, the autocomplete attempts to fill in a country name for geo queries.
* [Radius-Dropdown](https://github.com/hochschule-darmstadt/einander-helfen/wiki/System-Architecture---Frontend#radius-component): Here the user can set a radius to search around the selected location.
* Search-Button: With this button the search is being started. It redirects the user to the posts page.

The header is placed on the top of the page. It contains the logo from einander-helfen.org, a caption, a menu and an image carousel. Below the search input group are four cards. Every card represents one category. They are clickable and can be used for searching the shown tag.

### Posts
![Result Page in desktop view](https://user-images.githubusercontent.com/73997608/106879086-00124380-66db-11eb-9ad0-146ba359c0ee.png)
![ResultPage in mobil view](images/ResultPageMobil.png)

This page has the main functionality of the application. It consists of three sections. On desktop devices there is a list of found postings on the left and a map with the locations of these postings on the right. When a post is selected the detail view of the post will be shown on the right side instead of the map. On the desktop version you can toggle between the map and the details of a post with the "Karte" and the "Details" button. If a post has no geolocation, the button "Karte" will be greyed out and disabled. If you hover over the grey button, a tooltip will be displayed. The displayed text is 'Der Pin für dieses Angebot kann auf der Karte nicht angezeigt werden, da keine Geodaten hinterlegt sind.', so the user will be informed why he cannot click on the button.
On mobile devices the map is hidden by default and can be toggled via the "Karte anzeigen/Karte ausblenden"-button. If shown, the map is on top, the postings are below. When a post is selected the detail view will be shown below the selected post and the map can be shown on the top at the same time.
The same searchbar as on the Home page is located in the header on the top of the page enabling the user to enter further search criteria.
To load the results dynamically the client sends an [ajax request](https://developer.mozilla.org/en-US/docs/Web/Guide/AJAX/Getting_Started) to an [Elasticsearch](https://www.elastic.co/elasticsearch/) index and receives the postings from there ([see data model](https://github.com/hochschule-darmstadt/einander-helfen/wiki/System-Architecture/#data-model)). The results are being paginated (10 per page) and loaded in chunks of 100 to be able to display more markers on the map at the same time.

The map view shows the location of the loaded posts. You can hover every pin to see the title of the corresponding post. The detail view shows all information of a post. The displayed data matches the [data model](https://github.com/hochschule-darmstadt/einander-helfen/wiki/System-Architecture/#data-model).

### About Us
A page that displays information about the use and background of the project where you can also see which providers are currently covered.

### Imprint
A page where legal texts are shown. [e-recht24](https://www.e-recht24.de/) was used to create the page.

All image sources are also referenced.

### Privacy
A page where information about the privacy policy is being shown. [e-recht24](https://www.e-recht24.de/) was used to create the page.


## Store
(Vuex)[https://vuex.vuejs.org/] is used to implement an application-wide storage. The store is divided into three modules.  

### Posts Module
The Posts-Module is responsible for the post, selected post as well as paging handling. It provides storaging functionality and store all loaded posts, the selected post id, the seleted page and other paging parameter.  

### Search Module
The Search-Module is responsible for handling the search parameter. It manages the search value, the selected location, the selected radius and if the search is national or international.  

### Root Store
The Root-Store-Module includes the previously mentioned modules and provide some more function based functionality. In the Root-Store the loadPosts function is implemented, which executes the findPost request based on the search and paging parameter. If no posts are found for the selected search radius, the function increase the radius and executes itself automatically. It stores the responding posts and the total result size on the Posts-Module. Furthermore, there are two functions (*hydrateStateFromRoute*, *updateURIFromState*)to serialise and deserialise the search parameter with the route. 

## Components

### MainHeader and SearchHeader
There are two different types of header. The MainHeader Component is used on the Home Page. This header doesn't have much functionality. It only shows the count of national and international stored posts and provides a menu for the navigation.  
The SearchHeader Component is used on every other page. Instead of the count it contains the SearchComponent. The SearchComponent will be explained later. Also it has the menu for navigation.  
Both menus are responsive and minimize their content based on the page width. The main focus for the MainHeader is to show the logo and present the website. The main focus of the SearchHeader is to provide the search functionality.


### SearchComponent
The SearchComponent is used on the Home page as well as in the header component of all pages, except on the Home.vue page. Both use the same search functionality and component.  

The SearchComponent includes five other components (the SearchBar component, the AreaSelect, the LocationSearchBar component, the RadiusSelect component and the SearchButton) to specify the search parameter. These components only handle the input parameter and will be explained later. The SearchComponent combines all these input variables, handles the search behavior and saves them in the store. 

Utilizing Elasticsearch for searching, the functions implemented in Postservice.ts, particularly Postservice.findPosts(), is used. Matched posts are shown as result at the Posts.vue view.

#### Searchbar component
The searchbar is implemented via a v-combobox. Searching for user inputs is being done by matching the search term with the posts made available by Elasticsearch via search query. In particular, the fields "task", "title" and "categories" from posts are matched against the search query. Multiple search terms are connected via 'OR' to find any matching posts.  

Items available for autocompletion are loaded from the file tags-einander-helfen.csv. In general, the "label" field from tags-einander-helfen.csv is used for representing items for autocompletion. When the user inputs a term in the searchbar, it would match with the "synonyms" field of an item. The items are represented as a concatenated string of the label and the synonym in brackets (e.g. "Aufsicht (Beaufsichtigung)"). The items available for autocompletion are currently only ranked via placement of the search term: Does the beginning of the autocompleted item match with the search term (high priority, ranking: 2.0), is the search term a successive word of the autocompleted item (medium priority, ranking: 1.0) or is the search term just a substring of any other part from the autocompleted item (low priority, ranking 0.5)? Items displayed in the autocomplete dropdown are ordered based on this ranking, in descending order, from high to low. 

Autocompletion starts when at least two characters are present in the searchbar / inputted by the user. When no item matches with the users search input, the text "Drücken Sie Enter für eine Freitextsuche mit Ihrer Eingabe" is displayed instead. Items from autocompletion can be picked by pressing 'enter'. Additionally, pressing 'enter' while focusing the searchbar routes to Posts.vue to view all matched posts. 

There are future plans to integrate the term frequency of words in posts into the ranking process of autocompleted items. This will likely be done via the "occurrences" field from the tags-einander-helfen.csv provided by the ETL process from backend site.

#### AreaSelect component
This component lets the user switch between looking for national (Germany) and international posts. By default "Deutschland" (Germany) is selected. 
In this setting the location input asks for cities and/or German postal codes and tries to autocomplete to that once the user starts typing. 
Selecting "International" in the AreaSelect dropdown menu slightly changes the UI. The hint text in the location component switches from "Ort oder PLZ" (location or postal code) to "Land" (country). If the location component already contains an input while switching area select, the text will be deleted. The radius component becomes disabled and will be reset to "Überall". If the user starts typing into the location component now it tries to autocomplete to a country.

#### LocationSearchBar component
The component is based on a location service. At the beginning the generated csv file (as in 'Backend autocomplete location') is loaded. On the frontend side, the custom component uses an autocomplete component. When the user clicks on the location input field, no locations are displayed. Entering at least one character or number starts the autocomplete process. The user gets an overview of ten different sorted results in the dropdown list. With each character or number, the autocomplete is more precisely tailored to the users needs. The user can select one of the results with the mouse or alternatively by pressing 'enter'. After the user presses 'enter' again the search starts and redirects the user to the posts page. 

The selected values will be transferred on the results page and remain filled in. It is not possible to select a free text. If free text is entered and the component loses focus, the value is deleted. The selection of items depends on the postal code, the name, or a combination of both, starting with the postal code. Only ten of the selected items are displayed in the drop-down menu. The items are sorted according to their rank. The ten highest ranks are displayed. Since the same city may be displayed more than once, because it may have several postal codes, only five of the same city are displayed. If there are no five results due to this diversity, the results are filled up with the discarded values. 

#### Radius component
In addition to the LocationSearchbar, the user can limit the search radius. For this purpose they can use the radius component. This is implemented as a dropdown list. The user can limit their radius to '5 km', '10 km', '25 km', '50 km' or 'Überall'. The default value is 'Überall'. 

### Posts
To display the posts based on the search parameter there are multiple components. These components are used on the Posts page. 

#### MapButton
This is a simple component to toggle the map. Is is used in Posts.vue if the display viewpoint is like a smartphone. 

#### MapCard
This components is used in Posts.vue and renders a Leaflet map. On the map are pins for the found posts based on the search. Also if a post is selected the map focused on the selected post, otherwise it sets the view to display all pins.

#### PostCard 
This component is used in Posts.vue and is displayed if the viewpoint is like a desktops. It displays the detail properties of a selected post. With a button the user can switch between this detail view of a post and the map, because they are located on the same spot on the display. 

#### PostListItem
Every post based on the search is presented in a paginated list on Posts.vue. Each post item is presented with this component. If the user clicks on this component, the associated post will be selected and the details of this post will be displayed. On a smartphone viewpoint the content of the post is presented with this components. The component implements a collapsing behavior. It can expand to present the details. On desktop this job is done by the MapCard component.

#### PostPagination
This component is used to paginate through the posts based on the search. The component is used below the displayed posts on Posts.vue.

## Algorithms

### Autocomplete Location
To provide the data for the autocomplete location component on the homepage, a script was written in python. This script generates a file containing the composite name (postal code, location name and state), location name, postal code, state, lat, lon and the rank. The rank is the area in square kilometer. The composite name is used for the auto-complete function. The script reads three files. The file 'postcode_placename_state.csv' contains the postal code, the location name and the state. This file is provided by https://www.suche-postleitzahl.org/downloads (zuordnung_plz_ort). The next file 'postcode_area.csv' contains the postal code and the area. It can be retrieved from https://www.suche-postleitzahl.org/plz-karte-erstellen (plz-5stellig-daten.csv). The last file 'postcode_lat_lon.csv' contains the postal code, lat and lon. This file is hosted by the project OpenGeoDB, which provides a database that contains the geocoordinates and postal codes. The file can be found here: http://www.fa-technik.adfc.de/code/opengeodb/PLZ.tab.

First the script reads the three files. Then the script iterates over all the elements in the file containing the postal code, location name and state. In each step the script searches for the respective entry in the other two files using the postal code. If there is no entry for lat and lon, the script queries the OpenStreetMap API to get the location.

Second, the script generates aggregated locations. That is, the script searches all items that contain the same location name and state. Then the ranking (area) is summed up and the string " (alle)" is appended to the location name. To get the lat and lon of the center of the location, the OpenStreetMap API is queried which returns the center.

Finally, the script saves all elements in a csv. The csv is placed into the public/files directory where it can be read by Vue.js.

The script is executed once to create the final file. Since the postal codes changes over time (see https://www.deutschepost.de/de/d/deutsche-post-direkt/datafactory/download_postleitdaten.html), all files should be updated once a year.