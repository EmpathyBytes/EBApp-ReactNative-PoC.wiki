GraphQL is a query language that allows users to query specific fields of an object that (in this project) is used for querying remote endpoints. This is advantageous over REST (REpresentational State Transfer) APIs since GraphQL only returns the information that the user requests in the query.

### Making a request
GraphQL queries are made by sending a POST request to a GraphQL endpoint with a query string attached to the body. Please visit [GraphQL's Learn Page](https://graphql.org/learn/) to learn how to compose a query. 

In this application, a method is provided to send GraphQL queries that returns JSON data. It is in ./src/Utils.js.