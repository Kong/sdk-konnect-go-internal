# RoutingPolicySessionAffinity

Sends later requests in a conversation to the member that served the earlier turn, if it can still take
the request, to improve reuse of the provider's prompt cache.



## Fields

| Field                                                                                                             | Type                                                                                                              | Required                                                                                                          | Description                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `Enabled`                                                                                                         | `*bool`                                                                                                           | :heavy_minus_sign:                                                                                                | Whether session affinity is enabled.                                                                              |
| `TTL`                                                                                                             | `*int64`                                                                                                          | :heavy_minus_sign:                                                                                                | How long, in seconds, a conversation's preferred member is kept.                                                  |
| `Storage`                                                                                                         | [*components.RoutingPolicySessionAffinityStorage](../../models/components/routingpolicysessionaffinitystorage.md) | :heavy_minus_sign:                                                                                                | Where session affinity state is kept, discriminated on `type`. Defaults to `local`.                               |