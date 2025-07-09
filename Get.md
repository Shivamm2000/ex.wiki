Tips & Tricks

When running into performance issues, try using the --runInBand flag. It forces Jest to run tests serially instead of in parallel.

- If tests are hanging, --detectOpenHandles can help identify what’s keeping the process open.

- You can use jest.fn() to create mock functions in your tests.

- jest.mock() is helpful for mocking entire modules.

- To run a specific test, use test.only(). To skip one, use test.skip().

- Clear mocks in afterEach to prevent shared state using jest.clearAllMocks().
