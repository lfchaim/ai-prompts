# Prompt Generator

## Source
https://originality-ai.translate.goog/blog/ai-prompt-generator?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=pt&_x_tr_pto=tc

## Purpose of the prompt
Create a Spring Boot Web application API using best practices and SOLID, Clean Code and Clean Architecture. The application doesn't use Lombok.

## Prompt
**Prompt:**

You are tasked with designing a Spring Boot Web application API that adheres to best practices in software development, specifically focusing on the SOLID principles, Clean Code concepts, and Clean Architecture. The application must not utilize Lombok or any similar libraries. 

1. **Project Structure**: Outline a modular project structure that separates concerns effectively. Include directories for controllers, services, repositories, domain models, and configuration.

2. **SOLID Principles**: Implement the following principles:
   - **Single Responsibility Principle**: Ensure each class has one reason to change. Provide examples of classes that adhere to this principle.
   - **Open/Closed Principle**: Design classes that are open for extension but closed for modification. Illustrate this with an example of a service class.
   - **Liskov Substitution Principle**: Create a base class or interface and demonstrate how derived classes can be used interchangeably.
   - **Interface Segregation Principle**: Define multiple small interfaces rather than a large one. Show how this can be applied in your repositories or services.
   - **Dependency Inversion Principle**: Use interfaces for dependencies and inject them through constructors. Provide an example of a controller that depends on a service interface.

3. **Clean Code**: 
   - Use meaningful names for variables, methods, and classes. Provide a naming convention guide.
   - Write methods that do one thing and are small in size. Illustrate with examples.
   - Include comments where necessary but avoid redundant comments. Emphasize the importance of self-explanatory code.

4. **Clean Architecture**:
   - Define layers: Presentation, Application, Domain, and Infrastructure. Explain the responsibilities of each layer.
   - Ensure that dependencies point inwards (from outer layers to inner layers). Provide examples of how to structure dependencies.
   - Use Data Transfer Objects (DTOs) for communication between layers and explain their role in maintaining separation of concerns.

5. **API Design**:
   - Design RESTful endpoints considering best practices. Include examples of URL structures, HTTP methods, and status codes.
   - Implement error handling and response strategies. Specify how to return meaningful error messages to the client.

6. **Testing**: 
   - Write unit tests for your services and controllers. Specify a testing framework to be used (e.g., JUnit, Mockito).
   - Include integration tests to verify that the application components work together as expected.

7. **Documentation**: 
   - Outline the importance of API documentation and specify tools that can be used (e.g., Swagger).
   - Provide an example of how to document endpoints effectively.

8. **Configuration Management**: 
   - Discuss how to manage application properties and profiles for different environments (development, testing, production).
   - Include an example of a configuration class that loads properties.

9. **Security**: 
   - Suggest best practices for securing the API, including authentication and authorization techniques (e.g., JWT).
   - Provide a simple example of how to implement basic security measures.

10. **Performance and Scalability**: 
    - Discuss considerations for optimizing performance and scalability of the application.
    - Suggest caching strategies and database connection pooling.

Please ensure that the provided code snippets and examples are clear, concise, and well-structured to serve as a guiding reference for developers looking to implement a robust Spring Boot Web API.
