# Integration Tests

The different languages clients should all have an integration test suite that is dependent on an upstream Flipt server protected by auth.

In the `test/` directory we will use [Dagger](https://dagger.io/) to orchestrate setting up the dependencies for running the test suites for the different languages.

## Requirements

Make sure you have `dagger` installed. This module is pinned to `v1.0.0` currently.

Here are the [Dagger Installation Instructions](https://docs.dagger.io/install).

## Running Tests

From the root of this repository you can run:

```bash
dagger api with-session go run ./test
```

This will run integration tests for every language that is supported. If you wish to filter specific languages to test, there is a flag `--sdks` which accepts a comma-separated list of values.

e.g.

```bash
dagger api with-session go run ./test --sdks=python,rust,node
```
