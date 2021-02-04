# Installation Guide
- [Frontend](#frontend)
- [Backend (ETL Process)](#backend-etl-process)



# Frontend

_For development and building you need to have [nodejs and npm](https://nodejs.org/en/) installed on your machine._

Clone this repository via git and install the dependencies:

```
$ git clone https://github.com/hochschule-darmstadt/einander-helfen.git
$ cd <einander-helfen>/app
$ npm i
```

Afterwards you can run the local development server via npm serve command. The page will be available under `http://localhost:8080/`

```
$ npm run serve
```

To run a build for productive use run the npm build.
All emitted assets are then to be found in the `/app/dist` directory.

```
$ npm run build
```

The cities, their postcodes and their sizes may change over time.
The `csv` file can be updated with a python script.
This will overwrite the file `<einander-helfen>/app/src/resources/locations/plz_ort_state_lat_lon_rank.csv`.

```
$ cd <einander-helfen>/app/src/resources/locations
$ python3 latloncitysize_enrichment.py
```



# Backend (ETL Process)

_To run the ETL process you need to have [python3 and pip3](https://www.python.org/downloads/) installed._

Clone this repository via git and install the dependencies:

```
$ git clone https://github.com/hochschule-darmstadt/einander-helfen.git
$ cd <einander-helfen>/etl
$ pip install -r requirements.txt
```

You then can run the ETL process by calling the `run_etl.sh` script which is located in the scripts directory. This assumes you have an ElasticSearch instance running at 127.0.0.1:9200.

```
$ cd <einander-helfen>/etl/scripts
$ ./run_etl.sh
```

You can execute the execute the tests which are located in the `test` directory with the following command.

```
$ cd <einander-helfen>/etl
$ python3 -m unittest
```

For more information [README from ETL](https://github.com/hochschule-darmstadt/einander-helfen/tree/staging/etl) can be read.
