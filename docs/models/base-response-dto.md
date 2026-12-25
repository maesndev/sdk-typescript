# BaseResponseDto

## Example Usage

```typescript
import { BaseResponseDto } from "@maesn/typescript-sdk/models";

let value: BaseResponseDto = {
  data: {},
  errors: {},
  rawData: {},
};
```

## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `meta`                                                                   | [models.BaseResponseDtoMeta](../models/base-response-dto-meta.md)        | :heavy_minus_sign:                                                       | N/A                                                                      |
| `data`                                                                   | [models.BaseResponseDtoData](../models/base-response-dto-data.md)        | :heavy_check_mark:                                                       | N/A                                                                      |
| `errors`                                                                 | [models.BaseResponseDtoErrors](../models/base-response-dto-errors.md)    | :heavy_check_mark:                                                       | N/A                                                                      |
| `rawData`                                                                | [models.BaseResponseDtoRawData](../models/base-response-dto-raw-data.md) | :heavy_check_mark:                                                       | N/A                                                                      |