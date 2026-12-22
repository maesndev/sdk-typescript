# GetExchangeRatesResponse

List of exchange rates for the authenticated end user's connected target system

## Example Usage

```typescript
import { GetExchangeRatesResponse } from "@maesn/typescript-sdk/models/operations";

let value: GetExchangeRatesResponse = {
  data: [
    {
      id: "<id>",
      currencyFrom: "<value>",
      currencyTo: "<value>",
      rate: 5562.05,
      validFrom: "<value>",
      updatedDate: null,
    },
  ],
  errors: null,
  rawData: {},
};
```

## Fields

| Field                                                                                        | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `meta`                                                                                       | [operations.GetExchangeRatesMeta](../../models/operations/get-exchange-rates-meta.md)        | :heavy_minus_sign:                                                                           | N/A                                                                                          |
| `data`                                                                                       | [models.ExchangeRateResponseDto](../../models/exchange-rate-response-dto.md)[]               | :heavy_check_mark:                                                                           | N/A                                                                                          |
| `errors`                                                                                     | [operations.GetExchangeRatesErrors](../../models/operations/get-exchange-rates-errors.md)    | :heavy_check_mark:                                                                           | N/A                                                                                          |
| `rawData`                                                                                    | [operations.GetExchangeRatesRawData](../../models/operations/get-exchange-rates-raw-data.md) | :heavy_check_mark:                                                                           | N/A                                                                                          |