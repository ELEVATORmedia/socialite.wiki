## Development

To begin the development of this package please make sure you run the following in the root directory:

```
yarn && yarn dev
```

**NOTE:** This repository uses `husky` as part of its development process via `pre-commit` and `pre-push` hooks. If you try to push code that results in failing unit tests, the push will fail.

### Recommended Extensions

It is recommended to have the [mocha-sidebar](https://github.com/maty21/mocha-sidebar) extension for vs-code as it allows you to see tests passing in real-time

## Running Tests

To run tests on this project you can run the following yarn script:

```
yarn test
```
