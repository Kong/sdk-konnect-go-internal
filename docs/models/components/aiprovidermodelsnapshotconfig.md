# AiProviderModelSnapshotConfig

The provider model's configuration, or an empty object when the model has no configuration.



## Supported Types

### AiProviderModelConfigSnapshot

```go
aiProviderModelSnapshotConfig := components.CreateAiProviderModelSnapshotConfigAiProviderModelConfigSnapshot(components.AiProviderModelConfigSnapshot{/* values here */})
```

### EmptyAiProviderModelConfigSnapshot

```go
aiProviderModelSnapshotConfig := components.CreateAiProviderModelSnapshotConfigEmptyAiProviderModelConfigSnapshot(components.EmptyAiProviderModelConfigSnapshot{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch aiProviderModelSnapshotConfig.Type {
	case components.AiProviderModelSnapshotConfigTypeAiProviderModelConfigSnapshot:
		// aiProviderModelSnapshotConfig.AiProviderModelConfigSnapshot is populated
	case components.AiProviderModelSnapshotConfigTypeEmptyAiProviderModelConfigSnapshot:
		// aiProviderModelSnapshotConfig.EmptyAiProviderModelConfigSnapshot is populated
}
```
