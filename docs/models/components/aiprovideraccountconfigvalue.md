# AiProviderAccountConfigValue

The value of a provider config field.


## Supported Types

### 

```go
aiProviderAccountConfigValue := components.CreateAiProviderAccountConfigValueStr(string{/* values here */})
```

### 

```go
aiProviderAccountConfigValue := components.CreateAiProviderAccountConfigValueNumber(float64{/* values here */})
```

### 

```go
aiProviderAccountConfigValue := components.CreateAiProviderAccountConfigValueBoolean(bool{/* values here */})
```

### 

```go
aiProviderAccountConfigValue := components.CreateAiProviderAccountConfigValueArrayOfProviderAccountInferenceProviderOption([]components.ProviderAccountInferenceProviderOption{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch aiProviderAccountConfigValue.Type {
	case components.AiProviderAccountConfigValueTypeStr:
		// aiProviderAccountConfigValue.Str is populated
	case components.AiProviderAccountConfigValueTypeNumber:
		// aiProviderAccountConfigValue.Number is populated
	case components.AiProviderAccountConfigValueTypeBoolean:
		// aiProviderAccountConfigValue.Boolean is populated
	case components.AiProviderAccountConfigValueTypeArrayOfProviderAccountInferenceProviderOption:
		// aiProviderAccountConfigValue.ArrayOfProviderAccountInferenceProviderOption is populated
}
```
