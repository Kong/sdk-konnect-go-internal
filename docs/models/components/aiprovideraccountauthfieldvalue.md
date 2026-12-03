# AiProviderAccountAuthFieldValue

The value of an auth field.


## Supported Types

### 

```go
aiProviderAccountAuthFieldValue := components.CreateAiProviderAccountAuthFieldValueStr(string{/* values here */})
```

### 

```go
aiProviderAccountAuthFieldValue := components.CreateAiProviderAccountAuthFieldValueNumber(float64{/* values here */})
```

### 

```go
aiProviderAccountAuthFieldValue := components.CreateAiProviderAccountAuthFieldValueBoolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch aiProviderAccountAuthFieldValue.Type {
	case components.AiProviderAccountAuthFieldValueTypeStr:
		// aiProviderAccountAuthFieldValue.Str is populated
	case components.AiProviderAccountAuthFieldValueTypeNumber:
		// aiProviderAccountAuthFieldValue.Number is populated
	case components.AiProviderAccountAuthFieldValueTypeBoolean:
		// aiProviderAccountAuthFieldValue.Boolean is populated
}
```
