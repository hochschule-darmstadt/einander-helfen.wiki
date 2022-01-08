# Installation Guide

## Frontend

_For development and building you need to have [nodejs and yarn](https://nodejs.org/en/) installed on your machine._

Clone this repository via git and install the dependencies:

```
$ git clone https://github.com/hochschule-darmstadt/einander-helfen.git
$ cd <einander-helfen>/app
$ yarn install
```

Afterwards you can run the local development server via yarn serve command. The page will be available under `http://localhost:8080/`

```
$ yarn serve
```

To run a build for productive use:
```
$ yarn run build:production
```

To run a build for staging/development use:
```
$ yarn run build:staging
```

All emitted assets are then to be found in the `/app/dist` directory.



The cities, their postcodes and their sizes may change over time.
The `csv` file can be updated with a python script.
This will overwrite the file `<einander-helfen>/app/src/resources/locations/plz_ort_state_lat_lon_rank.csv`.

```
$ cd <einander-helfen>/app/src/resources/locations
$ python3 latloncitysize_enrichment.py
```

## Backend / Deployment

### Hosting
* The two servers hosting each environment are hosted on [Hetzner Cloud](https://console.hetzner.cloud/).
* The following domains for this project are registered on [Strato](https://www.strato.de/):
  * [einander-helfen.org](http://einander-helfen.org)
  * [einander-helfen.com](http://einander-helfen.com)
  * [ehrenamt.me](http://ehrenamt.me)
  * [freiwilligenarbeit.me](http://freiwilligenarbeit.me)
  * [freiwilligendienst.me](http://freiwilligendienst.me)
  * [mein-ehrenamt.me](http://mein-ehrenamt.me)
  * [mein-freiwilligendienst.me](http://mein-freiwilligendienst.me)
  * [meine-freiwilligenarbeit.me](http://meine-freiwilligenarbeit.me)
  * [helpfulness.de](http://helpfulness.de)
  * [helpfulness.net](http://helpfulness.net)

### System Requirements

#### Environment Variables

The following environment variables must be set on the host to run the system:

* **ROOT_DIR**: The root path of the [ETL](https://github.com/hochschule-darmstadt/einander-helfen/wiki/System-Architecture---Backend#etl-extracttransformload) folder  
  (e.g. `/home/einander-helfen/etl`)

These variables are set on startup via the `/etc/profile.d/einander_helfen.sh` script.

#### Github Actions Deployment
On the production and staging server the deployment of the frontend is done using Github Actions. The upload to the server is done using rsync (via the “deployment” user). The Github Actions config can be found in the repository (split into [staging](https://github.com/hochschule-darmstadt/einander-helfen/blob/staging/.github/workflows/deployStaging.yml) and [production](https://github.com/hochschule-darmstadt/einander-helfen/blob/staging/.github/workflows/deployProduction.yml)).
For local development [see above](https://github.com/hochschule-darmstadt/einander-helfen/wiki/System-Architecture---Backend).


#### Cronjobs
cron is used for regularly occurring tasks. At the moment, the following two cronjobs are active:

* **Scraper Initialization** (every day, ran by the "etl" user)  
  Runs the daily scraping process for acquiring the information presented in the frontend.
* **Certbot Renewal** (ever 12h, ran by the "root" user)  
  Checks the LetsEncrypt certificates and renews them if necessary.

There is no need for extra installation since cron is pre-installed in Ubuntu distributions.

#### Python3 / Pip3
python3 is used for the backend [ETL process](https://github.com/hochschule-darmstadt/einander-helfen/wiki/System-Architecture---Backend).  
If python3 is not installed by default on your system you can use [this guide](https://docs.python-guide.org/starting/install3/linux/).  
For the pip installation you can use [this guide](https://linuxize.com/post/how-to-install-pip-on-ubuntu-18.04/).

### Deployed Services

#### ElasticSearch
**Location:** `/etc/elasticsearch`

ElasticSearch is used as the main data storage and query system.  
It may either be installed directly on the hosts (see [this guide](https://linuxize.com/post/how-to-install-elasticsearch-on-ubuntu-20-04/)) or deployed via docker (see [docker-compose file](https://github.com/hochschule-darmstadt/einander-helfen/blob/staging/etl/docker-compose.yml)).  
At the moment, the docker deployment is only used for local development, while the servers (staging/production) use a “native” installation as a system service.  
The service is not exposing any public ports, it is served via the `/api/_search` and `/api/_docs` endpoints of the nginx.

#### Matomo
**Location:** `/home/matomo`

Matomo is used as the analytics backend for the portal.  
It is deployed using docker and being served via the `/api/analytics` endpoint of the nginx.

* **Admin Backend** (Staging): https://staging.einander-helfen.org/api/analytics
* **Admin Backend** (Production): https://einander-helfen.org/api/analytics

#### nginx
**Location:** `/etc/nginx`
Nginx is used as the reverse proxy which serves all of the backend services to the public.  
It also takes care of serving/redirecting to HTTPS (in combination with the LetsEncrypt Certbot).  
It currently exposes the following endpoints:

* **Root/Frontend Endpoints** (Path: `/`)  
  Serves the frontend and all its assets.
* **ElasticSearch Endpoints** (Path: `/api/_search`, `/api/_doc`)  
  Serves the ElasticSearch query endpoints for the "posts" index.
* **Matomo Endpoint** (Path: `/api/analytics`)  
  Serves the Matomo analytics service


