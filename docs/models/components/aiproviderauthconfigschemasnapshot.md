# AiProviderAuthConfigSchemaSnapshot

An auth method supported by the provider. `key_auth` uses the key auth
schema; any other `type` uses the generic auth schema. `kong_stargate` is a generic
auth with an empty `schema`, because Konnect generates its credential.



## Supported Types

### KeyAuthConfigSchemaSnapshot

```go
aiProviderAuthConfigSchemaSnapshot := components.CreateAiProviderAuthConfigSchemaSnapshotKeyAuthConfigSchemaSnapshot(components.KeyAuthConfigSchemaSnapshot{/* values here */})
```

### GenericAuthConfigSchemaSnapshot

```go
aiProviderAuthConfigSchemaSnapshot := components.CreateAiProviderAuthConfigSchemaSnapshotGenericAuthConfigSchemaSnapshot(components.GenericAuthConfigSchemaSnapshot{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch aiProviderAuthConfigSchemaSnapshot.Type {
	case components.AiProviderAuthConfigSchemaSnapshotTypeKeyAuthConfigSchemaSnapshot:
		// aiProviderAuthConfigSchemaSnapshot.KeyAuthConfigSchemaSnapshot is populated
	case components.AiProviderAuthConfigSchemaSnapshotTypeGenericAuthConfigSchemaSnapshot:
		// aiProviderAuthConfigSchemaSnapshot.GenericAuthConfigSchemaSnapshot is populated
}
```
