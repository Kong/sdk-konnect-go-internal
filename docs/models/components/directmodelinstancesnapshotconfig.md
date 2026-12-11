# DirectModelInstanceSnapshotConfig


## Supported Types

### EmptyAiProviderModelConfigSnapshot

```go
directModelInstanceSnapshotConfig := components.CreateDirectModelInstanceSnapshotConfigEmptyAiProviderModelConfigSnapshot(components.EmptyAiProviderModelConfigSnapshot{/* values here */})
```

### DirectModelInstanceConfigValueSnapshot

```go
directModelInstanceSnapshotConfig := components.CreateDirectModelInstanceSnapshotConfigDirectModelInstanceConfigValueSnapshot(components.DirectModelInstanceConfigValueSnapshot{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch directModelInstanceSnapshotConfig.Type {
	case components.DirectModelInstanceSnapshotConfigTypeEmptyAiProviderModelConfigSnapshot:
		// directModelInstanceSnapshotConfig.EmptyAiProviderModelConfigSnapshot is populated
	case components.DirectModelInstanceSnapshotConfigTypeDirectModelInstanceConfigValueSnapshot:
		// directModelInstanceSnapshotConfig.DirectModelInstanceConfigValueSnapshot is populated
}
```
