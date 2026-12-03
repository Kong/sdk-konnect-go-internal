# AICostExportSchedule2Focus

The FOCUS options of each export, with defaults applied.

`null` unless `dataset` is `focus`.


## Supported Types

### AICostFocusOptions

```go
aiCostExportSchedule2Focus := components.CreateAICostExportSchedule2FocusAICostFocusOptions(components.AICostFocusOptions{/* values here */})
```

### 

```go
aiCostExportSchedule2Focus := components.CreateAICostExportSchedule2FocusStr(string{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch aiCostExportSchedule2Focus.Type {
	case components.AICostExportSchedule2FocusTypeAICostFocusOptions:
		// aiCostExportSchedule2Focus.AICostFocusOptions is populated
	case components.AICostExportSchedule2FocusTypeStr:
		// aiCostExportSchedule2Focus.Str is populated
}
```
