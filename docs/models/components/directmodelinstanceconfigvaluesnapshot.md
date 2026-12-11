# DirectModelInstanceConfigValueSnapshot


## Supported Types

### GeminiEnterpriseConfigValues

```go
directModelInstanceConfigValueSnapshot := components.CreateDirectModelInstanceConfigValueSnapshotGeminiEnterprise(components.GeminiEnterpriseConfigValues{/* values here */})
```

### AnthropicConfigValues

```go
directModelInstanceConfigValueSnapshot := components.CreateDirectModelInstanceConfigValueSnapshotAnthropic(components.AnthropicConfigValues{/* values here */})
```

### CohereConfigValues

```go
directModelInstanceConfigValueSnapshot := components.CreateDirectModelInstanceConfigValueSnapshotCohere(components.CohereConfigValues{/* values here */})
```

### MistralConfigValues

```go
directModelInstanceConfigValueSnapshot := components.CreateDirectModelInstanceConfigValueSnapshotMistral(components.MistralConfigValues{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch directModelInstanceConfigValueSnapshot.Type {
	case components.DirectModelInstanceConfigValueSnapshotTypeGeminiEnterprise:
		// directModelInstanceConfigValueSnapshot.GeminiEnterpriseConfigValues is populated
	case components.DirectModelInstanceConfigValueSnapshotTypeAnthropic:
		// directModelInstanceConfigValueSnapshot.AnthropicConfigValues is populated
	case components.DirectModelInstanceConfigValueSnapshotTypeCohere:
		// directModelInstanceConfigValueSnapshot.CohereConfigValues is populated
	case components.DirectModelInstanceConfigValueSnapshotTypeMistral:
		// directModelInstanceConfigValueSnapshot.MistralConfigValues is populated
}
```
