## Welcome to the covid19 wiki!

## Data Representations

### Datawarehouse (Pentaho)

* TBD - being built in a singularity container named pentaho.sif using pentaho.def

### Knowledge Graph (Neo4J)

* TBD - under construction based upon neo4j.def
* To build: `singularity build neo4j.def neo4j.sif`
* To start: `covid19/graphdb$/start_neo4j.sh`
* After starting, to connect you need to tunnel to 

## Data Sources

* metadata.tsv file (from SSI) - [schema](ssi_metadata_schema)
* COVID-19 Knowledge Graph Hub - [their wiki](https://github.com/Knowledge-Graph-Hub/kg-covid-19/wiki)


