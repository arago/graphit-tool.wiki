# Authentication

## `class graphit.WSO2AuthClientCredentials`

An authentication handler for [Requests](http://docs.python-requests.org/en/master/user/authentication/#new-forms-of-authentication) that implements the *Client Credentials* [OAuth2](https://oauth.net/2/) grant type for [WSO2IS](https://wso2.com/identity-and-access-management).

### Public API

#### `__init__(baseurl=None, client=None, verify=True)`

Returns an authentication handler that can be passed to a `GraphitSession`. It will get a Token from WSO2, include it in every request as header `_TOKEN` and renew it automatically if it is about to expire.

##### Parameters:
- **baseurl:** A `str` containing the base URL of the WSO2 identity server, including port.
- **client:** A `tuple` (client\_id, client\_secret) of `str`'s containing the OAuth2 Client Credentials.
- **verify:** Whether to validate the TLS certificate of a HTTPS connection. The following values are valid:
	- A `str` containing the path to a PEM file. The remote server's certificate will be validated against that PEM.
	- `True`: Validate the certificate against the operating system's keychain.
	- `False`: Do not validate the certificate.

# Low–level graph operations

## `class graphit.GraphitSession`

A subclass of [Request's Session object](http://docs.python-requests.org/en/master/user/advanced/#session-objects), implementing all low–level HIRO Graph operations.

### Public API

#### `__init__(baseurl, auth=None, verify=True, *args, **kwargs)`

##### Parameters:
- **baseurl:** A `str` containing the base URL of the HIRO Graph, including port.
- **auth:** An authentication handler.
- **verify:** Whether to validate the TLS certificate of a HTTPS connection. The following values are valid:
	- A `str` containing the path to a PEM file. The remote server's certificate will be validated against that PEM.
	- `True`: Validate the certificate against the operating system's keychain.
	- `False`: Do not validate the certificate.
- **\*args** and **\*\*kwargs:** will be passed to the `requests.Session` superclass.

#### `request(method, resource, params=None, data=None)`

Make a HTTP request to `resource` using `method`. Returns a [requests.Response](http://docs.python-requests.org/en/master/api/#requests.Response) object.

##### Parameters:
- **`method`:** A `str` containing the HTTP method (GET, POST, PUT, DELETE etc.) to be used in the request.
- **`resource`:** A `str` containing the path to the (REST–) resource, relative to `baseurl` of the session. 
	Usually starts with a `/`.
- **`params`:** A `dict` containing additional URL parameters, see [Passing Parameters In URLs](http://docs.python-requests.org/en/master/user/quickstart/#passing-parameters-in-urls) for more information.
- **`data`:** Any JSON–serializable object, will be sent in the body of the request.

##### Exceptions:
- **`GraphitError(session, status, error, message)`:** In case of a connection error or when the operation returns any of the 4xx or 5xx HTTP status codes, a `graphit.GraphitError` Exception will be raised.

	It has the following properties:
	- **`session`:** The `GraphitSession` where the Exception was raised.
	- **`status`:** In case of a HTTP error, the `int` status code that was returned, `0` otherwise.
	- **`error`:** The original Exception, e.g. `requests.exceptions.HTTPError` or 		`requests.exceptions.ConnectionError`
	- **`message`:** A `str` containing the error message GraphIT returned in its answer, if any, `None` 
		otherwise.

> The following methods are wrappers around `request` to make the most common operations more convenient. Their accepted parameters are the same as for `request` and in case of errors they raise the same Exceptions.
> All of these methods used the `json()` method of [requests.Response](http://docs.python-requests.org/en/master/api/#requests.Response) to decode the response's body.

#### `get(resource, params=None)`
Equivalent to: `request('GET', resource, params).json()`

#### `update(resource, data, params=None)`
Equivalent to: `request('POST', resource, data, params).json()`

#### `replace(resource, data, params=None)`
Equivalent to: `request('PUT', resource, data, params).json()`

#### `delete(resource)`
Equivalent to: `request('DELETE', resource).json()`

#### `connect(ogit_type, in_id, out_id)`

#### `create(ogit_type, data)`

#### `query(query, limit=-1, offset=0, fields=None, count=False)`

## Examples

### Create a session

```python
import graphit

auth = graphit.WSO2AuthClientCredentials(
	"https://example-iam.ai-projects.co:9443",
	client = ("<CLIENT_ID>", "<CLIENT_SECRET>"),
	verify=False
)

session = graphit.GraphitSession(
	"https://example-graph.ai-projects.co:8443",
	auth=auth,
	verify=False
)
```

### Create and update a vertex of type `ogit/BusinessProcess/DataStore`

```python
data = {
	"/someAttribute": "some value"
}
store = session.create("ogit/BusinessProcess/DataStore", data=data)

new_data = {
	"/anotherAttribute": "another value"
}
session.update("/{id}".format(id=store["ogit/_id"]), data=new_data)
```

### Get a vertex from the graph:

```python
print(store["ogit/_id"])
```
> `cjkck3wm8uai9yd33iq6d5sl4`

```python
print(session.get("/cjkck3wm8uai9yd33iq6d5sl4")
```
> `{"ogit/_id": "cjkck3wm8uai9yd33iq6d5sl4", "ogit/_type": "ogit/BusinessProcess/DataStore", "ogit/_owner": "arago.de", "ogit/_created-on": "1533475059312", "ogit/_creator": "arago.de", "ogit/_creator-app": "graphit-tool", "ogit/_graphtype": "vertex", "ogit/_is-deleted": "false", "ogit/_modified-by": "arago.de", "ogit/_modified-by-app": "graphit-tool", "ogit/_modified-on": "1533475079615", "ogit/_v": "2", "ogit/_version": "2.19.0.287", "/someAttribute": "some value", "/anotherAttribute": "another value"}`

### Run an ElasticSearch query and connect all results to the `DataStore`

```python
# Create 10 vertices of type ogit/BusinessProcess/DataObject
for i in range(10):
	session.create("ogit/BusinessProcess/DataObject", data={"/Key":"<SOMETHING_UNIQUE>"})

# Perform an ElasticSearchQuery that should find (only) these 10 DataObjects and iterate
# over the results, connecting them to the DataStore with the "ogit/uses" verb
for item in session.query('+\/Key:"<SOMETHING_UNIQUE>"', query_type="vertices"):
	session.connect("ogit/uses", in_id=item["ogit/_id"], out_id=store["ogit/_id"])
```

### Preview: Prettier ElasticSearch Queries

```python
# Instead of
session.query('+ogit\/_type:"ogit\/Automation\/KnowledgeItem"', query_type="vertices")

# you can use the EESQuery class:
q = graphit.EESQuery('+ogit/_type:"ogit/Automation/KnowledgeItem"')
session.query(q)

# no need for all these backslashes
```

:heavy_exclamation_mark: Please not that the query string is not passed as a list, anymore.

```python
# Before:
EESQuery(['a querystring', 'another querystring'], operation="OR")

# New signature:
EESQuery('a querystring', 'another querystring', operation="OR")
```