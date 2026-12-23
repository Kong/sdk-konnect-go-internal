# ServiceRequest2HTTPVersion

The HTTP version used to talk to the upstream server. `2` needs an upstream that accepts HTTP/2, in cleartext with prior knowledge when the protocol is `http`. If unset, Kong uses HTTP/1.1.

## Example Usage

```go
import (
	"github.com/Kong/sdk-konnect-go/models/components"
)

value := components.ServiceRequest2HTTPVersionOneDot1

// Open enum: custom values can be created with a direct type cast
custom := components.ServiceRequest2HTTPVersion("custom_value")
```


## Values

| Name                                | Value                               |
| ----------------------------------- | ----------------------------------- |
| `ServiceRequest2HTTPVersionOneDot1` | 1.1                                 |
| `ServiceRequest2HTTPVersionTwo`     | 2                                   |