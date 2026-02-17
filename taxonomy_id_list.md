# Taxonomy ID list

# Endpoint

https://db-dev.jpostdb.org/proxy/sparql

# `sparql`
```sparql
PREFIX jpost: <http://rdf.jpostdb.org/ontology/jpost.owl#>
SELECT DISTINCT ?taxonomy_id
WHERE {
  ?ds a jpost:Dataset ;
        jpost:hasProfile/jpost:hasSample/jpost:species ?tax . 
  BIND( STRAFTER( STR(?tax), "taxonomy/") AS ?taxonomy_id)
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
    