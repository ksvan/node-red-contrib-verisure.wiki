# Test strategy
Unit tests in node-red dev environment on raspberry. Test all supported device types and a few failing scenarios. Should fail and handle it well.
Run flow tests over time, >24 hours. Handle throttling or blocking in verisure api gw.

Automated tests in CI. Test that nodes are created with the right values for all commits. Test that connections are being done and responses handled correctly. This implies tests of config node implicit.

# CI setup
Travis-CI hooked up with all github repositories. Simple yaml config of CI, mainly just environment. 
Use default Travis support for npm test to initiate tests.
Configure tests in package.json for each repo. Include linting as pre-test, fail if lint fails. Use .eslintrc to configure linting requirements for each repo. 

To automate tests, use mocha and nock, in addition to node red test helper package to launch nodes and flows.