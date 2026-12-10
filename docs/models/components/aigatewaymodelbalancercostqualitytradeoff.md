# AIGatewayModelBalancerCostQualityTradeoff

How the balancer weighs cost versus quality when selecting a target.


## Supported Types

### AIGatewayModelBalancerCostQualityTradeoffBalanced

```go
aiGatewayModelBalancerCostQualityTradeoff := components.CreateAIGatewayModelBalancerCostQualityTradeoffBalanced(components.AIGatewayModelBalancerCostQualityTradeoffBalanced{/* values here */})
```

### AIGatewayModelBalancerCostQualityTradeoffCost

```go
aiGatewayModelBalancerCostQualityTradeoff := components.CreateAIGatewayModelBalancerCostQualityTradeoffCost(components.AIGatewayModelBalancerCostQualityTradeoffCost{/* values here */})
```

### AIGatewayModelBalancerCostQualityTradeoffQuality

```go
aiGatewayModelBalancerCostQualityTradeoff := components.CreateAIGatewayModelBalancerCostQualityTradeoffQuality(components.AIGatewayModelBalancerCostQualityTradeoffQuality{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch aiGatewayModelBalancerCostQualityTradeoff.Type {
	case components.AIGatewayModelBalancerCostQualityTradeoffTypeBalanced:
		// aiGatewayModelBalancerCostQualityTradeoff.AIGatewayModelBalancerCostQualityTradeoffBalanced is populated
	case components.AIGatewayModelBalancerCostQualityTradeoffTypeCost:
		// aiGatewayModelBalancerCostQualityTradeoff.AIGatewayModelBalancerCostQualityTradeoffCost is populated
	case components.AIGatewayModelBalancerCostQualityTradeoffTypeQuality:
		// aiGatewayModelBalancerCostQualityTradeoff.AIGatewayModelBalancerCostQualityTradeoffQuality is populated
}
```
