# KongStargateConfigAuth

Stargate auth, with a reference to the Stargate key Konnect generated for the account.


## Fields

| Field                                                                                                      | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `Type`                                                                                                     | `string`                                                                                                   | :heavy_check_mark:                                                                                         | The auth type.                                                                                             |
| `Config`                                                                                                   | [components.KongStargateConfigAuthAuthConfig](../../models/components/kongstargateconfigauthauthconfig.md) | :heavy_check_mark:                                                                                         | The Stargate auth settings.                                                                                |