#### `GraphitError(session, status, error, message)`

In case of a connection error or when the operation returns any of the 4xx or 5xx HTTP status codes, a `graphit.GraphitError` Exception will be raised.

It has the following properties:
- **`session`:** The `GraphitSession` where the Exception was raised.
- **`message`:** A `str` containing the error message GraphIT returned in its answer.