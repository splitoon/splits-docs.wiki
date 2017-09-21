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

## Set up heroku
There is a free tier for heroku, but in order to use it for facebook, it needs https which is only provided at the heroku hobby tier ($7 a month).

1. `heroku login` to get what you need
2. `heroku create` to create a free dyno
3. `heroku addons:create graphenedb:chalk` to add a free graphene (neo4j) add-on
4. `heroku addons:create heroku-redis:hobby-dev` to add a free redis add-on
5. `heroku buildpacks:add --index 1 https://github.com/heroku/heroku-buildpack-redis.git` to add a stunnel for redis. This is needed since the default redis configuration doesn't encrypt its communication, so the stunnel is just there for some security.
6. Set some of the additional environment variables
    * `heroku config:set FB_APP_VERIFY_TOKEN=<YOUR_FB_APP_VERIFY_TOKEN>`
    * `heroku config:set FB_PAGE_ACCESS_TOKEN=<YOUR_FB_PAGE_ACCESS_TOKEN>`
    * `heroku config:set GIN_MODE=debug`
    * `heroku config:set GRAPHENEDB_MAX_CONNECTIONS=10`
7. Deploy the current branch: `git push heroku master`

At this point, everything should be set up. Try `heroku open` to check if the server is running. It should return like a `404 not found` message. If it didn't work, then it will return some kind of heroku error page.

8. If you want to run your own version on facebook, then the dyno needs to be upgrade to a hobby tier, which charges $7 a month. `heroku ps:scale hobby`

## Set up facebook
To use the heroku dyno for facebook, https must be enabled. Record the URL (get it with a `heroku open`). Follow this guide: https://developers.facebook.com/docs/messenger-platform/guides/setup. Steps will be summarized below
1. Create a facebook app
2. Add the messenger platform to the app
3. Set up the webhook, which should be https://<app_name_here>.herokuapp.com/api/fb/webhook. The only necessary webhook is the messages box. When verifying the webhook, use the challenge made up and found as the dyno environment variable.
4. Get a page access token and store it for later. That should be used for the `FB_APP_PAGE_ACCESS_TOKEN` env var in heroku and in the .env file.
5. Subscribe the app to the page.
6. Everything should be working now. Restart the dyno after changing the environment variable and theoretically everything should be set up. 

## Test on messenger
Message your page and it should echo it back to you. Now open up the chat extension on the messenger mobile app. There should be something there...