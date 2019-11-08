The query i used is still in development but for now i have this.

Version 1.0:
```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT  ?materialLabel (COUNT(?materialBroad3) AS ?countMaterialLabel) 
WHERE {
  ?cho dct:medium ?medium .
  ?medium skos:broader ?materialBroad .
  ?materialBroad skos:broader ?materialBroad2 .
  ?materialBroad2 skos:broader ?materialBroad3 .
  ?materialBroad3 skos:prefLabel ?materialLabel .
  #FILTER(REGEX (?materialLabel, "Materiaal en techniek")) . 
}ORDER BY DESC(?countMaterialLabel)
LIMIT 10000
```
As i needed to search the thesaurus i had to make a variable called medium. I wanted to select all the most used materials in the highest level first. So that requires a couple broader searches. Next i needed to count all the different or the same materials. that's why i used the:
```sparql
(COUNT(?materialBroad3) AS ?countMaterialLabel)
```

The data it collects is :
```json
data: {
    "materialLabel": string,
    "materialLabel2": string,
    "materialLabel3": string,
    "materialLabel4": string,
}
```