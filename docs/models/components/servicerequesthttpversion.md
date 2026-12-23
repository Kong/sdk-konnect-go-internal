# ServiceRequestHTTPVersion

The HTTP version used to talk to the upstream server. `2` needs an upstream that accepts HTTP/2, in cleartext with prior knowledge when the protocol is `http`. If unset, Kong uses HTTP/1.1.

## Example Usage

```go
import (
	"github.com/Kong/sdk-konnect-go/models/components"
)

value := components.ServiceRequestHTTPVersionOneDot1

// Open enum: custom values can be created with a direct type cast
custom := components.ServiceRequestHTTPVersion("custom_value")
```


## Values

| Name                               | Value                              |
| ---------------------------------- | ---------------------------------- |
| `ServiceRequestHTTPVersionOneDot1` | 1.1                                |
| `ServiceRequestHTTPVersionTwo`     | 2                                  |