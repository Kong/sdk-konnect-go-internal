# RoutingPolicyFailoverCriteria

## Example Usage

```go
import (
	"github.com/Kong/sdk-konnect-go/models/components"
)

value := components.RoutingPolicyFailoverCriteriaError

// Open enum: custom values can be created with a direct type cast
custom := components.RoutingPolicyFailoverCriteria("custom_value")
```


## Values

| Name                                   | Value                                  |
| -------------------------------------- | -------------------------------------- |
| `RoutingPolicyFailoverCriteriaError`   | error                                  |
| `RoutingPolicyFailoverCriteriaTimeout` | timeout                                |
| `RoutingPolicyFailoverCriteriaHttp429` | http_429                               |
| `RoutingPolicyFailoverCriteriaHttp502` | http_502                               |
| `RoutingPolicyFailoverCriteriaHttp503` | http_503                               |
| `RoutingPolicyFailoverCriteriaHttp5xx` | http_5xx                               |