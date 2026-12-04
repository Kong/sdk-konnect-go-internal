# RoutingPolicyIntelligentClassifier

The classifier model asked what kind of work a conversation is, discriminated on `type`. If it doesn't
answer in time or its answer can't be used, a member is picked for general work.



## Supported Types

### RoutingPolicyIntelligentCustomClassifier

```go
routingPolicyIntelligentClassifier := components.CreateRoutingPolicyIntelligentClassifierCustom(components.RoutingPolicyIntelligentCustomClassifier{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch routingPolicyIntelligentClassifier.Type {
	case components.RoutingPolicyIntelligentClassifierTypeCustom:
		// routingPolicyIntelligentClassifier.RoutingPolicyIntelligentCustomClassifier is populated
}
```
