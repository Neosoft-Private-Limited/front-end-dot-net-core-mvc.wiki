## Introduction
When working with a service oriented architecture or microservices, the client app interacts with multiple micro services. REST APIs are the most commonly services today.
So when designing the client application, we need to create a Rest client for each microservice or any endpoint with its own base URL and authentication mechanism, etc.

**So we have implemented a generic helper which helps in REST request and optimizes the project by reducing the redundancies**


*It has methods for major HTTP requests, so you just need to mention the base URL in configurations(appsetting/user secrets).*
![BaseURL](https://user-images.githubusercontent.com/92164758/198315290-aab720aa-0717-4234-a1c3-9df9c1496492.png)


*Using dependency injection you need to inject generic APIClient helper in your class*
Ex:
`
 private readonly IApiClient<Category> _client;

        public CategoryService(IApiClient<Category> client)
        {
            _client = client;
        }



*Then with every method call need to pass URL extension with respect to base URL for sending a HTTP request.*

Ex: 
`
var CategoryList = await _client.GetAllAsync("Category/all");
`