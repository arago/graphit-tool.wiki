## `class graphit.GraphitNode`

### Public API

#### `__init__(session, data)`

Creates a new `GraphitNode` object from `data`.

##### Parameters:
- **session:** An instance of `graphit.GraphitSession`
- **data:** A `dict` (or `dict`-like) object with the node's attributes as key–value–pairs.
  Needs to contain at least `ogit/_type`!

##### Exceptions:
- [`graphit.GraphitError`](https://github.com/arago/graphit-tool/wiki/Exceptions#graphiterrorsession-status-error-message)

#### `from_graph(session, ogit_id)`

Loads the vertex with the respective `ogit/_id` from the HIRO Graph and creates a new `GraphitNode` object with that data.

#### `create(owner=None)`

#### `connect(ogit_type, other_node)`

#### `update()`

#### `pull()`

#### `push(replace=True, owner=None)`

#### `delete()`

#### `get_attr(attr)`

#### `set_attr(attr, value)`

#### `del_attr(attr)`

#### `json(pretty_print=False)`