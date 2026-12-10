# CostQualityTradeoff

How cost is weighed against quality when picking a member. `cost` favors the cheapest member,
`quality` the highest-quality member, and `balanced` weighs both.


## Example Usage

```go
import (
	"github.com/Kong/sdk-konnect-go/models/components"
)

value := components.CostQualityTradeoffBalanced

// Open enum: custom values can be created with a direct type cast
custom := components.CostQualityTradeoff("custom_value")
```


## Values

| Name                          | Value                         |
| ----------------------------- | ----------------------------- |
| `CostQualityTradeoffBalanced` | balanced                      |
| `CostQualityTradeoffCost`     | cost                          |
| `CostQualityTradeoffQuality`  | quality                       |