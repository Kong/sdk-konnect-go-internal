# RoutingPolicySessionAffinityStorage

Where session affinity state is kept, discriminated on `type`. Defaults to `local`.


## Supported Types

### RoutingPolicySessionAffinityLocalStorage

```go
routingPolicySessionAffinityStorage := components.CreateRoutingPolicySessionAffinityStorageLocal(components.RoutingPolicySessionAffinityLocalStorage{/* values here */})
```

### RoutingPolicySessionAffinityRedisStorage

```go
routingPolicySessionAffinityStorage := components.CreateRoutingPolicySessionAffinityStorageRedis(components.RoutingPolicySessionAffinityRedisStorage{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch routingPolicySessionAffinityStorage.Type {
	case components.RoutingPolicySessionAffinityStorageTypeLocal:
		// routingPolicySessionAffinityStorage.RoutingPolicySessionAffinityLocalStorage is populated
	case components.RoutingPolicySessionAffinityStorageTypeRedis:
		// routingPolicySessionAffinityStorage.RoutingPolicySessionAffinityRedisStorage is populated
}
```
