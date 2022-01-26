# How the backend context management works

## Context selection via script
To select the context in the backend for which the ETL process should be started, a parameter can be passed to the [`run_etl.sh`](https://github.com/hochschule-darmstadt/einander-helfen/blob/staging/etl/scripts/run_etl.sh) script. With the flag `-c <context>` the context change is executed. If the parameter is not set, the backend will be executed with German context.

# Required backend customizations
To create an offshoot of einander-helfen.org, the backend needs to be extended in several places.
In this documentation, these extensions are explained using the American offshoot as an example.

## Relevant project structures
When adding a context, only the selected files or folders need to be added. The rest of the files do not need to be changed.
```shell
etl/
├── data_enhancement/
│   ├── enhancement_contexts/
│   │   ├── enhance_data_de.py
│   │   ├── enhance_data_us.py
│   │   ├── enhance_data_<context>.py <-----------[context specific enhancement directory]
│   │   └── ...
│   ├── enhancement_continents/
│   │   ├── enhancement_continents.py <-----------[context specific continent translations]
│   ├── enhancement_duplicates/
│   ├── enhancement_location/
│   ├── enhancement_tags/
│   ├── enhancement_transation/
│   ├── de-Tags-einander-helfen.csv
│   ├── us-Tags-einander-helfen.csv
│   ├── <context>-Tags-einander-helfen.csv <------[context specific tags directory]
│   ├── ...
│   └── enhance_data.py
├── data_extraction/
│   ├── scrapers/
│   │   ├── de/
│   │   ├── us/
│   │   ├── <context>/ <--------------------------[context specific crawler directory]
│   │   └── ...
│   ├── scrape_data.py
│   └── scraper.py
├── data_management/
├── reporting/
├── scripts/
├── shared/
├── upload_to_elasticsearch/
├── execute_elastic_upload.py
└── main.py
```
In the following sections, the required files will be discussed in more detail.

### Adding context specific crawlers
The most important part of the backend are the crawlers. How a crawler is developed is already described in the following documentation: [Development of the crawler](https://github.com/hochschule-darmstadt/einander-helfen/wiki/Crawler-Development-Guide#development-of-the-crawler)

The crawlers are placed in different folders (see [`/etl/data_extraction/scrapers`](https://github.com/hochschule-darmstadt/einander-helfen/tree/staging/etl/data_extraction/scrapers)) according to their associated context. For example, a folder `/etl/data_extraction/scrapers/us` has been created for the American offshoot. This contains the crawler for [volunteermatch.org](https://github.com/hochschule-darmstadt/einander-helfen/blob/staging/etl/data_extraction/scrapers/us/volunteermatch.py).

### Adding context specific enhancement
For each context, a file must be added in the enhancement process in the `/etl/data_enhancement/enhancement_contexts` folder. For the American offshoot, for example, the file [`enhance_data_us.py`](https://github.com/hochschule-darmstadt/einander-helfen/blob/staging/etl/data_enhancement/enhancement_contexts/enhance_data_us.py) was added.

This context specific enhancement file has to be created as described in the documentation [
Customise the enhancement process](https://github.com/hochschule-darmstadt/einander-helfen/wiki/Crawler-Development-Guide#customise-the-enhancement-process), it must contain a method for each crawler and a `function_map()`, for example as from the American context:

```python
def function_map():
    return {
        'volunteermatch': _enhance_volunteermatch,
    }
```

### Adding context specific continent translations
For the enhancement of the entries with continents, a translation of all continents, in the file `[enhancement_continents.py](https://github.com/hochschule-darmstadt/einander-helfen/blob/staging/etl/data_enhancement/enhancement_continents/enhancement_continents.py)`, must be added for each context.

```python
continents = {
    'de': ['Pazifik','Afrika','Australien','Asien','Europa','Nordamerika','Südamerika','Antarktis'],
    'us': ['Pacific','Africa','Australia','Asia','Europe','North America','South America','Antarctica'],
    '<context>': [...],
}
```

### Create and customize tags and their synonyms for search  
For collecting new tags or new categories, respectively, a file named `<context>-Tags-einander-helfen.csv` is needed for each context, which contains all tags and their synonyms. This file must be deposited in the folder [`/etl/data_enhancement`](https://github.com/hochschule-darmstadt/einander-helfen/tree/staging/etl/data_enhancement), see [`us-tags-help-each-other.csv`](https://github.com/hochschule-darmstadt/einander-helfen/blob/staging/etl/data_enhancement/us-Tags-einander-helfen.csv).

When the crawlers for the context have been run successfully for the first time, this file must be updated and then copied to the [`/app/src/assets/resources/tags`](https://github.com/hochschule-darmstadt/einander-helfen/tree/staging/app/src/assets/resources/tags) folder.

# Execution
- The crawling and enhancement are executed by running:
    ```bash
    # Run german context 
    python3 main.py 
    python3 main.py -c DE
    
    # Run us context 
    python3 main.py -c US
    
    # Run custom context 
    python3 main.py -c <context>
    ```
- The indexing to the post index can be executed by running:
    ```bash
    # Run german context 
    python3 execute_elastic_upload.py 
    python3 execute_elastic_upload.py -c DE
    
    # Run us context 
    python3 execute_elastic_upload.py -c US
    
    # Run custom context 
    python3 execute_elastic_upload.py -c <context>
    ```
- Both steps are automatically executed by a cron job on the live server which executes the bash script located in the scripts folder:
    ```bash
    # Run german context 
    run_etl.sh 
    run_etl.sh -c DE
    
    # Run us context 
    run_etl.sh -c US
    
    # Run custom context 
    run_etl.sh -c <context>
    ```

# Deployment
The US offshoot is currently (manually) deployed on the old production server:  
`141.100.60.78`  
[https://us.einander-helfen.org/](us.einander-helfen.org)

The ETL process is started in the US context and the frontend is build using the english I18N.