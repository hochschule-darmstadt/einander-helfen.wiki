# Developer Guide
- [Development Workflow](#development-workflow)
  * [Branch Naming Conventions](#branch-naming-conventions)
- [Tools](#tools)
- [Configure a cron job](#configure-a-cron-job)
- [Naming conventions for the backend](#naming-conventions-for-the-backend)



# Development Workflow
[openartbrowser Development Workflow](https://github.com/hochschule-darmstadt/openartbrowser/wiki/Developer-guide#development-workflow)

The staging system is available at [einander-helfen staging](https://cai-einander-helfen-staging.fbi.h-da.de/).

The live system is available at [einander-helfen.org](https://einander-helfen.org/).


## Branch Naming Conventions
[openartbrowser Branch Naming Conventions](https://github.com/hochschule-darmstadt/openartbrowser/wiki/Developer-guide#branch-naming-conventions)



# Tools
* Backend
  * Elasticsearch
  * Nginx
* Backend (Batch)
  * Python
  * NodeJS
* Frontend
  * Vue + Vuetify
  * Typescipt
* CI/CD
  * GitHub Actions



# Configure a cron job
Currently there is one task that is executed via cron. The cron job is explained in the [System Backend Architecture](https://github.com/hochschule-darmstadt/einander-helfen/wiki/Backend-(ETL)-System-Architecture#automatic-cron-job-execution). You can add or edit the cronjobs with the following command:
> sudo crontab -e -u etl

It's important that the etl user owns the python code which is pulled from the git repository. This command opens the crontab-file which looks similar to this:
```
# m h  dom mon dow   command
0 1 * * * /home/etl/einander-helfen/etl/scripts/run_etl.sh
```

As you can see you can define following columns:

minute hour day-of-month month day-of-week command

Caution the crontab times are GMT+0 while the server time depends on summer or winter time. Additional information can be found on this link [https://help.ubuntu.com/community/CronHowto](https://help.ubuntu.com/community/CronHowto). Also be aware that the crontab file needs an empty row at the bottom otherwise it may not work.

Further information:
* [crontab.guru/](crontab.guru/)



# Naming conventions for the backend
[openartbrowser Naming conventions for the backend](https://github.com/hochschule-darmstadt/openartbrowser/wiki/Developer-guide#naming-conventions-for-the-backend)

There are no additional pre-commit hooks.