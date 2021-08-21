# System Architecture - Backend
- [ETL (Extract/Transform/Load)](#etl--extract-transform-load-)
  * [Overview](#overview)
  * [Data extraction](#data-extraction)
  * [Data enhancement](#data-enhancement)
    + [Tag enhancement](#tag-enhancement)
    + [Enhancement of geolocation](#enhancement-of-geolocation)
    + [Detection and removal of duplicates](#detection-and-removal-of-duplicates)
  * [Upload to an Elasticsearch index](#upload-to-an-elasticsearch-index)
  * [Automatic Cron Job Execution](#automatic-cron-job-execution)
  * [Logging](#logging)
  * [Backup Strategy](#backup-strategy)
  * [Composing upload data for Elasticsearch](#composing-upload-data-for-elasticsearch)



# ETL (Extract/Transform/Load)
Elasticsearch is a query engine for document-based data, which can be accessed via REST API and supports near real-time full text search. The data entries in Elasticsearch are called documents. Documents contain a JSON object and can be indexed by Elasticsearch. Documents have to be part of an index, which is a collection of documents. Because documents are not forced to have a specific set of attributes, queries across different categories of documents can be constructed.

The Elasticsearch instance for the einander-helfen project, is hosted under https://cai-einander-helfen.fbi.h-da.de/. It contains an index for all the posts. In order to store the source data from all supported websites to this index, the data is preprocessed to JSON format using python scripts.


## Overview
To populate the Elasticsearch index an ETL batch process has been implemented.
* The webscrappers scrape the portals from where the data should be acquired
* Then the crawled data gets processed
  * New tags are being searched in the newly acquired data. These tags can be used to expand the current tag ontology
  * The tags then are being ranked according to their absolute (term) frequency
* A backup of the enhanced data is created
* If data exists, the upload data for the Elasticsearch index gets composed from the backed up data, otherwise this step is left out

This process is shown in the following BPMN diagram.
![ETL BPMN diagram](images/einanderhelfen_etl_bpmn.png)


## Data extraction
The extraction process starts with checking the file system of the scraper directory. Every scraper instance extends a base class from Scraper.py and is automatically executed on each execution of the main scraping function, which is imported and called in the main.py with `run_extraction()`. 

The scraper instances are located in a sub folder of the data extraction directory (data_extraction/scraper). Adding more domains to the scraping process can be done by adding the new file to the sub directory as well as overriding the base scraper class and its functions (`parse` and `add_urls`). Every domain starts independently in its own thread. 

The scraping process for ehrenamtsuche-hessen takes about an hour, since a lot of delay, which is defined in a variable and can be changed on demand, between each page crawl is needed so the backend of ehrenamtsuche-hessen has enough time to respond with correct data. The data is then saved to the data directory on the filesystem with the name of the scraper as the filename in JSON format - For each scraper instance, a file is written.


## Data enhancement
The enhancement process consists of a general enhancement plan which contains enhancement steps that apply to the data from all scrapers, as well as enhancement plans which are specific to the data from individual crawlers.

Both the general and individual enhancement plans are controlled via `etl/data_enhancement/enhance_data.py` and represented by individual functions. Examples for general enhancement is the removal of duplicates, an example for domain specific enhancement is the extraction of tags.
Enhancement functionalities are functionally grouped into separate modules which provide the functionality which then is used by the enhancement plans. For example, `etl/data_enhancement/enhancement_location` contains all modules relating to enhancement of location data.

The first step of the enhancement process is to read the data from the extraction process. The general enhancement plan is then applied to the data, followed by the specific plan associated to the crawled domain.
The enhanced data gets stored in `etl/data_enhancement/data`.

The following is a selection of enhancement steps:

### Tag enhancement
A function is the ranking of the tags from the tag-ontology file. The task section of the crawled data is scanned and the occurences (term frequencies) of each tag in each post are accumulated which results in the rankings based on occurences for tags.

Inside the data_enhancement folder, an output folder gets created with a file called `new_tags_<page_name>.json` which lists all new found tags which are not yet in the tag ontology. Furthermore a `ranked_tags_<page_name>.json` file gets created with the ranked tag_ontology.

### Enhancement of geolocation
The `lat_lon_enhancer.py` in `etl/data_enhancement/enhancement_location` is used to look up missing latitude and longitude for a given address. The lookup is done via the geopy API.

The `lat_lon_enhancer.py` keeps track of previously looked up addresses by storing them as well as the search result in `etl/data_enhancement/enhancement_location/geocoder_lat_lon.csv`. If no coordinates could be found for an address, these addresses are written to the file `etl/data_enhancement/enhancement_location/geocoder_blacklist.csv`. This prevents unnecessary queries.
Whenever an address is looked up, the first step is to check `geocoder_lat_lon.csv` if the address has already been looked up in the past. The geopy API is only used, when there is no data for the requested address in `geocoder_lat_lon.csv` and `geocoder_blacklist.csv`. Running this enhancement step for the first time can take a while since geopy requires at least 1 second between each request.

### Detection and removal of duplicates
Duplicates are detected by comparing the title and description of posts. If a match is found, all duplicates of the posts are removed.

`enhancement_exact_duplicates.py` in `etl/data_enhancement/enhancement_duplicates` contains the implementation of the detection and removal of duplicate posts. It uses the data within the `post_struct` section of the data instances as it doesn't contain HTML elements and therefore is unaffected by the visual representation of the data.

## Upload to an Elasticsearch index
At the beginning, a new temporary index `posts_tmp` is created. The new data is read into this index. After all new data has been read in, the index `posts` is deleted and reinitialised. After that the index is created again, where the `geo_location` is set to the type `geo_point`. This value must be valid or `null`. Then the index `posts_tmp` is reindexed to the index `posts`.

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

## Backup Strategy
At the end of the enhancement process, a backup of the enhanced data for the scraping process is created in `data_management\backups` under the current date.
The oldest backups are deleted, if the number of backups exceeds the limit set in `DataManager.py`.

## Composing upload data for Elasticsearch
For the composition of the upload, only data from `data_management\backups` is eligible. The data in the most recent backup as well as the number of older backups set in `DataManager.py` will be considered for upload.
This limit of how many older backups should be considered applies to the following description, whenever older backups are mentioned.

At first, the most recent upload data is considered for upload, but will be checked against the data present in older backups according to the values set in `DataManager.py`. If a file in the most recent backup has less than a certain percentage of posts of the files from an older backup,
the file from the older backup is instead chosen for upload. The difference in posts at which the data of an older backup should be uploaded can be set in `DataManager.py`.
If an older backup contains a file that is not present in the most recent data, it is added to the upload data.

The data that got selected for the upload is saved in `data_management\upload` and can be read from there by the process for the upload to Elasticsearch.
A logfile with the timestamp of the creation of the upload data composition can be found under `logs\upload_data_origin.log`.
In addition to the time of the creation, it also lists which backup each file is chosen from.