# AICostBudgetEnforcementState

Whether the budget can block requests.

- `off`: the budget is `advisory`, or it is a deprecated exemption.
- `not_enforced`: the budget is set to `enforce`, but it doesn't block. `reason` says why.
- `blocking`: the budget has reached its limit, or with `each`, at least one derived budget has reached its limit. The service tells the gateways to refuse the requests that limit covers.
- `armed`: the budget is enforced and blocks no one yet. It starts blocking once spend reaches its limit.

`armed` and `blocking` mean that every gateway with blocking on receives the rules. The service updates the gateways' rules about once a minute. Each gateway reports its own delivery status in its enforcement plugin's `sync_status`.

## Example Usage

```go
import (
	"github.com/Kong/sdk-konnect-go/models/components"
)

value := components.AICostBudgetEnforcementStateOff

// Open enum: custom values can be created with a direct type cast
custom := components.AICostBudgetEnforcementState("custom_value")
```


## Values

| Name                                      | Value                                     |
| ----------------------------------------- | ----------------------------------------- |
| `AICostBudgetEnforcementStateOff`         | off                                       |
| `AICostBudgetEnforcementStateNotEnforced` | not_enforced                              |
| `AICostBudgetEnforcementStateBlocking`    | blocking                                  |
| `AICostBudgetEnforcementStateArmed`       | armed                                     |