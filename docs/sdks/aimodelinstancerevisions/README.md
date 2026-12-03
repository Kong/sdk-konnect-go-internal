# AIModelInstanceRevisions

## Overview

Revision of an AI Model Instance

### Available Operations

* [GetAiModelInstanceRevision](#getaimodelinstancerevision) - Get AI Model Instance Revision

## GetAiModelInstanceRevision

Returns a single model instance revision.

### Example Usage

<!-- UsageSnippet language="go" operationID="get-ai-model-instance-revision" method="get" path="/v1/models/{modelId}/revisions/{revisionId}" -->
```go
package main

import(
	"context"
	"github.com/Kong/sdk-konnect-go/models/components"
	sdkkonnectgo "github.com/Kong/sdk-konnect-go"
	"log"
)

func main() {
    ctx := context.Background()

    s := sdkkonnectgo.New(
        sdkkonnectgo.WithSecurity(components.Security{
            PersonalAccessToken: sdkkonnectgo.Pointer("<YOUR_BEARER_TOKEN_HERE>"),
        }),
    )

    res, err := s.AIModelInstanceRevisions.GetAiModelInstanceRevision(ctx, "9e7a1c2d-3b4f-4a5e-8c6d-7f8091a2b3c4", "023b61a8-29d7-4a23-acb7-d2a4fbeb21c6")
    if err != nil {
        log.Fatal(err)
    }
    if res.ModelInstanceRevision != nil {
        switch res.ModelInstanceRevision.ModelInstance.Type {
            case components.ModelInstanceSnapshotTypeDirect:
                // res.ModelInstanceRevision.ModelInstance.DirectModelInstanceSnapshot is populated
            case components.ModelInstanceSnapshotTypeVirtual:
                // res.ModelInstanceRevision.ModelInstance.VirtualModelInstanceSnapshot is populated
        }

    }
}
```

### Parameters

| Parameter                                                | Type                                                     | Required                                                 | Description                                              | Example                                                  |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| `ctx`                                                    | [context.Context](https://pkg.go.dev/context#Context)    | :heavy_check_mark:                                       | The context to use for the request.                      |                                                          |
| `modelID`                                                | `string`                                                 | :heavy_check_mark:                                       | The unique identifier of the model instance.             | 9e7a1c2d-3b4f-4a5e-8c6d-7f8091a2b3c4                     |
| `revisionID`                                             | `string`                                                 | :heavy_check_mark:                                       | The unique identifier of the model instance revision.    | 023b61a8-29d7-4a23-acb7-d2a4fbeb21c6                     |
| `opts`                                                   | [][operations.Option](../../models/operations/option.md) | :heavy_minus_sign:                                       | The options for this request.                            |                                                          |

### Response

**[*operations.GetAiModelInstanceRevisionResponse](../../models/operations/getaimodelinstancerevisionresponse.md), error**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| sdkerrors.UnauthorizedError | 401                         | application/problem+json    |
| sdkerrors.ForbiddenError    | 403                         | application/problem+json    |
| sdkerrors.NotFoundError     | 404                         | application/problem+json    |
| sdkerrors.SDKError          | 4XX, 5XX                    | \*/\*                       |