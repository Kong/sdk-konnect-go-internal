# ModelInstanceSnapshot

The model instance as it was when the revision was cut, with its model library entities resolved in place.



## Supported Types

### DirectModelInstanceSnapshot

```go
modelInstanceSnapshot := components.CreateModelInstanceSnapshotDirect(components.DirectModelInstanceSnapshot{/* values here */})
```

### VirtualModelInstanceSnapshot

```go
modelInstanceSnapshot := components.CreateModelInstanceSnapshotVirtual(components.VirtualModelInstanceSnapshot{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch modelInstanceSnapshot.Type {
	case components.ModelInstanceSnapshotTypeDirect:
		// modelInstanceSnapshot.DirectModelInstanceSnapshot is populated
	case components.ModelInstanceSnapshotTypeVirtual:
		// modelInstanceSnapshot.VirtualModelInstanceSnapshot is populated
}
```
