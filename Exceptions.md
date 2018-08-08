#### `GraphitError(session, status, error, message)`

In case of a connection error or when the operation returns any of the 4xx or 5xx HTTP status codes, a `graphit.GraphitError` Exception will be raised.

It has the following properties:
- **`session`:** The `GraphitSession` where the Exception was raised.
- **`status`:** In case of a HTTP error, the `int` status code that was returned, `0` otherwise.
- **`error`:** The original Exception, e.g. `requests.exceptions.HTTPError` or `requests.exceptions.ConnectionError`
- **`message`:** A `str` containing the error message GraphIT returned in its answer, if any, `None` otherwise.