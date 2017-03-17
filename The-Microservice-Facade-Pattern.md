**What is it?**

![](https://github.com/strongloop/loopback-example-facade/blob/master/doc/hi-resolution/Facade%20Pattern.png)

**Why use it?**

 - Client specific APIs reduce the number of requests. 
 - Clients do not have to know about Microservices, just the API from the Facade
 - Clients can be simpler by using coarse grain APIs provided by the facade.
 - Allows for protocol mediation between the Client and Microservices.
 - API design can be driven from the Client / consumer end; leading to improved user experience.
 - Single point of entry for clients to interact with.

## An Example

In the diagram below, you can see the an example (`GET /account/summary`) that implements the Microservice Facade pattern.

![](https://github.com/strongloop/loopback-example-facade/blob/master/doc/hi-resolution/Account%20Summary.png)
