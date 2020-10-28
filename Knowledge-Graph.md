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
