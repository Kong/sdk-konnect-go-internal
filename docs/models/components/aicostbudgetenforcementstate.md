# AICostBudgetEnforcementState

Whether the budget can block requests.

- `off`: the budget is `advisory`, or it is an exemption.
- `not_enforced`: the budget is set to `enforce`, but no blocking rule can be written for it. `reason` says why.
- `blocking`: the budget has reached its limit, or with `each`, at least one caller has reached theirs, and the gateways are told to refuse the requests that limit covers.
- `armed`: the budget is enforced and blocks no one yet. It starts blocking once spend reaches its limit.

The state describes the rules this service computed, not what each gateway has loaded. Each gateway reports its own delivery status on its enforcement plugin.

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