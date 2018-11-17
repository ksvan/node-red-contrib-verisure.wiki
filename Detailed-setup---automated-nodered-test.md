# Overview

What is needed to automate testing of NodeRed nodes and flows?
* Working setup of NodeRed/node.js - enough guides out there on this. Works out of the box with a correct package.json on Travis-CI as well
* Assertion library for the testing, like [Should.js](https://github.com/tj/should.js/)
* Runtime control of NodeRed - [NodeRed Test Helper](https://github.com/node-red/node-red-node-test-helper)
* If needed, something to mock external services [Nock](https://github.com/nock/nock)
* At last, a CI setup with github to automate test runs. Ie [TravisCI](https://travis-ci.com/account/repositories)
* Mocha runtime available locally and in CI environment [Mocha](https://mochajs.org/)

I'll also provide the simple setup of my [[Dev environment]], which goes hand in hand with this. A summary of the tooling setup for test at the end of this page. An added benefit of using a CI hooked in with your Github is the ability to use other code quality tools from Github marketplace, maybe especially [Greenkeeper](https://greenkeeper.io/). That will help you managing your dependencies going forward.

# Setup/use of the different components

## Tests with NPM
NPM supports test scripts being defined in package.json, and for simple CI setup, this is probably the most effective way. These tests can then easily be executed on your local repo as well, just by running npm test, which seems to often be CI solutions default command for Nodejs tests too. So it simplifies everything
In your package.json, add a section like this, replace scripts/commands to your need

    "scripts": {
       "pretest": "eslint *.js && eslint verisurenode/*.js",
       "test": "mocha tests/*_spec.js"
    }

This will firstly run eslint in the same folder and then the subfolder where i keep the verisure nodes. And only target javascript files. If pre-test succeeds, test scripts matching the file placement and criteria given will be executed. (Of course you have linting in your IDE set up as well, so shouldn't be any surprises here. Personally I use sublime with SublimeLinter plugin, eslint and check in my .eslint rules to the repo.

### Development dependencies in package.json
These are quite important to get things rolling, especially with an automated CI setup. 

    "devDependencies": {
    "eslint": "^5.8.0",
    "eslint-config-standard": "^12.0.0",
    "eslint-plugin-mocha": "^5.2.0",
    "eslint-plugin-node": "^7.0.1",
    "eslint-plugin-standard": "^4.0.0",
    "mocha": "^5.2.0",
    "nock": "^10.0.2",
    "node-red": "^0.18.7",
    "node-red-node-test-helper": "^0.1.8",
    "package.json": "^2.0.1",
    "should": "^13.2.3"
    },
Mocha is for running the tests and not required() in the code, so easy to forget. Needs to go in there and packaged be installed locally. It´s only referenced and used in the scripts section earlier.

## Node-red test helper
The very first thing you need to really test, is a controllable nodered instance, where you can load your nodes and flows.
Node-red-node-test-helper is being used for the core nodes and you will find lots of examples on advanced and more simple tests [here in the test repo](https://github.com/node-red/node-red/tree/master/test/nodes/core). Inject and Switch node is a bit more advanced, with some abstractions to separate out test methods etc. While for instance Catch node and Comment is simple examples to start with.

Using the test-helper in itself is quite easy. You start by including the module and the node(s) you want to test

    var helper = require('node-red-node-test-helper');
    var sureNode = require('../verisurenode/node-red-contrib-verisure-conf.js');
helper is now the object we are going to use for running our nodes. Next you need to do is define the flow you want to load, just like in your flows file. You rarely need all properties set, so it can be done easily enough by hand. Or mark your nodes in the editor and chose Export->clipboard from the menu. 

     var flow = [{ id: 'n1', type: 'VerisureConfig', displayName: 'Verisure Site' }];
The most basic possible, for a simple unit test just verifying my config node actually loads. To then use this and load it, do as follows.

    helper.load(sureNode, flow, function () {
      var n1 = helper.getNode('n1');
      n1.should.have.property('displayName', 'Verisure Site');
      done(); // coming back to this one later
    });

With the code above, the helper will load the node given (from the require statement) and the flow we defined just above. This flow just defines one node however. As it can be tricky to debug your tests if something fails within nodered, I would consider it smart to have these small unit like tests first, before you add the complexity of actual flows into the mix.
The function helper.getNode() is your key here to interact with the runtime nodes, initiate actions and define assertions (tests).

### Config Nodes and credentials
But this is a config node, often used to store credentials. So how do we add those into the mix, as they are kept separate and cannot be loaded in standard import/export of flows. With some help at [Nodered Forum](https://discourse.nodered.org), I got this working fine:

    const verEmail = 'test@fest.no';
    const verPassword = '12345';
    var credentials = { n1: { 'username': verEmail, 'password': verPassword } };
    
    helper.load(sureNode, flow, credentials, function () {
      var n1 = helper.getNode('n1');
      n1.should.have.property('displayName', 'Verisure Site');
      n1.credentials.should.have.property('username', verEmail);
      n1.credentials.should.have.property('password', verPassword);
      done(); // coming back to this one later
    });

### Making and testing flows
We already got all we need to do this, just expand the flow variable with more content to get going. Note that not all cases needs the z property and tab defined to work, usually more important for catch and status nodes. 

    var flow = [
    { 'id': 'n1', 'type': 'VerisureAlarmNode', 'z': 'f1', 'name': 'Verisure Alarm', 'user': 'nc', 'wires': [['nh']] },
    { 'id': 'nc', 'type': 'VerisureConfig', 'z': 'f1', 'displayName': 'Verisure Site', 'siteName': 'Home' },
    { id: 'nh', type: 'helper', 'z': 'f1' },
    { id: 'f1', type: 'tab', label: 'Test flow' }
    ];

There two important things to note here.
* The use of the helper node, that comes with the test-helper module. You do not need any more require() statements to just use it
* The Wires property of the VerisureAlarmNode. (might have to scroll right on the code above). This is what links it the helper node and will have msg.payload being sent there.

Now you can start testing by giving a node input, sending it to the helper and evaluate if it went as expected. To do this, you should hook into the event on the helper node, like this.

    helper.load([sureNode, confNode], flow, credentials, function () {
      var nh = helper.getNode('nh');
      var n1 = helper.getNode('n1');
      nh.on('input', function (msg) {
          msg.payload.should.have.properties({
            'currentStatus': 'DISARMED',
            'changed': false,
            'date': '2018-11-08T06:54:28.000Z',
            'name': 'Kristian' });
          done();
          });
        n1.receive({ payload: 'test' });
      });
If n1, the alarmNode, manages to get a result it will be sent to the helper. When helper receives, the event nh.on() registered above will trigger and we can evaluate the output from alarmNode. The test here compares the object received with the properties defined above in the code. The config node is just here now because the alarmNode does not work without it. Note how to nodes are required here and how both are referenced as an array in the helper.load() parameter 1.


## Assertion library for the tests
Lots to pick from here, I ended up with Should. Quite simple for most uses, but read up on the actual "tests", so you are sure what you expected is whats being done.

` n1.should.have.property('displayName', 'Verisure Site');
`

Here I'm just making sure the node has this property set to the expected value after loading it. For NodeRed purposes, this takes a long way in just making sure your nodes are actually loaded and in an expected state. But the real test power comes when using this to evaluate states after a flow and making sure the msg.payload is as expected. Thats when you get to test your logic.
There is lots of example lines on this in their readme at github, linked here on the top.

## Mocking services - Nock
Several of my nodes are calling other external services, like Verisures APIs in this case. For one I need to be in control of the replies my node gets in order to actually test, and secondly I need to limit the number of calls to the external service. (they will throttle or block me pretty fast)

For this purpose, I'm using Nock. Nock is simply a HTTP intercepter on Nodejs, where you can define rules on what to just let through, block or mock. By creating rules based on http method and targets (url and paths), you can decide the answers a test client will percieve to come back from the external services. In my case, I just keep reply files in the test folder. Some guies out there alreayd on using nock, so just a simple example here.

    const netScope = /https:\/\/e-api0\d.verisure.com/; // 'https://e-api01.verisure.com/' or 02 server covered
    nock(netScope)
      .get('/xbn/2/cookie')
      .replyWithFile(200, `${__dirname}/token_reply.xml`);

This rule will match my nodes call to Verisure to get an auth token and instead reply with a fake token in the file mentioned. You could also just define text directly or variables to reply with, by using the reply() method. You could also switch out .get for .post if needed. There is a lot of more advanced options with nock, if you need to for instance inspect the requests being sent as part of your test as well. Only other option I would mention here is .log(), that could be of help when making your rules and making sure the match, or do your troubleshooting. 

    nock(netScope)
      .get('/xbn/2/cookie')
      .replyWithFile(200, `${__dirname}/token_reply.xml`)
      .log(console.log);

In addition, I'm using the setting `nock.disableNetConnect();` in order to be in total control and not letting the node get anything from the outside without me knowing. Might not be what you want if you're using other packages/modules to communicate for you and you do not know or care to know their inner workings.

# Travis setup
Using this in the simplest manner possible. Add Travis from Github marketplace, give access and configure for the repos and branches you want. It´s free for open source open repos.
Add a .travis.yml file to your repo for config purposes.

    language: node_js
      node_js:
      - "8"
Commit some code and go to your travis-ci.com account and verify its being picked up. It's quite essential that your depedencies in package.json is up to date and complete for CI environment to come up correctly.
 
# Full code sample, simple test
So, this all needs to be pieced together to provide neat test structure and output working with a CI. Here is a more complete, although simpler example. 

    var should = require('should');
    var helper = require('node-red-node-test-helper');
    var sureNode = require('../verisurenode/node-red-contrib-verisure-conf.js');
    const verEmail = 'test@fest.no';
    const verPassword = '12345';
    helper.init(require.resolve('node-red'));

    describe('Verisure Config Node', function () {
     before(function (done) {
      helper.startServer(done);
     });

     afterEach(function () {
       helper.unload();
     });

     after(function (done) {
       helper.stopServer(done);
     });

    it('should be loaded', function (done) {
      var flow = [{ id: 'n1', type: 'VerisureConfig', displayName: 'Verisure Site' }];
        helper.load(sureNode, flow, function () {
        var n1 = helper.getNode('n1');
        n1.should.have.property('displayName', 'Verisure Site');
        done();
      });
    });

    it('should have credentials', function (done) {
      var flow = [{ id: 'n1', type: 'VerisureConfig', displayName: 'Verisure Site' }];
      var credentials = { n1: { 'username': verEmail, 'password': verPassword } };
      helper.load(sureNode, flow, credentials, function () {
        var n1 = helper.getNode('n1');
        n1.credentials.should.have.property('username', verEmail);
        n1.credentials.should.have.property('password', verPassword);
        done();
       });
     });
    });

Test scenario is defined by using `describe` and all sub tests by using `it`, as I´m using Mocha to run them. Read more [here](https://mochajs.org/) and [tutorial here](https://semaphoreci.com/community/tutorials/getting-started-with-node-js-and-mocha). Note the `beforeEach` and `afterEach`, with corresponding `after´ and `before` functions. You need to start the server before all `it` and stop when all are done. You start unload after each, but the actual load is done within each `it` by using helper.load().

## Links to more of my samples
* [https://github.com/ksvan/node-red-contrib-verisure/blob/testci/tests/test_conf_spec.js](https://github.com/ksvan/node-red-contrib-verisure/blob/testci/tests/test_conf_spec.js)
* [https://github.com/ksvan/node-red-contrib-verisure/blob/testci/tests/test_alarm_spec.js](https://github.com/ksvan/node-red-contrib-verisure/blob/testci/tests/test_alarm_spec.js)

(check master branch in case I forget to update links after merge and delete)

# Summary of setup
* I develop locally, having my node linked into local node-red setup (npm link)
* All changes verified manually with "unit test" flows set up in local dev instance of nodered
* Using github as repo - quite high freq on commits to use CI
* Github is linked with Greenkeeper bot and Travis-CI
* Travis consumes the very simple .travis.yml and will default to run scripts from package.json to start test
* Package.json is configured to do linting "test" before real testing
* Package.json is configured to run all scripts in tests folder using mocha
* All tests are defined in code in the tests folder and part of the repo
* Github repo is set up to show badge on the results of greenkeeper and Travis "builds"

A smal tip at the end, if using Sublime Text / Eslint and having issues with test structure for Mocha not being recognized, add this line at the top of the file: `/* eslint-env mocha */` - might need the mocha plugin as well