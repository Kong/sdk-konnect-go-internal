# UpstreamConfigFieldSchemaSnapshot


## Fields

| Field                                                       | Type                                                        | Required                                                    | Description                                                 |
| ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| `DisplayName`                                               | `string`                                                    | :heavy_check_mark:                                          | User friendly name of the configuration field.              |
| `Description`                                               | `string`                                                    | :heavy_check_mark:                                          | Brief description of the configuration field.               |
| `Required`                                                  | `bool`                                                      | :heavy_check_mark:                                          | Denotes whether the config field is a required value.       |
| `Enum`                                                      | []`string`                                                  | :heavy_minus_sign:                                          | The allowed values; an account's value must be one of them. |