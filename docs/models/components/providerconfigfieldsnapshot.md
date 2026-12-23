# ProviderConfigFieldSnapshot

A config field of a provider. The type of `default` matches the field's `type`, and only
`string` fields can be limited to a fixed set of values with `enum`.



## Supported Types

### ProviderModelStringConfigSnapshot

```go
providerConfigFieldSnapshot := components.CreateProviderConfigFieldSnapshotString(components.ProviderModelStringConfigSnapshot{/* values here */})
```

### ProviderModelNumberConfigSnapshot

```go
providerConfigFieldSnapshot := components.CreateProviderConfigFieldSnapshotNumber(components.ProviderModelNumberConfigSnapshot{/* values here */})
```

### ProviderModelBooleanConfigSnapshot

```go
providerConfigFieldSnapshot := components.CreateProviderConfigFieldSnapshotBoolean(components.ProviderModelBooleanConfigSnapshot{/* values here */})
```

### ProviderArrayConfigFieldSnapshot

```go
providerConfigFieldSnapshot := components.CreateProviderConfigFieldSnapshotArray(components.ProviderArrayConfigFieldSnapshot{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch providerConfigFieldSnapshot.Type {
	case components.ProviderConfigFieldSnapshotTypeString:
		// providerConfigFieldSnapshot.ProviderModelStringConfigSnapshot is populated
	case components.ProviderConfigFieldSnapshotTypeNumber:
		// providerConfigFieldSnapshot.ProviderModelNumberConfigSnapshot is populated
	case components.ProviderConfigFieldSnapshotTypeBoolean:
		// providerConfigFieldSnapshot.ProviderModelBooleanConfigSnapshot is populated
	case components.ProviderConfigFieldSnapshotTypeArray:
		// providerConfigFieldSnapshot.ProviderArrayConfigFieldSnapshot is populated
}
```
