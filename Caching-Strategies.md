This example demonstrates two styles of Microservice caching. **Public** - sharing a cache between multiple services and **Private** - isolated caching, one cache per service.

![Caching](https://github.com/strongloop/loopback-example-facade/blob/master/doc/request-caching.png)

**How to choose which style of cache to use?**

In the diagram above you can see where each type of caching is appropriate. As requests flow from top to bottom, caching should become less aggressive. At the lower layers, data consistency is more important than performance. At the higher levels, eg. the facade and API gateway, caching can be much more aggressive. As mentioned above, the facade layer should not have any business logic. This means data at this layer does not have the same consistency requirements as data in the lower tiers.

Microservices should be isolated. When possible this should be applied to their dependencies, in this case their cache. Isolation allows you to develop services independently and quickly. Rebuilding services becomes much simpler this way, since there aren't shared contracts for a shared cache.

**Public Cache Example**


DataPower Assembly (API Gateway)

```yaml
- invoke:
  title: Get quote for given symbol
  target-url: WXS://grid/read?key=/symbols/{symbol}
```

LoopBack Application (Facade)

```js
const messageBroker = new Client(connectionInfo, Adapter); // strong-pubsub
messageBroker.subscribe('/symbols/*');
messageBroker.on('message', setPriceForSymbol);

function setPriceForSymbol(topic, price) {
  Cache.set(topic, price);
}
```

The example above demonstrates the Facade and API Gateway sharing the same cache to allow the gateway to access dynamic data (stock prices changing) without the cost of an extra HTTP request.

**Private Cache Example**
```js
// server/mixins/cache-queries.js
module.exports = function(Model, options) {
  CachedModel.on('dataAccessConfigured', function() {
    const Model = this;
    Model._findLive = CachedModel.find;
    Model.find = async (filter, options) => {
      const key = getKeyForFilter(filter);
      var cached = await Cache.get(key);
      if (cached) 
        return Promise.resolve(cached);
      else
        return Model._findLive(filter, options);
    };
  });
};
```

The private cache example, demonstrates a simple caching layer for an individual microservice. The details of `getKeyForFilter`, how the cached data is stored (eg. JSON) and all other concerns need to be understood only by this service.

**TTL**

  - ttl
   - data that doesn't change often should be cached with a ttl that reflects a longer time / usage
   - data that changes often should be cached with a shorter ttl
  - consistency (only in SoR) vs highly dynamic (only in cache)
    - what makes it hard is the grey area in between 
