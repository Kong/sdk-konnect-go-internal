# EventGatewayParsedRecordTranscodeProtobufSchemaSource

Determines how to look up the Protobuf schema to use for the transcoded output data.
A schema source is required for Protobuf output.

**Requires a minimum runtime version of `1.4`**.


## Supported Types

### EventGatewayParsedRecordTranscodeProtobufSchemaSourceReference

```go
eventGatewayParsedRecordTranscodeProtobufSchemaSource := components.CreateEventGatewayParsedRecordTranscodeProtobufSchemaSourceReference(components.EventGatewayParsedRecordTranscodeProtobufSchemaSourceReference{/* values here */})
```

### EventGatewayParsedRecordTranscodeProtobufSchemaSourceInline

```go
eventGatewayParsedRecordTranscodeProtobufSchemaSource := components.CreateEventGatewayParsedRecordTranscodeProtobufSchemaSourceInline(components.EventGatewayParsedRecordTranscodeProtobufSchemaSourceInline{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch eventGatewayParsedRecordTranscodeProtobufSchemaSource.Type {
	case components.EventGatewayParsedRecordTranscodeProtobufSchemaSourceTypeReference:
		// eventGatewayParsedRecordTranscodeProtobufSchemaSource.EventGatewayParsedRecordTranscodeProtobufSchemaSourceReference is populated
	case components.EventGatewayParsedRecordTranscodeProtobufSchemaSourceTypeInline:
		// eventGatewayParsedRecordTranscodeProtobufSchemaSource.EventGatewayParsedRecordTranscodeProtobufSchemaSourceInline is populated
}
```
