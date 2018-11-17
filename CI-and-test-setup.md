# Test strategy
Unit tests in node-red dev environment on raspberry. Test all supported device types and a few failing scenarios. Should fail and handle it well.
Run flow tests over time, >24 hours. Handle throttling or blocking in verisure api gw.

Automated tests in CI. Test that nodes are created with the right values for all commits. Test that connections are being done and responses handled correctly. This implies tests of config node implicit.

# CI setup
Travis-CI hooked up with all github repositories. Simple yaml config of CI, mainly just environment and version. 
Use default Travis support for npm test to initiate tests.
Configure tests in package.json for each repo. Include linting as pre-test, failing if lint fails. Use .eslintrc to configure linting requirements for each repo. 

To automate tests, use mocha and nock, in addition to node red test helper package to launch nodes and flows.

## Test scripts for node-red
Each node has at least one test script in the tests folder. The simplest tests is to just verify that the node loads and has at least some of the important properties set right. This is simple enough with just a node.js environment and modules, but requires some additional setup for testing with node-red on top.
The best way to do this in an automated manner is to use the package node-red-node-test-helper. This is the very same package being used to test node-red- core nodes.
[[Detailed setup - automated nodered test]]

