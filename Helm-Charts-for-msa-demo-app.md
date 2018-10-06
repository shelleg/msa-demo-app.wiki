# Helm Charts for msa-demo-app

This application is built from 4 different microservices, some of them can "live" separate life, some needs partner(s).

## Some architecture

**msa-demo-app** ecosystem:
* _**redis**_ as a backend DB
* _**msa-api**_ as a frontend for redis, provides some API...
* _**msa-ping**_
* _**msa-poller**_

**msa-api** requiers redis to live.
Both **msa-ping** and **msa-poller** requiers msa-api to live.

## Charts

We will prepare 4 charts:
* **msa-api** chart with dependent redis chart (we will use generic redis chart from _stable/redis_ helm charts repo)
* **msa-ping** chart - depends on _msa-api_ chart
* **msa-poller** chart - depends on _msa-api_ chart
* _**msa-demo-app**_ chart - contains both, msa-ping and msa-poller deployments (replica sets).

When all charts are ready, only _msa-demo-app_ chart will be used for deployment. It will setup all required dependencies at deployment time.



