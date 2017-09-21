# Getting Started

## Download all the requirements
1. Make sure you have a go environment set up: https://golang.org/doc/code.html
    * For dependencies, this repo is using godep: https://github.com/tools/godep
        * `godep save` to download dependencies
2. Make a heroku account and install the CLI: https://devcenter.heroku.com/articles/heroku-cli
3. Install neo4j: https://neo4j.com/download/
    * Add and record a user and password: https://neo4j.com/docs/operations-manual/current/reference/user-management-community-edition/.
4. Install redis: https://redis.io/download

## Grab the necessary FB environment variables
Note that we will need to continue to set up facebook after this step.
1. Become a facebook developer: https://developers.facebook.com/
2. Create a new page for your local version of the app
3. Create a new app and set it up for a messenger bot using the new page: https://developers.facebook.com/docs/messenger-platform/guides/setup
4. The important ones are:
    * Make up an `FB_APP_VERIFY_TOKEN` (challenge token)
    * Record the `FB_PAGE_ACCESS_TOKEN`

## Set up the env file
Do a `git clone`. In the repo, there's a `.env_sample file` that should be used as reference for how the `.env` should look. The `.env` is read for environment variables when running `heroku local` (which is how it will be ran locally). 

1. Use the `FB_APP_VERIFY_TOKEN` and `FB_PAGE_ACCESS_TOKEN` from before
2. `DEVELOPMENT=true` is used so we don't use TLS for connecting to neo4j in dev
3. `GIN_MODE=debug` sets the level of the gin server
4. Create a user/password for neo4j if you haven't before and store them in `GRAPHENEDB_BOLT_USER` and `GRAPHENEDB_BOLT_PASSWORD`. Also the default neo4j bolt url `GRAPHENEDB_BOLT_URL=bolt://localhost:7687` probably won't be change.
5. The default redis url shouldn't change either, and will be `REDIS_URL=redis://@localhost:6379`
6. Idk what `AUTH_SECRET_KEY` is but just make up a random string for now

## Start a local dev build
1. `godep save`
2. Start neo4j
3. Start redis
4. `heroku local` should work now.

A server should be up and running (presumably with no errors), and when the server starts, it clears the neo4j database and creates a mock database. 
1. Check neo4j (`localhost:7474` in a browser) and it should be populated.
2. Verify that redis is working:
    * Using your favorite rest client, make a POST rest call to `localhost:5100/api/login` and pass in a json object like `{"username": "user1-fbid", "password": "user1-fbid"}`. There should be a json webtoken response for it. Next use the token as an authorization header (`Authorization: Bearer <JWT_TOKEN>`) and make an empty GET request to `localhost:5100/api/refresh_token`. It should return a new json webtoken response. Open up redis with the redis-cli and run `KEYS *` to list all the keys. There should be the key `user1-access-token`. 

## Generate mocks

## Test locally

## Set up heroku

## Set up fb

## Test on messenger