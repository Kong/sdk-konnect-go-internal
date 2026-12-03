# AiProviderModelSnapshotLimit

Model limits


## Fields

| Field                           | Type                            | Required                        | Description                     | Example                         |
| ------------------------------- | ------------------------------- | ------------------------------- | ------------------------------- | ------------------------------- |
| `Context`                       | `*float64`                      | :heavy_check_mark:              | Maximum context window (tokens) | 1000000                         |
| `Input`                         | `*float64`                      | :heavy_check_mark:              | Maximum input tokens            | null                            |
| `Output`                        | `*float64`                      | :heavy_check_mark:              | Maximum output tokens           | 128000                          |