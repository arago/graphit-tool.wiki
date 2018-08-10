## `class graphit.EESQuery`

Create complex ElasticSearch queries.

### Public API

#### `__init__(*clauses, operation='AND')`

##### Parameters:
- **`*clauses:`** Arbitrary number of query clauses, either a `str` containing a valid ElasticSearch query string or another instance of `EESQuery`.
- **operation:** The logical operation by that the clauses should be linked, one of `"AND"` (default), `"OR"` or `"NOT"` (in case of multiple clause, `"NOT"` will be translated to `NOT ( clause1 OR clause2 OR ...)`)

#### `append(*clauses)`

Add additional clauses to an existing Query.

##### Parameters:
- **`*clauses:`** Arbitrary number of query clauses, either a `str` containing a valid ElasticSearch query string or another instance of `EESQuery`.

#### `clear()`

Remove all clauses from an existing Query.

#### `__str__()`

Render the `EESQuery` object, returns the final query string as `str`, so it can be passed to the `query` method of a `GraphitSession`



## `class graphit.GremlinQuery`

Create Gremlin queries. Returns a `graphit.GremlinQuery` instance that can be passed to `graphit.GraphitSession.query()`.

### Public API

#### `__init__(root, query=None)`

##### Parameters:
- **`root`:** Starting point of the graph traversal, a `str` containing a valid `ogit/_id`.
- **`query`:** A `str` containing a valid Gremlin query string.

## `class graphit.VerbQuery`

Create a simple "verb" query that returns the nodes that are connected to a certain node by a specific verb. Returns a `graphit.VerbQuery` instance that can be passed to `graphit.GraphitSession.query()`.

### Public API

#### `__init__(root, verb, ogit_types=None, direction='both')`

##### Parameters:
- **`root`:** Starting point of the query, a `str` containing a valid `ogit/_id`.
- **`verb`:** A `str`containing a valid `ogit/_type` for verbs/edges.
- **`ogit_types`:** A `list` (or other iterable) of `str` containing a valid `ogit/_type` for nodes/vertices. Limits the result set to nodes of these types.
- **`direction`:** One of `"in"`, `"out"` or `"both"` (default), return only nodes that are connected by incoming or outgoing edges or return all connected nodes, respectively.

## `class graphit.IDQuery`

tbd

## Examples

### Build and execute an ElasticSearch query

```python
q1 = graphit.EESQuery(
  'ogit/_type:"ogit/BusinessProcess/DataObject"',
  'ogit/_owner:"arago.de"'
)
print(q1)
```
> `( ogit\/_type:"ogit\/BusinessProcess\/DataObject" AND ogit\/_owner:"arago.de" )`

```python
q1.append('ogit/_modified-on:[now-7d TO now]')
print(q1)
```
> `( ogit\/_type:"ogit\/BusinessProcess\/DataObject" AND ogit\/_owner:"arago.de" AND ogit\/_modified\-on:[now\-7d TO now] )`

```python
q2 = graphit.EESQuery('ogit/_id:"cjkmq4st02xseyd33qkutr6ut"', q1, operation='OR')
print(q2)
```
> `( ogit\/_id:"cjkmq4st02xseyd33qkutr6ut" OR ( ogit\/_type:"ogit\/BusinessProcess\/DataObject" AND ogit\/_owner:"arago.de" AND ogit\/_modified\-on:[now\-7d TO now] ) )`

```python
for item in session.query(q2):
  do_something(item)
```
