# GetPurchaseOrderLineItemResponse

Purchase order line item record matching the provided ID

## Example Usage

```typescript
import { GetPurchaseOrderLineItemResponse } from "@maesn/typescript-sdk/models/operations";

let value: GetPurchaseOrderLineItemResponse = {
  data: {
    id: null,
    itemId: "<id>",
    createdDate: "<value>",
    description: "potentially if large husk minus gadzooks even aching",
    itemName: "<value>",
    quantity: 4098.93,
    quantityInvoiced: 7154.02,
    quantityReceived: 9442.67,
    taxCode: "<value>",
    taxRatePercentage: 6508.66,
    totalDiscountAmount: 2382.6,
    totalDiscountPercentage: 6533.33,
    totalGrossAmount: 410.1,
    totalNetAmount: 7095.43,
    totalTaxAmount: null,
    unitAmount: 4478.25,
    unitDiscountAmount: 6580.04,
    unitDiscountPercentage: null,
    unitName: "<value>",
    updatedDate: null,
  },
  errors: {},
  rawData: {},
};
```

## Fields

| Field                                                                                                          | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `meta`                                                                                                         | [operations.GetPurchaseOrderLineItemMeta](../../models/operations/get-purchase-order-line-item-meta.md)        | :heavy_minus_sign:                                                                                             | N/A                                                                                                            |
| `data`                                                                                                         | [models.PurchaseOrderLineItemResponseDto](../../models/purchase-order-line-item-response-dto.md)               | :heavy_check_mark:                                                                                             | N/A                                                                                                            |
| `errors`                                                                                                       | [operations.GetPurchaseOrderLineItemErrors](../../models/operations/get-purchase-order-line-item-errors.md)    | :heavy_check_mark:                                                                                             | N/A                                                                                                            |
| `rawData`                                                                                                      | [operations.GetPurchaseOrderLineItemRawData](../../models/operations/get-purchase-order-line-item-raw-data.md) | :heavy_check_mark:                                                                                             | N/A                                                                                                            |