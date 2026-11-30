# AIGatewayAuthStrategyOpenIDConnectResponsePrincipalsCache

Shared Redis cache for Kong Identity principal lookups.

**Requires a minimum runtime version of `2.4`**.


## Fields

| Field                                                                                                                                           | Type                                                                                                                                            | Required                                                                                                                                        | Description                                                                                                                                     |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `Strategy`                                                                                                                                      | [*components.AIGatewayAuthStrategyOpenIDConnectResponseStrategy](../../models/components/aigatewayauthstrategyopenidconnectresponsestrategy.md) | :heavy_minus_sign:                                                                                                                              | The storage for the shared principal cache. `redis` uses the Redis connection in `config.redis`. `off` uses only the cache of each node.        |