# Development of the crawler
The crawlers must be placed in the directory `etl/data_extraction/scrapers/de`. Each crawler consists of at least two functions: `def parse(self, response, url)` and `def add_urls(self)`

In the function `add_urls` all links to the subpages of the posts are collected. 
The function `parse` analyses all web pages of posts and assigns the contents to the [data structure](https://github.com/hochschule-darmstadt/einander-helfen/wiki/System-Architecture#data-model). To extract the data we use [Beautiful Soup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/).

For further inspiration, you can look at the already implemented crawlers in [`etl/data_extraction/scrapers/de`](https://github.com/hochschule-darmstadt/einander-helfen/tree/master/etl/data_extraction/scrapers/de).

The following example can be used as a template:
```python
import math
import re

from data_extraction.scraper import Scraper


class TemplateScraper(Scraper):
    """Scrapes the website <domain>.""" #TODO: Set website domain

    base_url = '' #TODO: Set base URL
    debug = True

    def parse(self, response, url):
        """Handles the soupified response of a detail page in the predefined way and returns it"""
        self.logger.debug('parse()')

        parsed_object = {
            'title': None,
            'categories': [],
            'location': None,
            'task': None,
            'target_group': None,
            'prerequisites': None,
            'language_skills': None,
            'timing': None,
            'effort': None,
            'opportunities': None,
            'organization': None,
            'contact': None,
            'link': url or None,
            'source': None, #TODO: Set website domain
            'geo_location': None,
        }

        parsed_object['post_struct'] = {
            'title': parsed_object['title'],
            'categories': parsed_object['categories'],
            'location': {
                'country': None,
                'zipcode': None,
                'city': None,
                'street': None,
            },
            'task': None,
            'target_group': None,
            'prerequisites': parsed_object['prerequisites'],
            'language_skills': parsed_object['language_skills'],
            'timing': parsed_object['timing'],
            'effort': None,
            'opportunities': None,
            'organization': {
                'name': parsed_object['organization'],
                'zipcode': None,
                'city': None,
                'street': None,
                'phone': None,
                'email': None,
            },
            'contact': None,
            'link': parsed_object['link'],
            'source': parsed_object['source'],
            'geo_location': parsed_object['geo_location'],
        }

        return parsed_object

    def add_urls(self):
        """Adds all URLs of detail pages, found on the search pages, for the crawl function to scrape"""
        self.logger.debug('add_urls()')

        import time

        index = 1
        index_max = None

        search_page_url = f'{self.base_url}' #TODO: Setup init path
        next_page_url = search_page_url

        while next_page_url:

            response = self.soupify(next_page_url)

            # Get tags of individual results
            detail_a_tags = [] #TODO: Select list of 'a'-tags of all posts

            # Get maximum number of pages
            if index_max is None:
                index_max = None #TODO: Select maximal page count

            self.logger.debug(f'Fetched {len(detail_a_tags)} URLs from {next_page_url} [{index}/{index_max}]')
            self.update_fetching_progress(index, index_max)

            # Iterate links and add, if not already found
            for link_tag in detail_a_tags:
                current_link = self.base_url + link_tag['href']
                if current_link in self.urls:
                    self.logger.debug(f'func: add_urls, page_index: {index},'
                                      f' search_page: {search_page_url}, '
                                      f'duplicate_index: {current_link}, '
                                      f'duplicate_index: {self.urls.index(current_link)}')

                else:
                    self.urls.append(current_link)

            # Get next result page
            if index < index_max:
                index += 1
                next_page_url = f'{self.base_url}/Stellenangebot_page={index}' #TODO: Build pagination URL 
            else:
                next_page_url = None

            time.sleep(self.delay)
```


# Customise the enhancement process
After you have developed the crawler, you have to add an enhancement method for the crawler.
This function must be added in the following file:`etl/data_enhancement/enhancement_contexts/enhance_data_de.py`

```python
def _enhance_bundesfreiwilligendienst(self):
    """ domain specific enhancement for bundesfreiwilligendienst """
    self.logger.debug('_enhance_bundesfreiwilligendienst()')

    """ When the crawler adds categories/tags to the posts, the following method must be added """
    e_tags.run(self._data, self._domain_name)
```
The example shows the function of the bundesfreiwilligendienst. The function should always be named according to the following pattern: `_enhance_<name_of_the_crawler>`.

In addition to the function, the function must be added to the `_function_map` in the constructor. See example:
```python
def function_map():
    return {
        ...
        'bundesfreiwilligendienst': self._enhance_bundesfreiwilligendienst,
        ...
    }
```

# Adding the crawler in the frontend
Each crawler is listed on the about page and must be specified in the file `app/src/views/About.vue`.

The example shows how the crawler for the Bundesfreiwilligendienst was added.
```html
<li>
    <a
      href="https://www.bundesfreiwilligendienst.de"
      target="_blank"
      rel="noopener"
    >
        www.bundesfreiwilligendienst.de
    </a>
</li>
```

# Manually running the crawler

_To run the ETL process you need to have [python3 and pip3](https://www.python.org/downloads/) installed._

Clone this repository via git and install the dependencies:

```
$ git clone https://github.com/hochschule-darmstadt/einander-helfen.git
$ cd <einander-helfen>/etl
$ pip install -r requirements.txt
```

You then can run the ETL process by calling the `run_etl.sh` script which is located in the scripts directory. This assumes you have an ElasticSearch instance running at 127.0.0.1:9200.
To run the ETL process on the staging/production server, the shell command `screen` can be used. The `screen` command allows shell scripts to run in the background.

```
$ cd <einander-helfen>/etl/scripts
$ screen
$ ./run_etl.sh
```

Press Ctrl-A then Ctrl-D. This will detach your screen session but leave your processes running. You can now log out of the remote box. If you want to come back later, log on again and type screen -r This will resume your screen session, and you can see the output of your process. [(source)](https://arnab-k.medium.com/how-to-keep-processes-running-after-ending-ssh-session-c836010b26a3)

# Testing the crawler

You can execute the execute the tests which are located in the `test` directory with the following command.

```
$ cd <einander-helfen>/etl
$ python3 -m unittest
```

For more information [README from ETL](https://github.com/hochschule-darmstadt/einander-helfen/tree/staging/etl) can be read.