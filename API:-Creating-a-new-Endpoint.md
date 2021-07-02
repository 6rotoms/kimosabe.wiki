## Overview

To set up a new endpoint, first a design must be decided upon and the spec must be updated. 
Afterwards a new method in a controller class must be created.

### Updating the docs

Before development begins on the API for a new endpoint, create a pull request in the docs [here](https://github.com/6rotoms/kimosabe-docs). Once the PR is approved, coding can begin on the endpoint.

### Format

As a general guide, a new endpoint should follow the following structure:

```java
@RestController // 1
@SuppressWarnings("unused") // 2
@RequestMapping("auth") // 3
public class AuthController {
    private final UserService userService;

    @Autowired // 4
    public AuthController(
            UserService userService
    ) {
        this.userService = userService;
    }

    @PostMapping("/register")// 5
    @ResponseStatus(HttpStatus.OK)// 6
    public void register(
            @Valid @RequestBody RegistrationDetailsRequestBody registrationDetails // 7
    ) {
        String username = registrationDetails.getUsername();
        String email = registrationDetails.getEmail();
        String password = registrationDetails.getPassword();
        userService.createNewUser(new User(username, email, password));
    }

    @GetMapping("/verify")
    @ResponseStatus(HttpStatus.OK)
    public void verify(@RequestParam(name = "token", defaultValue = "") String token) {
        userService.verifyUser(token);
    }

    @PostMapping("/logout")
    @ResponseStatus(HttpStatus.OK)
    public void logout(HttpSession session) {
        session.invalidate();
    }
}
```

1. The controller must be annotated with `@RestController`. This allows spring boot to pick up the controller and create the endpoints.
2. Optionally, SuppressWarnings can be used to remove IDE warnings about the controller class never being called.
3. The requestmapping specified at the top of the class sets the base path for all of the endpoints defined in the controller
4. Use `@Autowired` to inject dependencies into our controller. Most of the time this will be the service classes.
5. Sets the HTTP method and the path the endpoint responds to (/auth/register, POST).
6. Sets the return code assuming that nothing goes wrong.
7. `@RequestBody` specifies that the endpoint is expecting an object. The request itself should contain a JSON object, which is then converted to an object (in this case RegistrationDetailsRequestBody) automatically. `@Valid` checks that all of the requirements specified in the RegistrationDetailsRequestBody are satisfied, otherwise a RuntimeException is thrown.

### Error Handling

Error handling of a request is done through throwing a RuntimeException, having spring boot catch it, and then returning a JSON object with the proper error code. All custom exceptions and responses are currently defined in the `ExceptionController.java`. 

```java
    @ExceptionHandler(MissingDatabaseEntryException.class) //1
    @ResponseStatus(HttpStatus.NOT_FOUND) // 2
    public ExceptionResponse exception(MissingDatabaseEntryException exception) {
        return new ExceptionResponse(exception, HttpStatus.NOT_FOUND); // 3
    }
```

1. Sets what exception should be caught by this function
2. Sets the HTTP response code that is returned
3. ExceptionResponse is a custom Object that is used to return more details about why the error occurred. The required fields for this custom class are: 
    ```java
        private String message;
        private List<String> errors;
        private int status;
    ```
    The message is the top error reason, which should accurately describe the reason the API is failing, such as "fields are not valid".
    The list of errors are an optional field that provides more specific reasons why the API would fail, or if there are multiple reasons why the API failed. An example would be "field 'age' expected int, but received string". Finally, the status is simply the HTTP response that is expected from the user.