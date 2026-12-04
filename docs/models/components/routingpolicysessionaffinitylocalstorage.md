# RoutingPolicySessionAffinityLocalStorage

Each AI Gateway node keeps its own session affinity state, so a request that reaches another node may be
sent to a different member.



## Fields

| Field                                                                                                                              | Type                                                                                                                               | Required                                                                                                                           | Description                                                                                                                        |
| ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `Type`                                                                                                                             | [components.RoutingPolicySessionAffinityLocalStorageType](../../models/components/routingpolicysessionaffinitylocalstoragetype.md) | :heavy_check_mark:                                                                                                                 | The storage type.                                                                                                                  |