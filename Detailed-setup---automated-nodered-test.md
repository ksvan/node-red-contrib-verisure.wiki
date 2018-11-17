# Overview

What is needed to automate testing of NodeRed nodes and flows?
* Working setup of NodeRed/node.js - enough guides out there on this. Works out of the box with a correct package.json on Travis-CI as well
* Assertion library for the testing, like [Should.js](https://github.com/tj/should.js/)
* Runtime control of NodeRed - [NodeRed Test Helper](https://github.com/node-red/node-red-node-test-helper)
* If needed, something to mock external services [Nock](https://github.com/nock/nock)