# OCARIoT API Gateway

This is the single-entry point for interaction between the OCARIoT clients (Data Acquisition App, OCARIoT App, OCARIoT dashboard and Embedded Gateway) and microservices. Acting as a reverse proxy, the API Gateway integrates all the microservice APIs in a single RESTful API, abstracting the complexities of the OCARIoT microservice platform and simplifying the communication for OCARIoT clients. It also implements a set of transversal features, e.g., authentication and authorization policies, load balancing, rate limiter, etc.

### Getting started

This documentation describes all possible responses for all routes mapped in this component, with different response types and errors separated by feature. In addition to describing who is allowed to access each route.

Visit [auth](https://github.com/ocariot/api-gateway/wiki/POST-Auth) to understand a little about the authentication mechanism and how to use it. After that, just explore the other available routes.

### Route permissions

The scopes of each user are detailed [here](https://github.com/ocariot/api-gateway/wiki/Users-available-on-the-platform), where for example a Family user can read data from a child (children:read, which is the scope of the [GET child by ID](https://github.com/ocariot/api-gateway/wiki/GET-child-by-ID) route), but the child must be associated with it to make this possible.

Most of the mapped routes have some similar permission details that were implemented through authorization policies here in the API Gateway, these details are explained (and highlighted in bold) in 'description' section of each route.

### Query string support

Some GET ALL routes support the use of query strings, and on each of these routes there are specific usage examples.

For more details go to the [Query Strings](https://github.com/ocariot/api-gateway/wiki/Query-strings) section.
