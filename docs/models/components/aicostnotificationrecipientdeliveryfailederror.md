# AICostNotificationRecipientDeliveryFailedError

Why the delivery failed.

## Example Usage

```go
import (
	"github.com/Kong/sdk-konnect-go/models/components"
)

value := components.AICostNotificationRecipientDeliveryFailedErrorNotAUser

// Open enum: custom values can be created with a direct type cast
custom := components.AICostNotificationRecipientDeliveryFailedError("custom_value")
```


## Values

| Name                                                                  | Value                                                                 |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `AICostNotificationRecipientDeliveryFailedErrorNotAUser`              | not_a_user                                                            |
| `AICostNotificationRecipientDeliveryFailedErrorNoEmailAddress`        | no_email_address                                                      |
| `AICostNotificationRecipientDeliveryFailedErrorNoTeamManager`         | no_team_manager                                                       |
| `AICostNotificationRecipientDeliveryFailedErrorRecipientLookupFailed` | recipient_lookup_failed                                               |
| `AICostNotificationRecipientDeliveryFailedErrorMailboxPublishFailed`  | mailbox_publish_failed                                                |
| `AICostNotificationRecipientDeliveryFailedErrorEmailRenderFailed`     | email_render_failed                                                   |
| `AICostNotificationRecipientDeliveryFailedErrorTransportError`        | transport_error                                                       |
| `AICostNotificationRecipientDeliveryFailedErrorAttemptsExhausted`     | attempts_exhausted                                                    |