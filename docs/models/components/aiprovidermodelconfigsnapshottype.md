# AiProviderModelConfigSnapshotType

The config type. It names the variant of the model instance config values.

## Example Usage

```go
import (
	"github.com/Kong/sdk-konnect-go/models/components"
)

value := components.AiProviderModelConfigSnapshotTypeGeminiEnterprise

// Open enum: custom values can be created with a direct type cast
custom := components.AiProviderModelConfigSnapshotType("custom_value")
```


## Values

| Name                                                | Value                                               |
| --------------------------------------------------- | --------------------------------------------------- |
| `AiProviderModelConfigSnapshotTypeGeminiEnterprise` | gemini_enterprise                                   |
| `AiProviderModelConfigSnapshotTypeAnthropic`        | anthropic                                           |
| `AiProviderModelConfigSnapshotTypeAzure`            | azure                                               |
| `AiProviderModelConfigSnapshotTypeCohere`           | cohere                                              |
| `AiProviderModelConfigSnapshotTypeMistral`          | mistral                                             |