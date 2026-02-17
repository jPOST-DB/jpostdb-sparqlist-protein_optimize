# Score threshold for Slice FDR control (dummy)

* ダミーコード
* 実際には PEP を使って計算する

# Parameters

* `dataset_ids`
  * example: DS1631_1 DS1631_2 DS1631_3
  
# `dummy`
```javascript
({dataset_ids}) => {
  const zero = true; // まだ足切りしない
  return dataset_ids.split(" ").map(d => {
    let [ds, n] = d.split("_");
    let s = (parseInt(ds.replace("DS", "")) + parseInt(n)) % 10;
    s += 10;
    if (s <= 15) s += 10;
    if (zero) s = 0;
    return {dataset_id: d, score_threshold: s};
  });
}
```