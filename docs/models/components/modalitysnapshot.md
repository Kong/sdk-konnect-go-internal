# ModalitySnapshot

A supported modality.

## Example Usage

```go
import (
	"github.com/Kong/sdk-konnect-go/models/components"
)

value := components.ModalitySnapshotText

// Open enum: custom values can be created with a direct type cast
custom := components.ModalitySnapshot("custom_value")
```


## Values

| Name                    | Value                   |
| ----------------------- | ----------------------- |
| `ModalitySnapshotText`  | text                    |
| `ModalitySnapshotImage` | image                   |
| `ModalitySnapshotPdf`   | pdf                     |
| `ModalitySnapshotVideo` | video                   |
| `ModalitySnapshotAudio` | audio                   |