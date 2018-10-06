# Helm Charts for msa-demo-app

This application is built from 4 different microservices, some of them can "live" separate life, some needs partner(s).

## Some architecture

**msa-demo-app** ecosystem:
* _**redis**_ as a backend DB
* _**msa-api**_ as a frontend for redis, provides some API...
* _**msa-ping**_
* _**msa-poller*_

**msa-api** requiers redis to live.
Both **msa-ping** and **msa-poller** requiers msa-api to live.

## Charts




