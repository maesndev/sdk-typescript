# GetPaymentMethodsResponse

List of payment methods for the authenticated end user's connected target system

## Example Usage

```typescript
import { GetPaymentMethodsResponse } from "@maesn/typescript-sdk/models/operations";

let value: GetPaymentMethodsResponse = {
  data: [],
  errors: {},
  rawData: {},
};
```

## Fields

| Field                                                                                          | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `meta`                                                                                         | [operations.GetPaymentMethodsMeta](../../models/operations/get-payment-methods-meta.md)        | :heavy_minus_sign:                                                                             | N/A                                                                                            |
| `data`                                                                                         | [models.PaymentMethodResponseDto](../../models/payment-method-response-dto.md)[]               | :heavy_check_mark:                                                                             | N/A                                                                                            |
| `errors`                                                                                       | [operations.GetPaymentMethodsErrors](../../models/operations/get-payment-methods-errors.md)    | :heavy_check_mark:                                                                             | N/A                                                                                            |
| `rawData`                                                                                      | [operations.GetPaymentMethodsRawData](../../models/operations/get-payment-methods-raw-data.md) | :heavy_check_mark:                                                                             | N/A                                                                                            |