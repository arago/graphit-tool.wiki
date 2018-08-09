## `class graphit.EESQuery`

Create complex ElasticSearch queries.

### Public API

#### `__init__(*clauses, operation='AND')`

##### Parameters:
- **`\*clauses:`** Arbitrary number of query clauses, either a `str` containing a valid ElasticSearch query string or another instance of `EESQuery`.
- **operation:** The logical operation by that the clauses should be linked, one of `"AND"` (default), `"OR"` or `"NOT"`.

#### `append(*clauses)`

Add additional clauses to an existing Query.

##### Parameters:
- **`\*clauses:`** Arbitrary number of query clauses, either a `str` containing a valid ElasticSearch query string or another instance of `EESQuery`.

#### `clear()`

Remove all clauses from an existing Query.

#### `__str__()`

Render the `EESQuery` object, returns the final query string as `str`, so it can be passed to the `query` method of a `GraphitSession`



## `class graphit.GremlinQuery`

tbd

## `class graphit.VerbQuery`

tbd

## `class graphit.IDQuery`

tbd