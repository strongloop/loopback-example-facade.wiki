Health checks and System Status allow you to proactively monitor you application as well as respond to changes in health.

## Types of Health Checks

### Aliveness

Aliveness checks go beyond traditional operating system status. Eg. a process might be running, but require a restart externally from the runtime (eg. Docker Swarm, Kubernetes). The aliveness check should respond with the a boolean determining whether or not to restart the container / process.

### Readiness

### System Status



![Health](https://github.com/strongloop/loopback-example-facade/blob/master/doc/hi-resolution/health-simple.png)
