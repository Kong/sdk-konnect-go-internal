# AiProviderSnapshotConfig

The provider's configuration, or an empty object when the provider has no configuration. Absent on
revisions cut before providers had a configuration.



## Supported Types

### AiProviderConfigSnapshot

```go
aiProviderSnapshotConfig := components.CreateAiProviderSnapshotConfigAiProviderConfigSnapshot(components.AiProviderConfigSnapshot{/* values here */})
```

### EmptyAiProviderConfigSnapshot

```go
aiProviderSnapshotConfig := components.CreateAiProviderSnapshotConfigEmptyAiProviderConfigSnapshot(components.EmptyAiProviderConfigSnapshot{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch aiProviderSnapshotConfig.Type {
	case components.AiProviderSnapshotConfigTypeAiProviderConfigSnapshot:
		// aiProviderSnapshotConfig.AiProviderConfigSnapshot is populated
	case components.AiProviderSnapshotConfigTypeEmptyAiProviderConfigSnapshot:
		// aiProviderSnapshotConfig.EmptyAiProviderConfigSnapshot is populated
}
```
