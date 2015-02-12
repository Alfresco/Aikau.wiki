# Unit Testing

## Background Information
Aikau uses the [Intern](http://theintern.io/ "Link to Intern home page") for unit testing. Aikau provides the capability for testing locally or against a Vagrant VM on Firefox and Chrome (although in the future we hope to use [SauceLabs](https://saucelabs.com/ "Link to SauceLabs home") page to test against a full complement of browsers). The [node-coverage](https://github.com/piuccio/node-coverage "Link to node-coverage GitHub page") for collecting test coverage data.

### Set-up
You run the full suite of tests against the Vagrant VM before submitting any pull requests to ensure that your suggested changes have not introduced any new bugs into existing code. You can create the Vagrant VM by running:

```
grunt vcreate
```

### Running Tests
You can run tests locally by running:

```
grunt test_local
```

...or against the Vagrant VM by running:

```
grunt test
```

## Writing Tests

### Basics
Test suites are located in the [aikau/src/test/resources/alfresco/creation] Each test suite requires a new test page WebScript and 


