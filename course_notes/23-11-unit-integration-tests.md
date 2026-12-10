# Unit and Integration Testing

Software testing helps developers identify defects before changes reach users. Two important approaches are unit testing and integration testing. They serve different purposes, but work best when used together.

## Unit Testing

A unit test checks a small, isolated piece of software, usually an individual function, method, or class. It verifies that the unit produces the expected result for particular inputs and handles relevant errors correctly.

For example, consider a function that calculates the total price of items in a shopping cart. A unit test could check that the function returns the correct total, handles an empty cart, and applies discounts correctly.

**Advantages:**
- Fast to execute, making them suitable for frequent development and CI checks.
- Help identify exactly where a problem occurs.
- Make individual components easier to maintain and refactor.

**Limitations:**
- Passing unit tests does not guarantee that separate components work correctly together.
- Tests that depend heavily on mocks may not reflect how real dependencies behave.

## Integration Testing

Integration tests verify that multiple components interact correctly. Instead of testing one function in isolation, they examine connections between parts of an application.

For example, a test might verify that an application can accept a user registration request, save the account to a database, and retrieve the saved information correctly.

**Advantages:**
- Detect problems involving component interactions, configuration, databases, and external interfaces.
- Provide confidence that connected parts behave as expected.

**Limitations:**
- Usually require more setup and resources than unit tests.
- Can be slower and more difficult to debug.
- May depend on databases, services, or other infrastructure.

## How They Work Together

A useful approach is to combine different levels of testing. Unit tests provide quick feedback about individual components, while integration tests verify that those components work together. End-to-end tests can additionally verify complete user workflows.

Google's engineering guidance distinguishes tests by both their scope and the resources required to run them. This is a useful reminder that test categories are not always perfectly interchangeable across projects.

| Test type | Main focus | Example |
|---|---|---|
| Unit | Individual component | Calculate a shopping cart total |
| Integration | Interaction between components | Save and retrieve a user from a database |
| End-to-end | Complete workflow | Register and log in through the application |

## Conclusion

Unit and integration tests address different risks. Unit tests help developers catch problems in individual components early, while integration tests reveal issues that only appear when components communicate. Using both helps improve software reliability and makes changes safer to introduce.

## References

- Python Software Foundation. (n.d.). [unittest — Unit testing framework](https://docs.python.org/3/library/unittest.html).
- Google. (n.d.). [Software Engineering at Google: Testing](https://abseil.io/resources/swe-book/html/ch11.html).
- Stewart, S. (2010, December 13). [Test Sizes](https://testing.googleblog.com/2010/12/test-sizes.html). Google Testing Blog.
- Pyramid Documentation. (n.d.). [Unit, Integration, and Functional Testing](https://docs.pylonsproject.org/projects/pyramid/en/1.9-branch/narr/testing.html).