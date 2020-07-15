Installation Guide
==================


# Frontend

_For development and building you need to have [nodejs and npm](https://nodejs.org/en/) installed on your machine._

Clone this repository via git and install the dependencies:

```
git clone https://github.com/hochschule-darmstadt/einander-helfen.git
cd einander-helfen/app
npm i
```

Afterwards you can run the local development server via `npm run serve`. The page will be available under `http://localhost:8080/`

To run a build for productive use run `npm run build`.
All emitted assets are then to be found in the `/app/dist` directory



# ETL Process

_To run the ETL process you need to have [python3 and pip3](https://www.python.org/downloads/) installed._

Clone this repository via git and install the dependencies:

```
git clone https://github.com/hochschule-darmstadt/einander-helfen.git
cd einander-helfen/scripts
pip install -r src/requirements.txt
```

You then can run the ETL-Batch by calling `python src/main.py`

This assumes you have an ElasticSearch instance running at 127.0.0.1:9200

For more information [README from ETL](https://github.com/hochschule-darmstadt/einander-helfen/tree/staging/etl) can be read.
