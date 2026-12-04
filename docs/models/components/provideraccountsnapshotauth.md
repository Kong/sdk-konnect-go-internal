# ProviderAccountSnapshotAuth

The credentials used to call the provider. `type` must be one of the auth types in the model library
provider's `auth_config_schemas`, and the fields must match that auth type's schema.
Secret values must be vault references.



## Supported Types

### AiProviderAccountKeyAuth

```go
providerAccountSnapshotAuth := components.CreateProviderAccountSnapshotAuthAiProviderAccountKeyAuth(components.AiProviderAccountKeyAuth{/* values here */})
```

### AiProviderAccountGenericAuth

```go
providerAccountSnapshotAuth := components.CreateProviderAccountSnapshotAuthAiProviderAccountGenericAuth(components.AiProviderAccountGenericAuth{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch providerAccountSnapshotAuth.Type {
	case components.ProviderAccountSnapshotAuthTypeAiProviderAccountKeyAuth:
		// providerAccountSnapshotAuth.AiProviderAccountKeyAuth is populated
	case components.ProviderAccountSnapshotAuthTypeAiProviderAccountGenericAuth:
		// providerAccountSnapshotAuth.AiProviderAccountGenericAuth is populated
}
```
