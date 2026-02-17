# Dataset ID list

# Endpoint

https://db-dev.jpostdb.org/proxy/sparql

# `sparql`
```sparql
PREFIX jpost: <http://rdf.jpostdb.org/ontology/jpost.owl#>
PREFIX dct: <http://purl.org/dc/terms/>
SELECT DISTINCT ?dataset_id
WHERE { ?ds a jpost:Dataset ; 
            dct:identifier ?dataset_id .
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