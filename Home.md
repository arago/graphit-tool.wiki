# Install via PIP

To install the `graphit` python module via `pip`, run:

```bash
pip install git+https://github.com/arago/graphit-tool@library
```

IMPORTANT: The "library" branch of graphit-tool requires Python-3.4 or newer!

# API Documentation

## [Session, Authentication and low–level graph operations](https://github.com/arago/graphit-tool/wiki/Session,-Authentication-and-low–level-graph-operations)

How to get authenticated and perform general REST operations.

- [`class graphit.GraphitAppAuth`](https://github.com/arago/graphit-tool/wiki/Session,-Authentication-and-low–level-graph-operations#class-graphitgraphitappauth)
- [`class graphit.WSO2AuthClientCredentials`](https://github.com/arago/graphit-tool/wiki/Session,-Authentication-and-low–level-graph-operations#class-graphitwso2authclientcredentials) (deprecated)
- [`class graphit.WSO2AuthUserCredentials`](https://github.com/arago/graphit-tool/wiki/Session,-Authentication-and-low–level-graph-operations#class-graphitwso2authusercredentials) (deprecated)
- [`class graphit.GraphitSession`](https://github.com/arago/graphit-tool/wiki/Session,-Authentication-and-low–level-graph-operations#class-graphitgraphitsession)

## [Node API](https://github.com/arago/graphit-tool/wiki/Node-API)

Working with Graph Nodes (Vertices), Attachments and Timeseries.

- [`class graphit.GraphitNode`](https://github.com/arago/graphit-tool/wiki/Node-API#class-graphitgraphitnode)
- [`class graphit.Attachment`](https://github.com/arago/graphit-tool/wiki/Node-API#class-graphitattachment)
- [`class graphit.Timeseries`](https://github.com/arago/graphit-tool/wiki/Node-API#class-graphittimeseries)

<!---
## [Engine API](https://github.com/arago/graphit-tool/wiki/Engine-API)

Working with Knowledge Items and Automation Issues.

- [`class graphit.KnowledgeItem`](https://github.com/arago/graphit-tool/wiki/Engine-API#class-graphitknowledgeitem)
- [`class graphit.AutomationIssue`](https://github.com/arago/graphit-tool/wiki/Engine-API#class-graphitautomationissue)
--->

## [Query API](https://github.com/arago/graphit-tool/wiki/Query-API)

Querying the Graph.

- [`class graphit.EESQuery`](https://github.com/arago/graphit-tool/wiki/Query-API#class-graphiteesquery)
- [`class graphit.GremlinQuery`](https://github.com/arago/graphit-tool/wiki/Query-API#class-graphitgremlinquery)
- [`class graphit.VerbQuery`](https://github.com/arago/graphit-tool/wiki/Query-API#class-graphitverbquery)
- [`class graphit.IDQuery`](https://github.com/arago/graphit-tool/wiki/Query-API#class-graphitidquery)

## [Exceptions](https://github.com/arago/graphit-tool/wiki/Exceptions)

Exceptions that can be raised.

- [`class graphit.GraphitError`](https://github.com/arago/graphit-tool/wiki/Exceptions#graphiterrorsession-status_code-message)
- [`class graphit.WSO2Error`](https://github.com/arago/graphit-tool/wiki/Exceptions#wso2error)

## Examples
- [Create a Session](https://github.com/arago/graphit-tool/wiki/Session,-Authentication-and-low–level-graph-operations#create-a-session)
- [Create and update a vertex](https://github.com/arago/graphit-tool/wiki/Session,-Authentication-and-low–level-graph-operations#create-and-update-a-vertex-of-type-ogitbusinessprocessdatastore)
- [Get a vertex from the graph](https://github.com/arago/graphit-tool/wiki/Session,-Authentication-and-low–level-graph-operations#get-a-vertex-from-the-graph)
- [Run an ElasticSearch query and connect all results to the DataStore](https://github.com/arago/graphit-tool/wiki/Session,-Authentication-and-low–level-graph-operations#run-an-elasticsearch-query-and-connect-all-results-to-the-datastore)