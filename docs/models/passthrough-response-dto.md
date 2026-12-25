# PassthroughResponseDto

## Example Usage

```typescript
import { PassthroughResponseDto } from "@maesn/typescript-sdk/models";

let value: PassthroughResponseDto = {
  data: {},
  errors: {},
  rawData: {},
  downstreamStatusCode: 200,
};
```

## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            | Example                                                                                |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `meta`                                                                                 | [models.PassthroughResponseDtoMeta](../models/passthrough-response-dto-meta.md)        | :heavy_minus_sign:                                                                     | N/A                                                                                    |                                                                                        |
| `data`                                                                                 | [models.PassthroughResponseDtoData](../models/passthrough-response-dto-data.md)        | :heavy_check_mark:                                                                     | N/A                                                                                    |                                                                                        |
| `errors`                                                                               | [models.PassthroughResponseDtoErrors](../models/passthrough-response-dto-errors.md)    | :heavy_check_mark:                                                                     | N/A                                                                                    |                                                                                        |
| `rawData`                                                                              | [models.PassthroughResponseDtoRawData](../models/passthrough-response-dto-raw-data.md) | :heavy_check_mark:                                                                     | N/A                                                                                    |                                                                                        |
| `downstreamStatusCode`                                                                 | *number*                                                                               | :heavy_minus_sign:                                                                     | HTTP status code returned by the downstream target system                              | 200                                                                                    |