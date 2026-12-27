# Consultas SPARQL

Modelos para quando houver item; hoje sem QID para consultar.

```sparql
SELECT ?item ?itemLabel WHERE {
  ?item rdfs:label "daPura AEO"@pt.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "pt,en". }
}
```






