# Dataset ID, Peptide seq., UniScore list

# parameters

* `dataset_id`
  * example: DS1613_1

# Endpoint

https://db-dev.jpostdb.org/proxy/sparql

# `sparql`
```sparql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX jpost: <http://rdf.jpostdb.org/ontology/jpost.owl#>
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX : <http://rdf.jpostdb.org/entry/>

SELECT DISTINCT ?dataset_id ?pep_seq (MAX (?score) AS ?max_score)
 WHERE { 
    :{{dataset_id}} jpost:hasPeptide [ 
    jpost:hasSequence/rdf:value ?pep_seq ;
    sio:SIO_000216 [
      a jpost:UniScore ;
      sio:SIO_000300 ?score
    ] ] ;
           dct:identifier ?dataset_id .
}
ORDER BY ?pep_seq
```

# `return`
```javascript
({sparql}) => {
  const vars = sparql.head.vars;
  return sparql.results.bindings.map(d => {
    let obj = {};
    for (let v of vars) {
      if (d[v]?.value) obj[v] = d[v].value;
    }
    return obj;
  });
}
```