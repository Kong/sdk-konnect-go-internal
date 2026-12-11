# DirectModelInstanceMemberSnapshotConfig


## Supported Types

### EmptyAiProviderModelConfigSnapshot

```go
directModelInstanceMemberSnapshotConfig := components.CreateDirectModelInstanceMemberSnapshotConfigEmptyAiProviderModelConfigSnapshot(components.EmptyAiProviderModelConfigSnapshot{/* values here */})
```

### DirectModelInstanceConfigValueSnapshot

```go
directModelInstanceMemberSnapshotConfig := components.CreateDirectModelInstanceMemberSnapshotConfigDirectModelInstanceConfigValueSnapshot(components.DirectModelInstanceConfigValueSnapshot{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch directModelInstanceMemberSnapshotConfig.Type {
	case components.DirectModelInstanceMemberSnapshotConfigTypeEmptyAiProviderModelConfigSnapshot:
		// directModelInstanceMemberSnapshotConfig.EmptyAiProviderModelConfigSnapshot is populated
	case components.DirectModelInstanceMemberSnapshotConfigTypeDirectModelInstanceConfigValueSnapshot:
		// directModelInstanceMemberSnapshotConfig.DirectModelInstanceConfigValueSnapshot is populated
}
```
