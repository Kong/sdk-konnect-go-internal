# AiProviderModelSnapshotConfig

The provider model's configuration. `type` selects the variant. `empty` is the config of a
provider model that has no config fields.



## Supported Types

### EmptyAiProviderModelConfigSnapshot

```go
aiProviderModelSnapshotConfig := components.CreateAiProviderModelSnapshotConfigEmpty(components.EmptyAiProviderModelConfigSnapshot{/* values here */})
```

### AiProviderModelConfigSnapshot

```go
aiProviderModelSnapshotConfig := components.CreateAiProviderModelSnapshotConfigGeminiEnterprise(components.AiProviderModelConfigSnapshot{/* values here */})
```

### AiProviderModelConfigSnapshot

```go
aiProviderModelSnapshotConfig := components.CreateAiProviderModelSnapshotConfigAnthropic(components.AiProviderModelConfigSnapshot{/* values here */})
```

### AiProviderModelConfigSnapshot

```go
aiProviderModelSnapshotConfig := components.CreateAiProviderModelSnapshotConfigAzure(components.AiProviderModelConfigSnapshot{/* values here */})
```

### AiProviderModelConfigSnapshot

```go
aiProviderModelSnapshotConfig := components.CreateAiProviderModelSnapshotConfigCohere(components.AiProviderModelConfigSnapshot{/* values here */})
```

### AiProviderModelConfigSnapshot

```go
aiProviderModelSnapshotConfig := components.CreateAiProviderModelSnapshotConfigMistral(components.AiProviderModelConfigSnapshot{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch aiProviderModelSnapshotConfig.Type {
	case components.AiProviderModelSnapshotConfigTypeEmpty:
		// aiProviderModelSnapshotConfig.EmptyAiProviderModelConfigSnapshot is populated
	case components.AiProviderModelSnapshotConfigTypeGeminiEnterprise:
		// aiProviderModelSnapshotConfig.AiProviderModelConfigSnapshot is populated
	case components.AiProviderModelSnapshotConfigTypeAnthropic:
		// aiProviderModelSnapshotConfig.AiProviderModelConfigSnapshot is populated
	case components.AiProviderModelSnapshotConfigTypeAzure:
		// aiProviderModelSnapshotConfig.AiProviderModelConfigSnapshot is populated
	case components.AiProviderModelSnapshotConfigTypeCohere:
		// aiProviderModelSnapshotConfig.AiProviderModelConfigSnapshot is populated
	case components.AiProviderModelSnapshotConfigTypeMistral:
		// aiProviderModelSnapshotConfig.AiProviderModelConfigSnapshot is populated
}
```
