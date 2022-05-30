# Running an A/B test in manage

### test creation
To create a new test; 
- Create a new file, and the test definition using the [information/template](https://github.com/guardian/ab-testing#ab-test-definition) from the library, or check out the example test [example-test.ts](/guardian/manage-frontend/app/client/experiments/tests/example-test.ts).

- In the [abTests.ts](/guardian/manage-frontend/app/client/experiments/abTests.ts) file, import and add the new test to the `tests` array. This will make it available to the ab testing library and api.

- Add a switch for the test in the [abSwitches.ts](/guardian/manage-frontend/app/client/experiments/abSwitches.ts) file, in the `abSwitches` object. The `key` should be `ab` + the `id` from the test definition. For example, if the `id` in the test definition is `ExampleTest`, then the switch key should be `abExampleTest`. The `value` should be a `boolean`, with `true` if the test is enabled, and `false` if the test is disabled.

The [AB Testing Library](https://github.com/guardian/ab-testing) has more information available to setup tests with.

