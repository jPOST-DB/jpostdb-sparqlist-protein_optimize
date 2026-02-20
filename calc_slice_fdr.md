# [Develop] Calculate slice approximate FDR from PEP

## Description

* datasets と threshs は同順
* DS1612_1 .. DS1616_1 までの PEP を試しにRDF化

## Parameters

* `datasets`
  * default: DS1612_1,DS1613_1,DS1614_1,DS1615_1,DS1616_1
* `threshs`
  * default: 18,20,20,18,19

## `code`
```javascript
({datasets, threshs}) => {
  const dataset = datasets.replace(/[,\s]+/, ",").split(",");
  const thresh = threshs.replace(/[,\s]+/, ",").split(",");
  let filter = [];
  let obj = {};
  for (let i = 0; i < dataset.length; i++) {
    filter.push("(?dataset = :" + dataset[i] + " && ?score >= " + thresh[i] + ")\n");
    obj[dataset[i]] = parseInt(thresh[i]);
  }
  return {
    dataset: ":" + dataset.join(" :"),
    filter: filter.join(" || "),
    thresh: obj
  }
}
```

## Endpoint
https://db-dev.jpostdb.org/proxy/sparql

## `peptide_union`
```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX jpo: <http://rdf.jpostdb.org/ontology/jpost.owl#>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX faldo: <http://biohackathon.org/resource/faldo#>
PREFIX : <http://rdf.jpostdb.org/entry/>
SELECT (COUNT (DISTINCT (CONCAT(?seq, ?mods, ?poss))) AS ?count)
WHERE {
  {
    SELECT DISTINCT ?dataset ?peptide ?seq (GROUP_CONCAT (?mod ; separator = ",") AS ?mods) (GROUP_CONCAT (?pos ; separator = ",") AS ?poss)
    WHERE {
      {
        SELECT DISTINCT ?peptide ?dataset ?mod ?pos
        WHERE {
          VALUES ?dataset { {{code.dataset}} }
          ?dataset jpo:hasPeptide ?peptide .
          ?peptide jpo:hasPsm ?psm .
          OPTIONAL {
            ?psm jpo:hasModification [
              a ?mod_type ;
              faldo:location/faldo:position ?pos
            ] .
            ?mod_type rdfs:label ?mod .
            FILTER (REGEX (STR (?mod_type), "unimod"))
          }
        }
      }
      ?peptide dct:identifier ?pep ;
               jpo:hasSequence [ 
                 a obo:MS_1001344 ;
                 rdf:value ?seq
               ] .
    }
    ORDER BY ?pep ?position
  }
  ?peptide sio:SIO_000216 [
    a jpo:UniScore ;
    sio:SIO_000300 ?score 
  ] .
  FILTER ({{code.filter}})
}
```

## `pep`
```sparql
PREFIX jpo: <http://rdf.jpostdb.org/ontology/jpost.owl#>
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX : <http://rdf.jpostdb.org/entry/>
SELECT ?id ?score ?normal_hit_count ?decoy_hit_count
WHERE {
  VALUES ?dataset { {{code.dataset}} }
  ?dataset dct:identifier ?id ;
    jpo:hasPEP [ 
    sio:SIO_000216 [
      a jpo:UniScore ;
      sio:SIO_000300 ?score 
    ] ;
    sio:SIO_000216 [
      a jpo:NormalHitCount ;
      sio:SIO_000300 ?normal_hit_count 
    ] ;
    sio:SIO_000216 [
      a jpo:DecoyHitCount ;
      sio:SIO_000300 ?decoy_hit_count 
    ] 
  ] .
}
ORDER BY ?id ?score
```

## `return`
```javascript
({code, peptide_union, pep}) => {
  const uniopn = parseInt(peptide_union.results.bindings[0].count.value);
  let decoy_hit_count = 0;
  for (const d of pep.results.bindings) {
    if (code.thresh[d.id.value] <= parseInt(d.score.value)) {
      decoy_hit_count += parseInt(d.decoy_hit_count.value);
    }
  }
  return {fdr: decoy_hit_count / uniopn * 100};
}
```
