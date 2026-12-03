# RoutingPolicyIntelligentClassifierAuth

The credentials sent to the classifier service with each request, discriminated on `type`.


## Supported Types

### RoutingPolicyIntelligentClassifierBasicAuth

```go
routingPolicyIntelligentClassifierAuth := components.CreateRoutingPolicyIntelligentClassifierAuthBasic(components.RoutingPolicyIntelligentClassifierBasicAuth{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch routingPolicyIntelligentClassifierAuth.Type {
	case components.RoutingPolicyIntelligentClassifierAuthTypeBasic:
		// routingPolicyIntelligentClassifierAuth.RoutingPolicyIntelligentClassifierBasicAuth is populated
}
```
