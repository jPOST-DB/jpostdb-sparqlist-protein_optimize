# UniProt ID, Peptide seq. list

# parameters

* `taxonomy_id`
  * example: 1423

# Endpoint

https://db-dev.jpostdb.org/proxy/sparql

# `sparql`
```sparql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX jpost: <http://rdf.jpostdb.org/ontology/jpost.owl#>
PREFIX tax: <http://identifiers.org/taxonomy/>
PREFIX : <http://rdf.jpostdb.org/entry/>

SELECT DISTINCT ?uniprot ?pep_seq
WHERE {
  [] ^jpost:hasPeptide/jpost:hasProfile/jpost:hasSample/jpost:species tax:{{taxonomy_id}} ;
  jpost:hasSequence/rdf:value ?pep_seq ;
  ^jpost:hasPeptide/^jpost:hasPeptideEvidence/rdfs:label ?uniprot .
}
ORDER BY ?uniprot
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