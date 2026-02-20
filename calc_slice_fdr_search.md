# [Develop] Search threshold score list for FDR < 1%

## Description

* [calc_slice_fdr](./calc_slice_fdr) を回して、最適閾値を探る

## Parameters

* `datasets`
  * default: DS1612_1,DS1613_1,DS1614_1,DS1615_1,DS1616_1

## `code`
```javascript
({datasets}) => {
  return {
    dataset: ":" + datasets.replace(/[,\s]+/, ",").split(",").join(" :")
  }
}
```

## Endpoint
https://db-dev.jpostdb.org/proxy/sparql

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
async ({datasets, code, pep}) => {
  const dataset = datasets.replace(/[,\s]+/, ",").split(",");
  let data = {};
  for (const d of pep.results.bindings) {
    if (!data[d.id.value]) data[d.id.value] = [];
    data[d.id.value].push(
      {
        score: parseInt(d.score.value),
        pep: parseInt(d.decoy_hit_count.value) / parseInt(d.normal_hit_count.value) 
      }
    );
  }
  //console.log(data);
  
  const url = "https://db-dev.jpostdb.org/rest/api/calc_slice_fdr"; // parent SPARQLet relative path
  let options = {
    method: 'POST',
    headers: {
      'Accept': 'application/json',
      'Content-Type': 'application/x-www-form-urlencoded'
    }
  }
  let fdr = 100;
  let thresh = [];	
  while (fdr >= 1) {
    thresh = [];
    let max_pep = 0;
    let max_ds = "";
    for (const ds of dataset) {
      thresh.push(data[ds][0].score);
      if (max_pep < data[ds][0].pep) {
        max_pep = data[ds][0].pep;
        max_ds = ds;
      }
    }
	options.body = "datasets=" + dataset.join(",") + "&threshs=" + thresh.join(",")
    const res = await fetch(url, options).then(res=>res.json());
    fdr = res.fdr;
    if (fdr < 1) break;
    data[max_ds].shift();
  }
  return {fdr: fdr, thresh: thresh};
}
```

