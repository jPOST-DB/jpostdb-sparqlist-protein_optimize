# SwissProt (reviewed UniProt) ID list

# parameters

* `taxonomy_id`
  * example: 9606

# Endpoint

https://db-dev.jpostdb.org/proxy/sparql

# `sparql`
```sparql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX jpost: <http://rdf.jpostdb.org/ontology/jpost.owl#>
PREFIX uniprot: <http://purl.uniprot.org/core/>
PREFIX tax: <http://identifiers.org/taxonomy/>
PREFIX : <http://rdf.jpostdb.org/entry/>

SELECT DISTINCT ?uniprot
WHERE {
  [] jpost:hasProfile/jpost:hasSample/jpost:species tax:{{taxonomy_id}};
     jpost:hasProtein [ rdfs:label ?uniprot ;
                         jpost:hasDatabaseSequence ?up ] .
  ?up uniprot:reviewed 1 .
}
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