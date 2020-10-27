## Overview

Tests for the Kimosabe API are performed on live PostgreSQL and redis docker images to test the most accurate to real life behaviour. Most Tests are done through __RestTestTemplate__.  
General guidelines for tests are:
- don't test Spring Boot implementation (ie. repositories persist properly, controllers map objects properly)
- don't write tests for code coverage
- write meaningful tests that cover real-life scenarios
- test for edge cases
- custom behaviour
- test the whole application, not just one layer
- try to avoid mocking as much as possible
- __when something breaks, write a test for it!__

## Writing Tests

Tests should follow this basic structure
```java
public class MyNewTest extends AbstractIntegrationTest { // 1
    @BeforeEach
    public void setup() {
        baseUrl = "http://localhost:" + randomServerPort + "/my/api/endpoint"; // 2
    }

    @Test
    @DisplayName("successful api call should return 200") // 3
    public void whenCallSuccessful_thenReturn200OK() { // 4
        // Arrange
        // Act
        ResponseEntity<String> response = restTemplate.exchange( // 5
            baseUrl,
            HttpMethod.GET,
            request,
            String.class
        );

        // Assert
        assertThat(response.getStatusCode).isEqualTo(HttpStatus.OK); //6
    }
}
```

1. extend `AbstractIntegrationTest`. This does the following:

    - sets the JUnit extension to SpringExtension, which allows autowiring
    - starts an instance of the api on a random port
    - clear the database after each __@Test__, not test class
2. set the baseUrl with the randomServerPort provided by the AbstractIntegrationTest.
3. DisplayName naming convention should describe situation and expected outcome
4. function name does not matter, but ideally should follow situation_expected format for easy debugging
5. use restTemplate to make Kimosabe API call
6. check that intended side effects are performed. It would be preferable to use [assertJ](https://assertj.github.io/doc/#assertj-core-assertions-guide).

### Checking that the DB was updated

Sometimes API endpoints just update the database, and return a status code. In these scenarios, the database must be checked to see if the updates worked as expected. In those cases, we can simply add 

```java
@Autowired
MyCustomRepository myCustomRepository;
```

to the root of our test class. Then, the test itself would look something like:

```java
    @Test
    @DisplayName("successful api call should update db")
    public void whenCallSuccessful_thenUpdateDB() {
        // Arrange
        MyCustomObject expected = new MyCustomObject();
        expected.setFoo("bar");
        // Act
        ResponseEntity<MyCustomObject> response = restTemplate.exchange(
            baseUrl,
            HttpMethod.GET,
            request,
            MyCustomObject.class
        );

        // Assert
        assertThat(response.getBody().getFoo()).isEqualTo(expected.getFoo());
    }
```

## Running Tests

### Run All

To run all tests, run `./mvnw test -P localit` with docker containers up for redis and postgres (through docker-compose file in parent).