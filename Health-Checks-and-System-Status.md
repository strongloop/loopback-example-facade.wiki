Health checks and System Status allow you to proactively monitor you application as well as respond to changes in health.

## Types of Health Checks

### Aliveness and Readiness

Aliveness checks go beyond traditional operating system status. Eg. a process might be running, but require a restart externally from the runtime (eg. Docker Swarm, Kubernetes). The aliveness check should respond with the a boolean determining whether or not to restart the container / process.

Readiness checks are performed similarly to aliveness checks, but the value returned from the check represents whether or not the container runtime (eg. Kubernetes) should consider the service ready to serve requests.

![](https://github.com/strongloop/loopback-example-facade/blob/master/doc/hi-resolution/aliveness.png)

### System Status

System status checks differ from aliveness and readiness checks as they should report information about the interdependencies of the system as a whole (Microservics, databases, caches, etc).

The Facade Microservice pattern enables this by cascading system check requests down to all Microservices. Providing the system status as a public endpoint allows external consumers to view the status of the application as a whole (eg. [Github System Status](https://status.github.com/))

![Health](https://github.com/strongloop/loopback-example-facade/blob/master/doc/hi-resolution/health-simple.png)
