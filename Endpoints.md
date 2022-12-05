## /query

## /asyncquery

## /get_allowed_conflations

This is a simple GET endpoint that returns the list of known/used conflation types (e.g. "gene_protein").
```shell
curl -X 'GET' 'http://localhost:8080/get_allowed_conflations' -H 'accept: application/json'
```

## /get_normalized_nodes
```shell
curl -X 'GET' 'http://localhost:8080/get_normalized_nodes?curie=MESH%3AD014867&curie=NCIT:3AC34373' -H 'accept: application/json'
```


## /get_semantic_types

## /get_curie_prefixes

