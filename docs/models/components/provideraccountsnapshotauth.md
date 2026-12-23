# ProviderAccountSnapshotAuth

The credentials used to call the provider. `type` must be one of the auth types in the model library
provider's `auth_config_schemas`, and the fields must match that auth type's schema.
Secret values must be vault references.



## Supported Types

### AiProviderAccountKeyAuth

```go
providerAccountSnapshotAuth := components.CreateProviderAccountSnapshotAuthKeyAuth(components.AiProviderAccountKeyAuth{/* values here */})
```

### AzureAccountConfigAuth

```go
providerAccountSnapshotAuth := components.CreateProviderAccountSnapshotAuthAzure(components.AzureAccountConfigAuth{/* values here */})
```

### AwsIamConfigAuth

```go
providerAccountSnapshotAuth := components.CreateProviderAccountSnapshotAuthAwsIam(components.AwsIamConfigAuth{/* values here */})
```

### GcpServiceAccountConfigAuth

```go
providerAccountSnapshotAuth := components.CreateProviderAccountSnapshotAuthGcpServiceAccount(components.GcpServiceAccountConfigAuth{/* values here */})
```

### KongStargateConfigAuth

```go
providerAccountSnapshotAuth := components.CreateProviderAccountSnapshotAuthKongStargate(components.KongStargateConfigAuth{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch providerAccountSnapshotAuth.Type {
	case components.ProviderAccountSnapshotAuthTypeKeyAuth:
		// providerAccountSnapshotAuth.AiProviderAccountKeyAuth is populated
	case components.ProviderAccountSnapshotAuthTypeAzure:
		// providerAccountSnapshotAuth.AzureAccountConfigAuth is populated
	case components.ProviderAccountSnapshotAuthTypeAwsIam:
		// providerAccountSnapshotAuth.AwsIamConfigAuth is populated
	case components.ProviderAccountSnapshotAuthTypeGcpServiceAccount:
		// providerAccountSnapshotAuth.GcpServiceAccountConfigAuth is populated
	case components.ProviderAccountSnapshotAuthTypeKongStargate:
		// providerAccountSnapshotAuth.KongStargateConfigAuth is populated
}
```
