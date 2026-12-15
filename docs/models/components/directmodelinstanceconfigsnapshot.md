# DirectModelInstanceConfigSnapshot

The config values of a direct model instance. `type` selects the variant. `empty` is the config of a
model instance whose provider model has no config fields.



## Supported Types

### EmptyModelInstanceConfigValues

```go
directModelInstanceConfigSnapshot := components.CreateDirectModelInstanceConfigSnapshotEmpty(components.EmptyModelInstanceConfigValues{/* values here */})
```

### GeminiEnterpriseConfigValues

```go
directModelInstanceConfigSnapshot := components.CreateDirectModelInstanceConfigSnapshotGeminiEnterprise(components.GeminiEnterpriseConfigValues{/* values here */})
```

### AnthropicConfigValues

```go
directModelInstanceConfigSnapshot := components.CreateDirectModelInstanceConfigSnapshotAnthropic(components.AnthropicConfigValues{/* values here */})
```

### AzureConfigValues

```go
directModelInstanceConfigSnapshot := components.CreateDirectModelInstanceConfigSnapshotAzure(components.AzureConfigValues{/* values here */})
```

### CohereConfigValues

```go
directModelInstanceConfigSnapshot := components.CreateDirectModelInstanceConfigSnapshotCohere(components.CohereConfigValues{/* values here */})
```

### MistralConfigValues

```go
directModelInstanceConfigSnapshot := components.CreateDirectModelInstanceConfigSnapshotMistral(components.MistralConfigValues{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch directModelInstanceConfigSnapshot.Type {
	case components.DirectModelInstanceConfigSnapshotTypeEmpty:
		// directModelInstanceConfigSnapshot.EmptyModelInstanceConfigValues is populated
	case components.DirectModelInstanceConfigSnapshotTypeGeminiEnterprise:
		// directModelInstanceConfigSnapshot.GeminiEnterpriseConfigValues is populated
	case components.DirectModelInstanceConfigSnapshotTypeAnthropic:
		// directModelInstanceConfigSnapshot.AnthropicConfigValues is populated
	case components.DirectModelInstanceConfigSnapshotTypeAzure:
		// directModelInstanceConfigSnapshot.AzureConfigValues is populated
	case components.DirectModelInstanceConfigSnapshotTypeCohere:
		// directModelInstanceConfigSnapshot.CohereConfigValues is populated
	case components.DirectModelInstanceConfigSnapshotTypeMistral:
		// directModelInstanceConfigSnapshot.MistralConfigValues is populated
}
```
