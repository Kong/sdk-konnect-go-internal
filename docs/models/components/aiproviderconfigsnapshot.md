# AiProviderConfigSnapshot

The configuration schema of a provider.


## Fields

| Field                                                                                                       | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `Type`                                                                                                      | `string`                                                                                                    | :heavy_check_mark:                                                                                          | The type of the provider configuration.                                                                     |
| `Schema`                                                                                                    | map[string][components.ProviderConfigFieldSnapshot](../../models/components/providerconfigfieldsnapshot.md) | :heavy_check_mark:                                                                                          | The configuration fields a provider account must supply.                                                    |