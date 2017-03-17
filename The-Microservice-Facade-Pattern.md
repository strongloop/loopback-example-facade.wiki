## What are Microservices?

> "a suite of small services, each running in its own process and communicating with lightweight mechanisms, often an HTTP resource API"
> - [Martin Fowler (on Microservices)](https://martinfowler.com/articles/microservices.html)

**1) One way dependencies**

Each arrow represents the direction of coupling. Eg. the facade must know about the Account service API, but not the other way around. Microservices should not depend on the facade/API layer, more on why below.

**2) Simple and Purposeful Interfaces**

The facade provides easy standard business models as APIs for the users like, POST:/Retail/Account, (to create a checking account) and act as a mediator, simple orchestrator and data aggregator. It treats its clients (eg. a mobile application) as the first class citizen. This could mean providing coarse grain APIs like, POST:/Retail/PayPalPayment (to complete shopping online and make payment via paypal authentication) that are purpose designed allowing mobile clients to access data without having to do much aggregation. In some cases this also mean providing very fine grain APIs that allow almost database like access, allowing client applications to provide more rich / interactive experiences. This doesn't mean the facade should be complex because it doesn't include any business logic; it only provides specific interfaces. The facade pattern used in this example allows for each service to be simple and focused, interacting in a reliable and scalable way.

**3) Isolated Microservices**

Microservices implements business logic and provides internal services or internal APIs, like debit an account, create Ach Transaction, validate cheque fraudevents, etc. Microservices need to use the best tools available across different plaforms and runtimes to give a consistent service abstraction. Microservices are hence PolyGlot services and could use multiple languages and runtimes within the same application domain. In Microservices Architecture, fine grained services allow APIs to securely access many resources and tools with agility.


## What is the Microservice Facade Pattern?

![](https://github.com/strongloop/loopback-example-facade/blob/master/doc/hi-resolution/Facade%20Pattern.png)

## Why use it?

 - Client specific APIs reduce the number of requests. 
 - Clients do not have to know about Microservices, just the API from the Facade
 - Clients can be simpler by using coarse grain APIs provided by the Facade.
 - Allows for protocol mediation between the Client and Microservices.
 - API design can be driven from the Client / consumer end; leading to improved user experience.
 - Single point of entry for clients to interact with.

## An Example

In the diagram below, you can see the an example (`GET /account/summary`) that implements the Microservice Facade pattern.

![](https://github.com/strongloop/loopback-example-facade/blob/master/doc/hi-resolution/Account%20Summary.png)
