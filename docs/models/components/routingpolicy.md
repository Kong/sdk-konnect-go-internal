# RoutingPolicy

How the virtual model instance picks a member for each request.


## Supported Types

### PriorityRoutingPolicy

```go
routingPolicy := components.CreateRoutingPolicyPriority(components.PriorityRoutingPolicy{/* values here */})
```

### RoundRobinRoutingPolicy

```go
routingPolicy := components.CreateRoutingPolicyRoundRobin(components.RoundRobinRoutingPolicy{/* values here */})
```

### HighAvailabilityRoutingPolicy

```go
routingPolicy := components.CreateRoutingPolicyHighAvailability(components.HighAvailabilityRoutingPolicy{/* values here */})
```

### LeastConnectionsRoutingPolicy

```go
routingPolicy := components.CreateRoutingPolicyLeastConnections(components.LeastConnectionsRoutingPolicy{/* values here */})
```

### LowestLatencyRoutingPolicy

```go
routingPolicy := components.CreateRoutingPolicyLowestLatency(components.LowestLatencyRoutingPolicy{/* values here */})
```

### LowestUsageRoutingPolicy

```go
routingPolicy := components.CreateRoutingPolicyLowestUsage(components.LowestUsageRoutingPolicy{/* values here */})
```

### IntelligentRoutingPolicy

```go
routingPolicy := components.CreateRoutingPolicyIntelligent(components.IntelligentRoutingPolicy{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch routingPolicy.Type {
	case components.RoutingPolicyTypePriority:
		// routingPolicy.PriorityRoutingPolicy is populated
	case components.RoutingPolicyTypeRoundRobin:
		// routingPolicy.RoundRobinRoutingPolicy is populated
	case components.RoutingPolicyTypeHighAvailability:
		// routingPolicy.HighAvailabilityRoutingPolicy is populated
	case components.RoutingPolicyTypeLeastConnections:
		// routingPolicy.LeastConnectionsRoutingPolicy is populated
	case components.RoutingPolicyTypeLowestLatency:
		// routingPolicy.LowestLatencyRoutingPolicy is populated
	case components.RoutingPolicyTypeLowestUsage:
		// routingPolicy.LowestUsageRoutingPolicy is populated
	case components.RoutingPolicyTypeIntelligent:
		// routingPolicy.IntelligentRoutingPolicy is populated
}
```
