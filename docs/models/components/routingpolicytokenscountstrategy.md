# RoutingPolicyTokensCountStrategy

The usage measure to compare.

## Example Usage

```go
import (
	"github.com/Kong/sdk-konnect-go/models/components"
)

value := components.RoutingPolicyTokensCountStrategyTotalTokens

// Open enum: custom values can be created with a direct type cast
custom := components.RoutingPolicyTokensCountStrategy("custom_value")
```


## Values

| Name                                               | Value                                              |
| -------------------------------------------------- | -------------------------------------------------- |
| `RoutingPolicyTokensCountStrategyTotalTokens`      | total-tokens                                       |
| `RoutingPolicyTokensCountStrategyPromptTokens`     | prompt-tokens                                      |
| `RoutingPolicyTokensCountStrategyCompletionTokens` | completion-tokens                                  |
| `RoutingPolicyTokensCountStrategyCost`             | cost                                               |
| `RoutingPolicyTokensCountStrategyLlmAccuracy`      | llm-accuracy                                       |