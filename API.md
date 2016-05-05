# Documentation
For up-to-date endpoint documentation please look at the self-hosted documentation [http://myfields-locationfinder.rhcloud.com/documentation/](http://myfields-locationfinder.rhcloud.com/documentation/)

# Running Locally
First, clone the parent repository and move into the MyFields-API folder.  This project is a node.js application so you must install node.js. https://nodejs.org/en/download/

## Install Packages
Before starting the web service you must install all of the packages needed by the application.  This can be done from the command line with the following:
`npm install`

## Create local documentation
The automated documentation is created by ApiDocs and is a separate process.  It is not needed to build the project but does help keep up to date documentation during development.

`npm run document`

## Start the web server
Start the web service and create the Sequelize local sqlite database with the following command.

`npm start`

The web service can now be found at localhost:3000/api

## Testing
To run the built in integration testing use the following command.

`npm install -g mocha`

`mocha`