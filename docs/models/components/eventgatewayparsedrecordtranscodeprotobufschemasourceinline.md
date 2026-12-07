# EventGatewayParsedRecordTranscodeProtobufSchemaSourceInline

A Protobuf schema embedded directly in the policy configuration.

**Requires a minimum runtime version of `1.4`**.


## Fields

| Field                                                      | Type                                                       | Required                                                   | Description                                                |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| `Type`                                                     | `string`                                                   | :heavy_check_mark:                                         | N/A                                                        |
| `Inline`                                                   | `string`                                                   | :heavy_check_mark:                                         | The raw schema text to use for the transcoded output data. |
| `MessageName`                                              | `string`                                                   | :heavy_check_mark:                                         | Fully-qualified protobuf message name.                     |