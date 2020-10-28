## Related

### Relevant sources
- [French paper](https://github.com/frmichel/sparql-micro-service/tree/master/services/opencovid19fr/dailyCases_sd) - uses schmea.org schema for regional case statistics
- [Italian paper](https://github.com/opendatasicilia/covid19-semantic-web) An OLAP perspective schema and graph for the Italian data - case statistics again

### Not relevant
- [covid-graph](https://covidgraph.org/#aims) is a neo4j backed project that integrates case statistics from the john hopkins repo with paper data and biomedical ontology data. But the case statistics are not connected to the genomics data. 

### To be checked:
- https://twitter.com/MLuczak/status/1300325930842243075
- https://twitter.com/K_G_Andersen/status/1276255158733660160
- https://kgmag.artika.biz/?m=1#gsc.tab=0&gsc.q=coronavirus
- https://www.biorxiv.org/content/10.1101/2020.04.05.026336v2
- https://devpost.com/software/covid-19-kg
- https://blogs.tib.eu/wp/tib/2020/05/06/how-do-knowledge-graphs-contribute-to-understanding-covid-19-related-treatments/

## Schema
*  From the [French paper](https://github.com/frmichel/sparql-micro-service/tree/master/services/opencovid19fr/dailyCases_sd): regional case statistics
* TBD - something with genomics

## Conversion to RDF

- Have a look at https://github.com/frmichel/sparql-micro-service
- Example prefix: us:http://covid19.aau.dk/schema/anouncement
- Example rdf rows: 
```
us:LL-123 schema:datePosted '24/10/2020' .
us:LL-123 schema:diseaseSpreadStatistics us:LL-123/d .
us:LL-123/d a schema:Observation
us:LL-123/d rdfs:label "numberOfDeaths" .
us:LL-123/d schema:measuredValue 15 .

```

## Data Publication

TBD public SPARQL endpoint

## Academic Publication

TBD venue - short communications of some sort

### Content:
 - Description of Data collection procedure
 - Description of RDF schema + example
 - Links to code that converts the data from SSI format to RDF
 - Link to endpoint
