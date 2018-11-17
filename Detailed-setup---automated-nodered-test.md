# Overview

What is needed to automate testing of NodeRed nodes and flows?
* Working setup of NodeRed/node.js - enough guides out there on this. Works out of the box with a correct package.json on Travis-CI as well
* Assertion library for the testing, like [Should.js](https://github.com/tj/should.js/)
* Runtime control of NodeRed - [NodeRed Test Helper](https://github.com/node-red/node-red-node-test-helper)
* If needed, something to mock external services [Nock](https://github.com/nock/nock)
* At last, a CI setup with github to automate test runs. Ie ![https://travis-ci.com/](TravisCI)

# Setup/use of the different components

## Tests with NPM
NPM supports test scripts being defined in package.json, and for simple CI setup, this is probably the most effective way. These tests can then easily be executed on your local repo as well, just by running npm test, which seems to often be CI solutions default command for Nodejs tests too. So it simplifies everything