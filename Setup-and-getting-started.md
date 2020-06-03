## Set up a MongoDB database

* Follow the appropriate instructions [here](https://docs.mongodb.com/manual/installation/) if you want your database to be hosted on your local machine (recommended if you just want to play around with the code).
* An alternative is to set up a remote database on a service such as Atlas, in which case follow the instructions [here](https://docs.atlas.mongodb.com/getting-started/)

## Set up your Github Auth0 application

* Follow the instructions [here](https://auth0.com/docs/connections/social/github)

## Get the repository and add sensitive information needed for the application to work

* Clone the repo
* run npm install in the root and client folders to install project dependencies
* Create a .env file in the root folder with the following content (some of this information is sensitive and should not be uploaded to GitHub)
```
GITHUB_CLIENT_ID=<from your github Auth0 account>
GITHUB_CLIENT_SECRET=<from your github Auth0 account>
COOKIE_SECRET = <choose an appropriate password>
BACKEND = http://localhost:5000
FRONTEND = http://localhost:3000
MONGOCREDS = <link to your mongodb database>
SKIP_PREFLIGHT_CHECK=true
```
* Create a .env file in the client folder with the following content
```
SKIP_PREFLIGHT_CHECK=true
REACT_APP_BACKEND = http://localhost:5000
```

## Start the application
```
# Start the server from the root directory
npm start

# Start the React server from the client directory
npm start
```
This should automatically open the application webpage if you've set up everything correctly.
