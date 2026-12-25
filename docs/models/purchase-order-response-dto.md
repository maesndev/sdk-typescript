# PurchaseOrderResponseDto

## Example Usage

```typescript
import { PurchaseOrderResponseDto } from "@maesn/typescript-sdk/models";

let value: PurchaseOrderResponseDto = {
  id: null,
  addresses: [
    {},
  ],
  approvalDate: "<value>",
  comment:
    "Andy shoes are designed to keeping in mind durability as well as trends, the most stylish range of shoes & sandals",
  createdDate: "<value>",
  currency: "MXN",
  description: "deserted disappointment which graceful nautical",
  lineItems: [
    {
      id: "<id>",
      itemId: "<id>",
      createdDate: "<value>",
      description: "zen zowie where before anti wearily",
      itemName: "<value>",
      quantity: 7516.64,
      quantityInvoiced: 2665.32,
      quantityReceived: 2394.37,
      taxCode: "<value>",
      taxRatePercentage: 3161.7,
      totalDiscountAmount: 9740.85,
      totalDiscountPercentage: 3615.75,
      totalGrossAmount: 980.25,
      totalNetAmount: 8062.11,
      totalTaxAmount: null,
      unitAmount: 5376.51,
      unitDiscountAmount: 3861.69,
      unitDiscountPercentage: 3634.79,
      unitName: null,
      updatedDate: "<value>",
    },
  ],
  orderDate: "<value>",
  paymentTermId: "<id>",
  reference: null,
  status: "PARTIALLY_FULFILLED",
  supplierId: "<id>",
  totalDiscountAmount: 8308.33,
  totalDiscountPercentage: 9412.82,
  totalGrossAmount: 7209.68,
  totalNetAmount: 1874.11,
  totalTaxAmount: 6712.08,
  updatedDate: "<value>",
};
```

## Fields

| Field                                                                                           | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `id`                                                                                            | *string*                                                                                        | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `addresses`                                                                                     | [models.Address](../models/address.md)[]                                                        | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `approvalDate`                                                                                  | *string*                                                                                        | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `comment`                                                                                       | *string*                                                                                        | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `createdDate`                                                                                   | *string*                                                                                        | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `currency`                                                                                      | [models.PurchaseOrderResponseDtoCurrency](../models/purchase-order-response-dto-currency.md)    | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `description`                                                                                   | *string*                                                                                        | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `lineItems`                                                                                     | [models.PurchaseOrderLineItemResponseDto](../models/purchase-order-line-item-response-dto.md)[] | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `orderDate`                                                                                     | *string*                                                                                        | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `paymentTermId`                                                                                 | *string*                                                                                        | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `reference`                                                                                     | *string*                                                                                        | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `status`                                                                                        | [models.PurchaseOrderResponseDtoStatus](../models/purchase-order-response-dto-status.md)        | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `supplierId`                                                                                    | *string*                                                                                        | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `totalDiscountAmount`                                                                           | *number*                                                                                        | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `totalDiscountPercentage`                                                                       | *number*                                                                                        | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `totalGrossAmount`                                                                              | *number*                                                                                        | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `totalNetAmount`                                                                                | *number*                                                                                        | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `totalTaxAmount`                                                                                | *number*                                                                                        | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `updatedDate`                                                                                   | *string*                                                                                        | :heavy_check_mark:                                                                              | N/A                                                                                             |