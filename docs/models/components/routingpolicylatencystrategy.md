# RoutingPolicyLatencyStrategy

The latency measure to compare: `tpot` (time per output token) or `e2e` (end to end).

## Example Usage

```go
import (
	"github.com/Kong/sdk-konnect-go/models/components"
)

value := components.RoutingPolicyLatencyStrategyTpot

// Open enum: custom values can be created with a direct type cast
custom := components.RoutingPolicyLatencyStrategy("custom_value")
```


## Values

| Name                               | Value                              |
| ---------------------------------- | ---------------------------------- |
| `RoutingPolicyLatencyStrategyTpot` | tpot                               |
| `RoutingPolicyLatencyStrategyE2e`  | e2e                                |