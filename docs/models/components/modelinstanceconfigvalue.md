# ModelInstanceConfigValue

The value of a config field.


## Supported Types

### 

```go
modelInstanceConfigValue := components.CreateModelInstanceConfigValueStr(string{/* values here */})
```

### 

```go
modelInstanceConfigValue := components.CreateModelInstanceConfigValueNumber(float64{/* values here */})
```

### 

```go
modelInstanceConfigValue := components.CreateModelInstanceConfigValueBoolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch modelInstanceConfigValue.Type {
	case components.ModelInstanceConfigValueTypeStr:
		// modelInstanceConfigValue.Str is populated
	case components.ModelInstanceConfigValueTypeNumber:
		// modelInstanceConfigValue.Number is populated
	case components.ModelInstanceConfigValueTypeBoolean:
		// modelInstanceConfigValue.Boolean is populated
}
```
