> Due date: March 16 (done done)

This talk focuses on building scalable and resilient microservices with LoopBack. We will go beyond best practices and show you real-world examples that demonstrate caching strategies, health checks, failover and other non-functional requirements for enterprise microservices.

# Acceptance

## 1 - CLI criteria

```
node health-check-client
├── facade (healthy)
| └── accounts (healthy)
| | ├── accounts-redis (healthy)
| | ├── accounts-db (healthy)
| └── transactions (unhealthy)
| | ├── shared-redis (healthy)
| | ├── mongodb (unhealthy)
| └── customers (healthy)
| | ├── shared-redis (healthy)
| | ├── internalService (healthy)
```

## 2 - API criteria

- [x] GET http://facade/api/account/summary/:accountNumber // get correct json output
  - [ ] console.log // ---> color checking shared-kv-cache, no, going to microservice
- [ ] GET http://facade/api/vitals
- [ ] GET http://account/api/vitals
- [ ] GET http://customer/api/vitals

# Must do

- Publish v1 kv-extreme-scale - @superkhau
  - [x] [Update usage in connector README](https://github.com/strongloop/loopback-connector-kv-extreme-scale#usage)
  - [x] Update loopback-example-kv-connector
    - [LB2 example installation fails](https://github.com/strongloop/loopback-example-kv-connectors/issues/8)
    - [LB3 example tests fail](https://github.com/strongloop/loopback-example-kv-connectors/issues/6)
   - [x] [Publish v1 connector](https://www.npmjs.com/package/loopback-connector-kv-extreme-scale)
- Example / Docs / Presentation - @ritch
  - [x] Diagram for app arch
  - [x] Diagram for caching topology
  - [x] Diagram for health checks
  - [ ] Presentation Outline
  - [ ] App Arch explained and code example
  - [ ] Caching explained and code example
  - [ ] Health checks explained and code example
  - [ ] Copy README / diagrams to slides
- [x] Facade level summary request should work - @deepak
- Facade level caching @superkhau
  - [x] Acceptance tests for caching `GET /api/accounts/summary`
  - [ ] Add aggregation caching (kv-memory) to Accounts.getAccountSummary model
  - [ ] Supertest the facade API (GET /account/summary)
- DB level Caching - @superkhau
  - [ ] Add microservice -> DB level caching (kv-memory) to `account-service`
  - [ ] Add microservice -> DB level caching (kv-memory) to `transaction-service`
  - [ ] Add microservice -> DB level caching (kv-memory) to `customer-service`
- Vitals CLI tool (Health dashboard) implementation - @deepak
  - [x] Vital CLI tool (CLI that pretty prints the health, simple curl wrapper)
  - [x] Exposed Vitals API (GET https://accounts/api/vitals)
  - [x] Exposed Vitals API (GET https://transactions/api/vitals)
  - [x] Exposed Vitals API (GET https://customers/api/vitals)
- [x] Healthcheck Client - @deepak
- Swagger connector - @bajtos
  - [x] Enable promises (setting on driver which enables promise support, ours is disabled ATM, expose via async/await)
  - [ ] Support for setting a KV data source as the cache
  - [ ] Simplify https://github.com/strongloop/loopback-example-facade/blob/master/services/facade/server/models/account.js#L7 to `Customer.find`

# Acceptance Criteria

## Facade Level Caching

```sh
client => GET http://facade/api/accounts/$accountNumber

facade => GET http://accounts/api/accounts/$accountNumber
 // res => AccountObject + $customerNumber
accounts => GET http://customers/api/customers/$customerNumber
 // res => Customer

client => res Account
```

# Maybe
- Failover strategy - @ritch
  - [ ] 1
  - [ ] 2
  - ...
- [ ] API Gateway caching
- [ ] Dynamic gridname
- [ ] Data source configs updates (ie. take gridname in datasources.json)
- Benchmarks
 - [ ] ApacheBench
