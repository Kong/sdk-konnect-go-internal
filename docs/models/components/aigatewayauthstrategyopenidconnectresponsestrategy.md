# AIGatewayAuthStrategyOpenIDConnectResponseStrategy

The storage for the shared principal cache. `redis` uses the Redis connection in `config.redis`. `off` uses only the cache of each node.

## Example Usage

```go
import (
	"github.com/Kong/sdk-konnect-go/models/components"
)

value := components.AIGatewayAuthStrategyOpenIDConnectResponseStrategyOff

// Open enum: custom values can be created with a direct type cast
custom := components.AIGatewayAuthStrategyOpenIDConnectResponseStrategy("custom_value")
```


## Values

| Name                                                      | Value                                                     |
| --------------------------------------------------------- | --------------------------------------------------------- |
| `AIGatewayAuthStrategyOpenIDConnectResponseStrategyOff`   | off                                                       |
| `AIGatewayAuthStrategyOpenIDConnectResponseStrategyRedis` | redis                                                     |