## Welcome to the covid19 wiki!

## Architecture

![Data Flow Process Diagram](images/df.png)

## Data Representations

### Datawarehouse (Pentaho)

* TBD - being built in a singularity container named pentaho.sif using pentaho.def

### Knowledge Graph (Neo4J)

* Running as a singularity instance based upon neo4j.def
* To build: `covid19/graphdb/build_neo4j.sh`
* To start: `covid19/graphdb/start_neo4j.sh`
* To find the IP of the running instance run `singularity instance list`, let's assume its 10.0.0.1
* After starting, to connect you need to tunnel to 10.0.0.1:7474 and 10.0.0.1:7687 from your laptop through the project server and then open a browser on your PC to localhost:7474. User name and password can be obtained from Tomer Sagi. 

## Data Sources

* metadata.tsv file (from SSI) - [schema](ssi_metadata_schema)
* global_metadata.tsv file (from nextstrain.org) - [global schema](nextstrain_schema)
* COVID-19 Knowledge Graph Hub - [their wiki](https://github.com/Knowledge-Graph-Hub/kg-covid-19/wiki)
* Municipality level statistics - [Social og Indenrigsministeriet](http://www.noegletal.dk/ntStart.html)
* List of Ghettos [Transport og bolig ministeriet](https://www.trm.dk/media/4359/ghettolisten-2019-007.pdf)

## Data Cleansing

* List of error detection and cleansing operations is [here](data_cleansing)


