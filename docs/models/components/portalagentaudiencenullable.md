# PortalAgentAudienceNullable

The audience allowed to interact with the Portal Agent. `all` makes the Portal Agent available to every developer, including unauthenticated ones. `authenticated` restricts access to signed-in developers only.

## Example Usage

```go
import (
	"github.com/Kong/sdk-konnect-go/models/components"
)

value := components.PortalAgentAudienceNullableAll

// Open enum: custom values can be created with a direct type cast
custom := components.PortalAgentAudienceNullable("custom_value")
```


## Values

| Name                                       | Value                                      |
| ------------------------------------------ | ------------------------------------------ |
| `PortalAgentAudienceNullableAll`           | all                                        |
| `PortalAgentAudienceNullableAuthenticated` | authenticated                              |