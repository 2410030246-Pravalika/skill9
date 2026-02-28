##Introduction to Exception Handling in REST API
In a REST API, exceptions can occur due to:
- Invalid input data
- Resource not found
- Database errors
- Type mismatch
- Server errors

If exceptions are not handled properly, Spring Boot returns
- Technical stack trace
- White Label Error page
- Poor user experience

To solve this:
Global Exception Handling Using:
- @ControllerAdvice
- @ExceptionHandler

**2.@ControllerAdvice**
  @ControllerAdvice is a Spring annotation that allows
    - Centralized exception handling
    - Applies to all controllers
    - Separates error handling logic from business logic

Instead of writing try-catch in every controller, we handle exceptions in one place.

**3.Exception flow in spring Boot**
without Global Exception Handling 
Client->Controller->Exception->Spring Default Handler->White Label Error
with @ContollerAdvice
Client->Controller->Exception->@ControllerAdvice->Custom JSON Response

**4. Key Components **
To implement global exception handling,we need:
1.Custom Exception Class
2.REST Controller
3.Error Response Model
4.Global Exception Handler(@ControllerAdvice)



