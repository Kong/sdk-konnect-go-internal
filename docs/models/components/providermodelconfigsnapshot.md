# ProviderModelConfigSnapshot

A config field of a provider model. The type of `default` matches the field's `type`, and only
`string` fields can be limited to a fixed set of values with `enum`.



## Supported Types

### ProviderModelStringConfigSnapshot

```go
providerModelConfigSnapshot := components.CreateProviderModelConfigSnapshotString(components.ProviderModelStringConfigSnapshot{/* values here */})
```

### ProviderModelBooleanConfigSnapshot

```go
providerModelConfigSnapshot := components.CreateProviderModelConfigSnapshotBoolean(components.ProviderModelBooleanConfigSnapshot{/* values here */})
```

### ProviderModelNumberConfigSnapshot

```go
providerModelConfigSnapshot := components.CreateProviderModelConfigSnapshotNumber(components.ProviderModelNumberConfigSnapshot{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch providerModelConfigSnapshot.Type {
	case components.ProviderModelConfigSnapshotTypeString:
		// providerModelConfigSnapshot.ProviderModelStringConfigSnapshot is populated
	case components.ProviderModelConfigSnapshotTypeBoolean:
		// providerModelConfigSnapshot.ProviderModelBooleanConfigSnapshot is populated
	case components.ProviderModelConfigSnapshotTypeNumber:
		// providerModelConfigSnapshot.ProviderModelNumberConfigSnapshot is populated
}
```
