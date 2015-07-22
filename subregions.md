# Analysis at subregional level

Currently country groupings are defined in `./run.R` script. Each of the region:

- RAP
- REU
- RAF
- RNE
- GLO

 consists of subregions, meaning that we have two level hierarchy here. In the data.frame `region_key` membership in the regions is defined for each country in following manner:

| FAOST_CODE | RAF | RAF_Northern_Africa | RAF_Western_Africa |
| --- | --- | --- | --- |
| 123 | TRUE | TRUE | FALSE |
| 23 | TRUE | FALSE | TRUE |
| 3 | TRUE | TRUE | FALSE |