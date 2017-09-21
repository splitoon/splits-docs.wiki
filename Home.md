Welcome to the splits-docs wiki!

Some of the key components will be introduced here.

## [db]
The db package represents any form of persistence. To store app data, we use the most popular graph database `neo4j`. Due to the nature of forming subgraphs in itself, it made sense to use a graph database over a sql one. A schema is defined in `db.models.schemas`. The schema is used to generate boiler code, including a query builder, mutator builder, and deleter builder. For the code in go to interact with neo4j, we use a golang bolt protocol. 

For user sessions, we use a JWT approach. This is plugged into the middleware at an early stage. Tokens are persisted into redis, and other session data will be stored there.

## [auth]
Authentication logic is performed here. An FBID is passed in to authenticate for the first time, and then access tokens are stored afterwards. Like previously stated, this middleware is at an early stage of a request.

Another key concept is `context viewers`. `vc`s represent the context of the user who made the request, which include `loggedout`, `accesstoken`, `sudo`, and `omni`. These context viewers are passed into the context of the gin request, so that authorization can be performed with them. 

## [logic]
The logic layer is built on top of the db layer. All external api's should be built on top of this logic layer. This portion of code is in charge of performing actions like creating a new user, adding a user to a group, changing the transaction amount, etc.

## [api.fb]
These are webhooks related to setting up facebook webhooks. 

## [api.graphql]
Adds a graphql endpoint. This should be built on top of the logic layer.