# Khana POS API Documentation

This documentation provides a comprehensive overview of the Khana POS REST API, designed to be used by a React Native application for waiters.

## Base URL

The base URL for all API endpoints is `http://<your_server_address>:<port>`. The default port is configured in the `TerminalConfig.getKhapaApiPORT()` setting.

## Authentication

The API uses Basic Authentication for protected endpoints. The `UserAuthenticationFilter` class handles the authentication process. To access protected resources, you must include an `Authorization` header with the value `Basic <credentials>`, where `<credentials>` is a Base64-encoded string of `username:password`.

**Example:**

```
Authorization: Basic S2hhbmE6MjAyMA==
```

This corresponds to the username `Khana` and password `2020`.

---

## Discovered Enum Values

Based on an analysis of the decompiled server code, the following integer values are used for various query parameters.

### `saveType` (`TicketSaveType` enum)

| Value | Name  | Description                                   |
| ----- | ----- | --------------------------------------------- |
| `0` | SALDO | Saves the ticket without closing it.          |
| `1` | CLOSE | Closes the ticket and processes payment.      |
| `2` | ZWS   | Prints an intermediate receipt (Zwischenbon). |

### `paymentType` (`PaymentType` enum)

| Value | Name     | Description     |
| ----- | -------- | --------------- |
| `0` | CASH     | Cash payment    |
| `1` | CARD     | Card payment    |
| `2` | ONLINE   | Online payment  |
| `3` | GUTSHEIN | Voucher payment |
| `4` | DEBITOR  | Debtor payment  |
| `5` | PAYPAL   | PayPal payment  |

### `sourceType` (for Online Orders)

| Value | Name          | Description              |
| ----- | ------------- | ------------------------ |
| `1` | FOOD_BEE      | Order from Food Bee      |
| `2` | KHANA_EXPRESS | Order from Khana Express |
| `3` | LIEFERANDO    | Order from Lieferando    |
| `4` | WEBSITE       | Order from the website   |
| `5` | EATURA        | Order from Eatura        |
| `6` | FRISCHERGEHTS | Order from FrischerGehts |
| Other | POS           | Order created at the POS |

### `ticketType` (for Online Orders)

| Value | Name          | Description                |
| ----- | ------------- | -------------------------- |
| `0` | HOME_DELIVERY | The order is for delivery. |
| Other | PICKUP        | The order is for pickup.   |

---

## Data Structures

### `TicketResponse`

| Field            | Type       | Description                                         |
| ---------------- | ---------- | --------------------------------------------------- |
| `succesFull`   | boolean    | Whether the request was successful.                 |
| `id`           | integer    | The ID of the ticket.                               |
| `errorMsg`     | String     | An error message if the request was not successful. |
| `modifiedTime` | Date       | The time the ticket was last modified.              |
| `ticket`       | `Ticket` | The ticket object.                                  |

### `ShopTable`

| Field           | Type    | Description                                      |
| --------------- | ------- | ------------------------------------------------ |
| `id`          | integer | The unique ID of the table.                      |
| `number`      | String  | The table number.                                |
| `x`           | integer | The x-coordinate of the table on the floor plan. |
| `y`           | integer | The y-coordinate of the table on the floor plan. |
| `floor`       | integer | The floor number.                                |
| `occupied`    | boolean | Whether the table is occupied.                   |
| `username`    | String  | The name of the user who has the table.          |
| `tablename`   | String  | The name of the table.                           |
| `totalAmount` | double  | The total amount of the ticket on the table.     |
| `userId`      | integer | The ID of the user who has the table.            |
| `tickettype`  | String  | The type of ticket on the table.                 |
| `booked`      | boolean | Whether the table is booked.                     |
| `splitted`    | boolean | Whether the table has been split.                |
| `name`        | String  | The name of the table.                           |
| `description` | String  | The description of the table.                    |
| `capacity`    | integer | The capacity of the table.                       |

### `FrischerGehtsRestOrder`

| Field     | Type      | Description        |
| --------- | --------- | ------------------ |
| `Order` | `Order` | The order details. |

### `Order`

| Field               | Type                | Description                      |
| ------------------- | ------------------- | -------------------------------- |
| `Customer`        | `Customer`        | The customer details.            |
| `deliveryAddress` | `DeliveryAddress` | The delivery address details.    |
| `deliveryCost`    | String              | The cost of delivery.            |
| `deliveryTime`    | String              | The estimated delivery time.     |
| `deliveryType`    | String              | The type of delivery.            |
| `orderId`         | String              | The unique ID of the order.      |
| `orderPlaceDate`  | String              | The date the order was placed.   |
| `paymentMethod`   | String              | The payment method used.         |
| `products`        | List<`Product`>   | A list of products in the order. |
| `sender`          | String              | The sender of the order.         |
| `totalAmount`     | String              | The total amount of the order.   |

### `Customer`

| Field          | Type   | Description                             |
| -------------- | ------ | --------------------------------------- |
| `comment`    | String | Additional comments from the customer.  |
| `customerId` | String | The unique ID of the customer.          |
| `name`       | String | The name of the customer.               |
| `phoneNo`    | String | The phone number of the customer.       |
| `street`     | String | The street of the customer's address.   |
| `firmName`   | String | The firm name of the customer.          |
| `zip`        | String | The zip code of the customer's address. |

### `DeliveryAddress`

| Field      | Type   | Description                           |
| ---------- | ------ | ------------------------------------- |
| `city`   | String | The city of the delivery address.     |
| `street` | String | The street of the delivery address.   |
| `zip`    | String | The zip code of the delivery address. |

### `Product`

| Field                    | Type          | Description                             |
| ------------------------ | ------------- | --------------------------------------- |
| `beverage`             | String        | Whether the product is a beverage.      |
| `cookingIns`           | String        | Cooking instructions for the product.   |
| `count`                | String        | The quantity of the product.            |
| `isCookingInstruction` | String        | Whether there are cooking instructions. |
| `itemId`               | String        | The unique ID of the product item.      |
| `name`                 | String        | The name of the product.                |
| `price`                | String        | The price of the product.               |
| `unitPrice`            | String        | The unit price of the product.          |
| `sub`                  | List<`Sub`> | A list of sub-products or modifiers.    |

### `VirtualPrinter`

| Field    | Type    | Description                           |
| -------- | ------- | ------------------------------------- |
| `id`   | integer | The unique ID of the virtual printer. |
| `name` | String  | The name of the virtual printer.      |

### `Recepie`

| Field            | Type         | Description                               |
| ---------------- | ------------ | ----------------------------------------- |
| `id`           | integer      | The unique ID of the recipe.              |
| `menuItem`     | `MenuItem` | The menu item associated with the recipe. |
| `recepieItems` | Set          | A set of recipe items.                    |

### `MenuItemQuantity`

| Field        | Type    | Description                              |
| ------------ | ------- | ---------------------------------------- |
| `id`       | integer | The unique ID of the menu item quantity. |
| `name`     | String  | The name of the quantity.                |
| `quantity` | double  | The quantity value.                      |

### `MenuItemPrice`

| Field     | Type    | Description                           |
| --------- | ------- | ------------------------------------- |
| `id`    | integer | The unique ID of the menu item price. |
| `name`  | String  | The name of the price.                |
| `price` | double  | The price value.                      |

### `MenuItemModifierGroup`

| Field             | Type                  | Description                                       |
| ----------------- | --------------------- | ------------------------------------------------- |
| `id`            | integer               | The unique ID of the menu item modifier group.    |
| `modifiedTime`  | Date                  | The last modified time of the group.              |
| `minQuantity`   | integer               | The minimum quantity for modifiers in this group. |
| `maxQuantity`   | integer               | The maximum quantity for modifiers in this group. |
| `modifierGroup` | `MenuModifierGroup` | The associated menu modifier group.               |

### `UserType`

| Field           | Type    | Description                              |
| --------------- | ------- | ---------------------------------------- |
| `id`          | integer | The unique ID of the user type.          |
| `name`        | String  | The name of the user type.               |
| `permissions` | Set     | A set of permissions for this user type. |

### `Sub`

| Field         | Type   | Description                     |
| ------------- | ------ | ------------------------------- |
| `unitPrice` | String | The unit price of the sub-item. |
| `price`     | String | The price of the sub-item.      |
| `count`     | String | The quantity of the sub-item.   |
| `itemId`    | String | The unique ID of the sub-item.  |
| `name`      | String | The name of the sub-item.       |

### `Transaction`

| Field                      | Type                | Description                                           |
| -------------------------- | ------------------- | ----------------------------------------------------- |
| `id`                     | integer             | The unique ID of the transaction.                     |
| `modifiedTime`           | Date                | The last modified time of the transaction.            |
| `transactionTime`        | Date                | The time of the transaction.                          |
| `amount`                 | double              | The amount of the transaction.                        |
| `tipsAmount`             | double              | The tips amount.                                      |
| `tenderAmount`           | double              | The tender amount.                                    |
| `transactionType`        | String              | The type of transaction (e.g.,`CREDIT`, `DEBIT`). |
| `paymentType`            | String              | The payment type.                                     |
| `captured`               | boolean             | Whether the transaction was captured.                 |
| `authorizable`           | boolean             | Whether the transaction is authorizable.              |
| `cardTrack`              | String              | The card track data.                                  |
| `cardNumber`             | String              | The card number.                                      |
| `cardAuthCode`           | String              | The card authorization code.                          |
| `cardType`               | String              | The card type.                                        |
| `cardTransactionId`      | String              | The card transaction ID.                              |
| `cardMerchantGateway`    | String              | The card merchant gateway.                            |
| `cardExpiryMonth`        | String              | The card expiry month.                                |
| `cardExpiryYear`         | String              | The card expiry year.                                 |
| `cardReader`             | String              | The card reader used.                                 |
| `giftCertNumber`         | String              | The gift certificate number.                          |
| `giftCertFaceValue`      | double              | The face value of the gift certificate.               |
| `giftCertPaidAmount`     | double              | The paid amount of the gift certificate.              |
| `giftCertCashBackAmount` | double              | The cash back amount of the gift certificate.         |
| `drawerResetted`         | boolean             | Whether the cash drawer was reset.                    |
| `note`                   | String              | A note for the transaction.                           |
| `terminal`               | `Terminal`        | The terminal where the transaction occurred.          |
| `ticket`                 | `Ticket`          | The ticket associated with the transaction.           |
| `user`                   | `User`            | The user who performed the transaction.               |
| `reason`                 | `PayoutReason`    | The reason for payout.                                |
| `recepient`              | `PayoutRecepient` | The recipient of the payout.                          |
| `properties`             | Map                 | Additional properties for the transaction.            |

### `Terminal`

| Field              | Type    | Description                             |
| ------------------ | ------- | --------------------------------------- |
| `id`             | integer | The unique ID of the terminal.          |
| `modifiedTime`   | Date    | The last modified time of the terminal. |
| `name`           | String  | The name of the terminal.               |
| `openingBalance` | double  | The opening balance of the terminal.    |
| `currentBalance` | double  | The current balance of the terminal.    |

### `Gratuity`

| Field            | Type         | Description                                  |
| ---------------- | ------------ | -------------------------------------------- |
| `id`           | integer      | The unique ID of the gratuity.               |
| `modifiedTime` | Date         | The last modified time of the gratuity.      |
| `amount`       | double       | The amount of the gratuity.                  |
| `paid`         | boolean      | Whether the gratuity has been paid.          |
| `ticket`       | `Ticket`   | The ticket associated with the gratuity.     |
| `owner`        | `User`     | The user who owns the gratuity.              |
| `terminal`     | `Terminal` | The terminal where the gratuity was created. |

### `Pager`

| Field           | Type    | Description                  |
| --------------- | ------- | ---------------------------- |
| `id`          | integer | The unique ID of the pager.  |
| `pagerNumber` | integer | The pager number.            |
| `active`      | boolean | Whether the pager is active. |

### `Shift`

| Field           | Type    | Description                              |
| --------------- | ------- | ---------------------------------------- |
| `id`          | integer | The unique ID of the shift.              |
| `name`        | String  | The name of the shift.                   |
| `startTime`   | Date    | The start time of the shift.             |
| `endTime`     | Date    | The end time of the shift.               |
| `shiftLength` | long    | The length of the shift in milliseconds. |

### `Tax`

| Field                      | Type    | Description                                      |
| -------------------------- | ------- | ------------------------------------------------ |
| `id`                     | integer | The unique ID of the tax.                        |
| `name`                   | String  | The name of the tax.                             |
| `rate`                   | double  | The tax rate.                                    |
| `rateEffectiveStartDate` | Date    | The start date for the tax rate to be effective. |
| `rateEffectiveEndDate`   | Date    | The end date for the tax rate to be effective.   |

### `WlanList`

| Field        | Type    | Description                        |
| ------------ | ------- | ---------------------------------- |
| `id`       | integer | The unique ID of the WLAN entry.   |
| `name`     | String  | The name of the WLAN network.      |
| `password` | String  | The password for the WLAN network. |

### `AndroidClientInfo`

| Field          | Type    | Description                         |
| -------------- | ------- | ----------------------------------- |
| `id`         | integer | The unique ID of the client.        |
| `clientIp`   | String  | The IP address of the client.       |
| `clientPort` | String  | The port of the client.             |
| `clientId`   | String  | The ID of the client.               |
| `activeDate` | Date    | The last active date of the client. |
| `aliasName`  | String  | The alias name of the client.       |

### `AliveKeeper`

| Field       | Type    | Description                       |
| ----------- | ------- | --------------------------------- |
| `success` | boolean | Indicates if the server is alive. |

### `CookingInstruction`

| Field           | Type    | Description                                 |
| --------------- | ------- | ------------------------------------------- |
| `id`          | integer | The unique ID of the cooking instruction.   |
| `description` | String  | The description of the cooking instruction. |
| `type`        | boolean | The type of the cooking instruction.        |

### `CouponAndDiscount`

| Field           | Type    | Description                                                                      |
| --------------- | ------- | -------------------------------------------------------------------------------- |
| `id`          | integer | The unique ID of the coupon or discount.                                         |
| `name`        | String  | The name of the coupon or discount.                                              |
| `type`        | integer | The type of coupon or discount (e.g.,`FREE_AMOUNT`, `PERCENTAGE_PER_ORDER`). |
| `value`       | double  | The value of the coupon or discount.                                             |
| `expiryDate`  | Date    | The expiry date of the coupon or discount.                                       |
| `disabled`    | boolean | Whether the coupon or discount is disabled.                                      |
| `neverExpire` | boolean | Whether the coupon or discount never expires.                                    |

### `DeviceInfoResponse`

| Field           | Type    | Description                         |
| --------------- | ------- | ----------------------------------- |
| `success`     | boolean | Whether the request was successful. |
| `message`     | String  | A message regarding the request.    |
| `deviceInfos` | List    | A list of `DeviceInfo` objects.   |

### `DeviceInfo`

| Field            | Type    | Description                            |
| ---------------- | ------- | -------------------------------------- |
| `id`           | integer | The unique ID of the device.           |
| `createDate`   | Date    | The creation date of the device info.  |
| `deviceInfo`   | String  | General device information.            |
| `name`         | String  | The name of the device.                |
| `OStype`       | String  | The operating system type.             |
| `deviceType`   | String  | The type of device.                    |
| `manufacturer` | String  | The manufacturer of the device.        |
| `memory`       | String  | The memory of the device.              |
| `processor`    | String  | The processor of the device.           |
| `diskSpace`    | String  | The disk space of the device.          |
| `ipAddress`    | String  | The IP address of the device.          |
| `connectivity` | String  | The connectivity status of the device. |

### `Gutschein`

| Field              | Type    | Description                                    |
| ------------------ | ------- | ---------------------------------------------- |
| `id`             | integer | The unique ID of the voucher.                  |
| `expiryDate`     | Date    | The expiry date of the voucher.                |
| `createdDate`    | Date    | The creation date of the voucher.              |
| `value`          | double  | The value of the voucher.                      |
| `splittedAmount` | double  | The amount of the voucher that has been split. |
| `barcode`        | String  | The barcode of the voucher.                    |
| `createdBy`      | String  | The user who created the voucher.              |
| `unlimited`      | boolean | Whether the voucher is unlimited.              |
| `closed`         | boolean | Whether the voucher is closed.                 |
| `splitted`       | boolean | Whether the voucher has been split.            |
| `count`          | integer | The count of the voucher.                      |
| `name`           | String  | The name of the voucher.                       |
| `rechnungNr`     | String  | The invoice number of the voucher.             |

### `KitchenMessage`

| Field           | Type    | Description                             |
| --------------- | ------- | --------------------------------------- |
| `id`          | integer | The unique ID of the kitchen message.   |
| `description` | String  | The description of the kitchen message. |
| `type`        | boolean | The type of the kitchen message.        |

### `MenuCategory`

| Field              | Type    | Description                                                     |
| ------------------ | ------- | --------------------------------------------------------------- |
| `id`             | integer | The unique ID of the menu category.                             |
| `name`           | String  | The name of the menu category.                                  |
| `modifiedTime`   | Date    | The last modified time of the category.                         |
| `beverage`       | boolean | Whether the category is for beverages.                          |
| `zutaten`        | boolean | Whether the category is for ingredients.                        |
| `type`           | String  | The type of the category (e.g.,`DINE_IN`, `HOME_DELIVERY`). |
| `bon`            | integer | The receipt number for the category.                            |
| `categoryid`     | integer | The category ID.                                                |
| `sishaa`         | boolean | Whether the category is for shisha.                             |
| `kitchenPrint`   | boolean | Whether to print to the kitchen for this category.              |
| `visible`        | boolean | Whether the category is visible.                                |
| `shop`           | String  | The shop associated with the category.                          |
| `timeslotone`    | String  | The time slot for the category.                                 |
| `suffix`         | String  | The suffix for the category.                                    |
| `prefix`         | String  | The prefix for the category.                                    |
| `discount`       | boolean | Whether discount is enabled for the category.                   |
| `discountrate`   | double  | The discount rate for the category.                             |
| `discounttype`   | String  | The discount type for the category.                             |
| `lieferandoName` | String  | The Lieferando name for the category.                           |
| `menuGroups`     | Set     | A set of menu groups in this category.                          |
| `menuGroupList`  | List    | A list of menu groups in this category.                         |
| `extraPrinter`   | String  | Extra printer for the category.                                 |
| `extraPrinter1`  | String  | Extra printer 1 for the category.                               |
| `extraPrinter2`  | String  | Extra printer 2 for the category.                               |
| `extraPrinter3`  | String  | Extra printer 3 for the category.                               |
| `extraPrinter4`  | String  | Extra printer 4 for the category.                               |

### `MenuGroup`

| Field            | Type             | Description                              |
| ---------------- | ---------------- | ---------------------------------------- |
| `id`           | integer          | The unique ID of the menu group.         |
| `name`         | String           | The name of the menu group.              |
| `parent`       | `MenuCategory` | The menu category this group belongs to. |
| `visible`      | boolean          | Whether the menu group is visible.       |
| `link`         | String           | A link associated with the menu group.   |
| `groupid`      | integer          | The group ID.                            |
| `gaeng`        | integer          | The course number.                       |
| `price`        | double           | The price of the menu group.             |
| `bon`          | integer          | The receipt number.                      |
| `bonGrpEnable` | boolean          | Whether the receipt group is enabled.    |
| `image`        | byte[]           | The image of the menu group.             |

### `MenuItem`

Each menu item has two variants in the system - one for in-house consumption and one for out-of-house (delivery/takeout) with different tax rates.

| Field                     | Type               | Description                                                                        |
| ------------------------- | ------------------ | ---------------------------------------------------------------------------------- |
| `id`                    | integer            | The unique ID of this specific menu item variant.                                  |
| `itemId`                | String             | The shared item ID between in-house and out-of-house variants of the same product. |
| `name`                  | String             | The name of the menu item.                                                         |
| `buyPrice`              | double             | The buying price of the menu item.                                                 |
| `price`                 | double             | The selling price of the menu item.                                                |
| `barcode`               | String             | The barcode of the menu item.                                                      |
| `parent`                | `MenuGroup`      | The menu group this item belongs to.                                               |
| `visible`               | boolean            | Whether the menu item is visible.                                                  |
| `showImageOnly`         | boolean            | Whether to show only the image of the menu item.                                   |
| `discountRate`          | double             | The discount rate for the menu item.                                               |
| `tax`                   | `Tax`            | The tax associated with the menu item (7% for out-of-house, 19% for in-house).     |
| `recepie`               | `Recepie`        | The recipe for the menu item.                                                      |
| `virtualPrinter`        | `VirtualPrinter` | The virtual printer for the menu item.                                             |
| `quickitem`             | boolean            | Whether the menu item is a quick item.                                             |
| `itemScId`              | String             | The item's SC ID.                                                                  |
| `warenGroup`            | integer            | The Waren group of the menu item.                                                  |
| `beverage`              | boolean            | Whether the menu item is a beverage.                                               |
| `bar_druck`             | boolean            | Whether to print the item at the bar.                                              |
| `ausserhaus`            | boolean            | Whether this variant is for out-of-house consumption (true) or in-house (false).   |
| `menuItemModiferGroups` | List               | A list of modifier groups for the menu item.                                       |
| `shifts`                | List               | A list of shifts for the menu item.                                                |
| `menuitemprice`         | List               | A list of prices for the menu item.                                                |
| `menuitemquantity`      | List               | A list of quantities for the menu item.                                            |

#### MenuItem Variants

For each product in the menu, there are two `MenuItem` entries with the same `itemId`:

1. **In-house variant** (`ausserhaus: false`) - Uses 19% tax rate
2. **Out-of-house variant** (`ausserhaus: true`) - Uses 7% tax rate

When displaying menu items in the UI, these variants should be grouped together and presented as a single item, with the appropriate variant selected based on the order type (dine-in vs. delivery/takeout).

Example:

```json
[
  {
    "id": 1690,
    "itemId": "1",
    "name": "Tomatensuppe 1",
    "price": 5.5,
    "ausserhaus": true,
    "tax": {
      "rate": 7.0,
      "name": "LIEFERUNG"
    }
  },
  {
    "id": 1167,
    "itemId": "1",
    "name": "Tomatensuppe 1",
    "price": 5.5,
    "ausserhaus": false,
    "tax": {
      "rate": 19.0,
      "name": "IM HAUS"
    }
  }
]
```

### `ShopFloor`

| Field        | Type    | Description                               |
| ------------ | ------- | ----------------------------------------- |
| `id`       | integer | The unique ID of the floor.               |
| `name`     | String  | The name of the floor.                    |
| `Pickup`   | boolean | Whether the floor is for pickup orders.   |
| `Delivery` | boolean | Whether the floor is for delivery orders. |

### `User`

| Field                    | Type         | Description                                      |
| ------------------------ | ------------ | ------------------------------------------------ |
| `autoId`               | integer      | The auto-generated ID of the user.               |
| `userId`               | integer      | The user's ID.                                   |
| `password`             | String       | The user's password.                             |
| `secondpassword`       | String       | The user's second password.                      |
| `addimatpassword`      | String       | The user's Addimat password.                     |
| `applicableDiscount`   | integer      | The discount percentage the user can apply.      |
| `firstName`            | String       | The user's first name.                           |
| `lastName`             | String       | The user's last name.                            |
| `aliasName`            | String       | The user's alias name.                           |
| `ssn`                  | String       | The user's social security number.               |
| `costPerHour`          | double       | The user's cost per hour.                        |
| `clockedIn`            | boolean      | Whether the user is clocked in.                  |
| `lastClockInTime`      | Date         | The last time the user clocked in.               |
| `phoneNo`              | String       | The user's phone number.                         |
| `driver`               | boolean      | Whether the user is a driver.                    |
| `availableForDelivery` | boolean      | Whether the user is available for delivery.      |
| `image`                | byte[]       | The user's image.                                |
| `currentShift`         | `Shift`    | The user's current shift.                        |
| `currentTerminal`      | `Terminal` | The user's current terminal.                     |
| `type`                 | `UserType` | The user's type (e.g.,`MANAGER`, `CASHIER`). |
| `onetimereport`        | boolean      | Whether the user has a one-time report.          |
| `shopTable`            | String       | The user's shop table.                           |
| `cardAmount`           | double       | The user's card amount.                          |
| `barAmount`            | double       | The user's bar amount.                           |
| `smartShankWaiterId`   | integer      | The user's Smart Shank waiter ID.                |

### `Ticket`

| Field                       | Type         | Description                                                           |
| --------------------------- | ------------ | --------------------------------------------------------------------- |
| `id`                      | integer      | The unique ID of the ticket.                                          |
| `ticketid`                | integer      | The ticket number.                                                    |
| `parentTicketId`          | integer      | The ID of the parent ticket if this is a split ticket.                |
| `createDate`              | Date         | The date and time the ticket was created.                             |
| `closingDate`             | Date         | The date and time the ticket was closed.                              |
| `activeDate`              | Date         | The date and time the ticket was last active.                         |
| `receivedTime`            | Date         | The date and time the order was received.                             |
| `modifiedTime`            | Date         | The date and time the ticket was last modified.                       |
| `creationHour`            | integer      | The hour of the day the ticket was created.                           |
| `paid`                    | boolean      | Whether the ticket has been paid.                                     |
| `soldGutschein`           | boolean      | Whether a voucher was sold with this ticket.                          |
| `printed`                 | boolean      | Whether the ticket has been printed.                                  |
| `voided`                  | boolean      | Whether the ticket has been voided.                                   |
| `splitPayment`            | boolean      | Whether the payment was split.                                        |
| `gutscheinHausbon`        | boolean      | Whether a house voucher was used.                                     |
| `closed`                  | boolean      | Whether the ticket is closed.                                         |
| `tseExport`               | boolean      | Whether the ticket has been exported to the TSE.                      |
| `discountAmount`          | double       | The total discount amount.                                            |
| `deliveryCost`            | double       | The cost of delivery.                                                 |
| `taxAmount`               | double       | The total tax amount.                                                 |
| `nettoAmount`             | double       | The net amount.                                                       |
| `totalAmount`             | double       | The total amount of the ticket.                                       |
| `tipAmount`               | double       | The tip amount.                                                       |
| `cardAmount`              | double       | The amount paid by card.                                              |
| `numberOfGuests`          | integer      | The number of guests.                                                 |
| `ticketType`              | String       | The type of ticket (e.g.,`DINE_IN`, `HOME_DELIVERY`, `PICKUP`). |
| `cashPayment`             | boolean      | Whether the payment was made in cash.                                 |
| `gutscheinPayment`        | boolean      | Whether the payment was made with a voucher.                          |
| `onlinePayment`           | boolean      | Whether the payment was made online.                                  |
| `debitorPayment`          | boolean      | Whether the payment was made by a debtor.                             |
| `deletedItems`            | List         | A list of items that have been deleted from the ticket.               |
| `onlineBarPayment`        | boolean      | Whether the payment was made online at the bar.                       |
| `tableNumbers`            | String       | The table numbers associated with the ticket.                         |
| `barcode`                 | String       | The barcode of the ticket.                                            |
| `split`                   | boolean      | Whether the ticket has been split.                                    |
| `cardpaymenttype`         | integer      | The type of card payment.                                             |
| `discountAtSpeisen`       | boolean      | Whether the discount is applied to food items only.                   |
| `stornoreason`            | String       | The reason for cancellation.                                          |
| `IsEditedonAnotherDevice` | boolean      | Whether the ticket is being edited on another device.                 |
| `deviceId`                | String       | The ID of the device that created the ticket.                         |
| `zwsCount`                | integer      | The number of times the ZWS has been printed.                         |
| `discountType`            | integer      | The type of discount.                                                 |
| `discountId`              | integer      | The ID of the discount.                                               |
| `driverTime`              | String       | The time the driver was assigned.                                     |
| `ticketSource`            | String       | The source of the ticket (e.g.,`POS`, `LIEFERANDO`).              |
| `tableName`               | String       | The name of the table.                                                |
| `gdpduid`                 | integer      | The GDPDU ID.                                                         |
| `deliveryDate`            | Date         | The date of delivery.                                                 |
| `lieferbarcodeid`         | integer      | The delivery barcode ID.                                              |
| `voidReason`              | String       | The reason for voiding the ticket.                                    |
| `wasted`                  | boolean      | Whether the ticket was wasted.                                        |
| `refunded`                | boolean      | Whether the ticket was refunded.                                      |
| `drawerResetted`          | boolean      | Whether the cash drawer has been reset.                               |
| `subtotalAmount`          | double       | The subtotal amount.                                                  |
| `gutschrift`              | double       | The credit amount.                                                    |
| `minOrder`                | double       | The minimum order amount.                                             |
| `paidAmount`              | double       | The amount paid.                                                      |
| `priceIncludesTax`        | boolean      | Whether the total price includes tax.                                 |
| `deletedItemsCount`       | integer      | The number of deleted items.                                          |
| `deletedItemsAmount`      | double       | The total amount of deleted items.                                    |
| `movedItemsCount`         | integer      | The number of moved items.                                            |
| `movedItemsAmount`        | double       | The total amount of moved items.                                      |
| `dueAmount`               | double       | The amount due.                                                       |
| `advanceAmount`           | double       | The advance payment amount.                                           |
| `status`                  | String       | The status of the ticket.                                             |
| `deliveryTime`            | String       | The time of delivery.                                                 |
| `taxExempt`               | boolean      | Whether the ticket is tax-exempt.                                     |
| `changesAvailable`        | boolean      | Whether changes are available for the ticket.                         |
| `reOpened`                | boolean      | Whether the ticket has been reopened.                                 |
| `serviceCharge`           | double       | The service charge.                                                   |
| `deliveryCharge`          | double       | The delivery charge.                                                  |
| `deliveryAddress`         | String       | The delivery address.                                                 |
| `deliveryService`         | String       | The delivery service.                                                 |
| `customerWillPickup`      | boolean      | Whether the customer will pick up the order.                          |
| `extraDeliveryInfo`       | String       | Extra information for delivery.                                       |
| `onlineOrderId`           | String       | The online order ID.                                                  |
| `readybonprint`           | boolean      | Whether the receipt is ready to be printed.                           |
| `tabprint`                | boolean      | Whether the tab has been printed.                                     |
| `bewirt`                  | boolean      | Whether the ticket is for entertainment purposes.                     |
| `debitorPaid`             | boolean      | Whether the debtor has paid.                                          |
| `dayliefernummer`         | String       | The daily delivery number.                                            |
| `daylieferproperty`       | String       | The daily delivery property.                                          |
| `dailylieferid`           | String       | The daily delivery ID.                                                |
| `zimmerNummer`            | String       | The room number.                                                      |
| `salesid`                 | integer      | The sales ID.                                                         |
| `customerId`              | String       | The customer ID.                                                      |
| `owner`                   | `User`     | The user who owns the ticket.                                         |
| `voidedBy`                | `User`     | The user who voided the ticket.                                       |
| `shift`                   | `Shift`    | The shift during which the ticket was created.                        |
| `pager`                   | `Pager`    | The pager associated with the ticket.                                 |
| `assignedDriver`          | `User`     | The driver assigned to the ticket.                                    |
| `gratuity`                | `Gratuity` | The gratuity information.                                             |
| `terminal`                | `Terminal` | The terminal where the ticket was created.                            |
| `properties`              | Map          | A map of additional properties.                                       |
| `transactions`            | Set          | A set of transactions associated with the ticket.                     |
| `ticketItems`             | List         | A list of items in the ticket.                                        |
| `couponAndDiscounts`      | List         | A list of coupons and discounts applied to the ticket.                |
| `tables`                  | Set          | A set of tables associated with the ticket.                           |
| `tseClientId`             | String       | The TSE client ID.                                                    |
| `tseTxRevisionNr`         | String       | The TSE transaction revision number.                                  |
| `tseReceiptTxId`          | String       | The TSE receipt transaction ID.                                       |
| `tseReceiptTxRevisionNr`  | String       | The TSE receipt transaction revision number.                          |
| `tseReceiptDataId`        | integer      | The TSE receipt data ID.                                              |

### `TicketItem`

| Field                                         | Type               | Description                                         |
| --------------------------------------------- | ------------------ | --------------------------------------------------- |
| `id`                                        | integer            | The unique ID of the ticket item.                   |
| `itemId`                                    | integer            | The ID of the menu item.                            |
| `menuItemId`                                | integer            | The ID of the menu item.                            |
| `menuitemInternalId`                        | String             | Internal ID of the menu item.                       |
| `name`                                      | String             | The name of the item.                               |
| `groupName`                                 | String             | The name of the menu group.                         |
| `categoryName`                              | String             | The name of the menu category.                      |
| `unitPrice`                                 | double             | The price for a single unit of the item.            |
| `itemCount`                                 | integer            | The number of units of this item.                   |
| `taxRate`                                   | double             | The tax rate applied to this item.                  |
| `beverage`                                  | boolean            | Whether the item is a beverage.                     |
| `bon`                                       | integer            | The receipt number.                                 |
| `gaeng`                                     | integer            | The course number.                                  |
| `stornoreason`                              | String             | The reason for cancellation (if any).               |
| `tableNumber`                               | String             | The table number associated with this item.         |
| `discountRate`                              | double             | The discount rate applied to this item.             |
| `createDate`                                | Date               | The date and time the item was added to the ticket. |
| `modifiedTime`                              | Date               | The date and time the item was last modified.       |
| `printedToKitchen`                          | boolean            | Whether the item has been printed to the kitchen.   |
| `shouldPrintToKitchen`                      | boolean            | Whether the item should be printed to the kitchen.  |
| `printorder`                                | integer            | The print order of the item.                        |
| `hasModifiers`                              | boolean            | Whether the item has modifiers.                     |
| `maximumExtras`                             | integer            | The maximum number of extras allowed.               |
| `cookingInstructions`                       | List               | A list of cooking instructions for the item.        |
| `ticketItemModifierGroups`                  | List               | A list of modifier groups for the item.             |
| `extraPrinter`                              | String             | Extra printer for the item.                         |
| `extraPrinter1`                             | String             | Extra printer 1 for the item.                       |
| `extraPrinter2`                             | String             | Extra printer 2 for the item.                       |
| `extraPrinter3`                             | String             | Extra printer 3 for the item.                       |
| `extraPrinter4`                             | String             | Extra printer 4 for the item.                       |
| `gdpu`                                      | String             | GDPDU data.                                         |
| `disconnectionReason`                       | String             | The reason for disconnection.                       |
| `subtotalAmount`                            | double             | The subtotal amount for the item.                   |
| `subtotalAmountWithoutModifiers`            | double             | The subtotal amount without modifiers.              |
| `discountAmount`                            | double             | The discount amount for the item.                   |
| `rabattAmount`                              | double             | The rebate amount for the item.                     |
| `taxAmount`                                 | double             | The tax amount for the item.                        |
| `nettoAmount`                               | double             | The net amount for the item.                        |
| `taxAmountWithoutModifiers`                 | double             | The tax amount without modifiers.                   |
| `nettoAmountWithoutModifiers`               | double             | The net amount without modifiers.                   |
| `totalAmount`                               | double             | The total amount for the item.                      |
| `totalAmountWithoutModifiers`               | double             | The total amount without modifiers.                 |
| `ausserhaus`                                | boolean            | Whether the item is for takeout.                    |
| `divItem`                                   | boolean            | Whether the item is a div item.                     |
| `sishaa`                                    | boolean            | Whether the item is a shisha item.                  |
| `sku_no`                                    | String             | The SKU number of the item.                         |
| `smartShank`                                | boolean            | Whether the item is a Smart Shank item.             |
| `existDiscount`                             | boolean            | Whether a discount exists for the item.             |
| `deletedIdBeforeSaldo`                      | integer            | The deleted ID before balance.                      |
| `discountInPercentage`                      | integer            | The discount in percentage.                         |
| `schlemmer`                                 | boolean            | Whether the item is a Schlemmer item.               |
| `barDruck`                                  | boolean            | Whether to print at the bar.                        |
| `pfand`                                     | double             | The deposit for the item.                           |
| `subitemid`                                 | integer            | The sub-item ID.                                    |
| `split`                                     | boolean            | Whether the item is split.                          |
| `gutschein`                                 | double             | The voucher amount for the item.                    |
| `warenGroup`                                | String             | The Waren group of the item.                        |
| `divUnitPrice`                              | double             | The div unit price.                                 |
| `virtualPrinter`                            | `VirtualPrinter` | The virtual printer for the item.                   |
| `deleteItemTicketItemModifierGroups`        | List               | A list of deleted modifier groups.                  |
| `deleteItemTicketItemModifierGroupsSave`    | List               | A list of deleted modifier groups to save.          |
| `deleteItemTicketItemSpecialModifierGroups` | List               | A list of deleted special modifier groups.          |
| `inventoryproperty`                         | String             | The inventory property of the item.                 |
| `priceIncludesTax`                          | boolean            | Whether the price includes tax.                     |
| `tableRowNum`                               | integer            | The table row number.                               |
| `deletedTicketItemModifierGroups`           | List               | A list of deleted ticket item modifier groups.      |
| `existsSpecialModifierGroups`               | boolean            | Whether special modifier groups exist.              |

### `Configuration` (`/config`)

This endpoint provides access to the application's configuration settings.

* **`GET /config`**

  * **Description:** Retrieves the main application configuration.
  * **Response:** A JSON object containing various configuration settings, such as `isHappyPriceEnabled`, `isTicketListingEnabled`, `isArticleChangeEnabled`, etc.
* **`GET /config/restaurantName`**

  * **Description:** Retrieves the name of the restaurant.
  * **Response:** A JSON object with the `restaurantName` property.
* **`GET /config/happyHour`**

  * **Description:** Checks if happy hour is currently active.
  * **Response:** A JSON object with the `isHappyPriceEnabled` boolean property.
* **`POST /config/regUpdate`**

  * **Description:** Registers or updates a client device.
  * **Request Body:** An `AndroidClientInfo` object.
  * **Response:** `true` if successful, `false` otherwise.
* **`GET /config/getById`**

  * **Description:** Retrieves an `AndroidClientInfo` object by its ID.
  * **Query Parameters:** `clientId` (String)
  * **Response:** An `AndroidClientInfo` object.
* **`GET /config/getConnectedDevices`**

  * **Description:** Retrieves a list of all connected devices.
  * **Response:** A list of `AndroidClientInfo` objects.
* **`GET /config/getGaenge`**

  * **Description:** Retrieves the list of "gaenge" (courses).
  * **Response:** A list of strings.
* **`GET /config/getApkUrl`**

  * **Description:** Retrieves the URL for the Android APK download.
  * **Response:** A string containing the URL.

### Cooking Instructions (`/cookinginstruction`)

* **`GET /cookinginstruction/all`**

  * **Description:** Retrieves all cooking instructions.
  * **Response:** A list of `CookingInstruction` objects.
* **`POST /cookinginstruction/save`**

  * **Description:** Saves a new cooking instruction.
  * **Request Body:** A `CookingInstruction` object.
  * **Response:** The saved `CookingInstruction` object.
* **`DELETE /cookinginstruction/delete`**

  * **Description:** Deletes a cooking instruction by its ID.
  * **Query Parameters:** `id` (int)

### Coupons and Discounts (`/couponAndDiscount`)

* **`GET /couponAndDiscount/all`**

  * **Description:** Retrieves all coupons and discounts.
  * **Response:** A list of `CouponAndDiscount` objects.
* **`GET /couponAndDiscount/name`**

  * **Description:** Retrieves a coupon or discount by its name.
  * **Query Parameters:** `couponName` (String)
  * **Response:** A list of `CouponAndDiscount` objects.
* **`POST /couponAndDiscount/save`**

  * **Description:** Saves a new coupon or discount.
  * **Request Body:** A `CouponAndDiscount` object.
  * **Response:** The saved `CouponAndDiscount` object.
* **`DELETE /couponAndDiscount/delete`**

  * **Description:** Deletes a coupon or discount by its ID.
  * **Query Parameters:** `id` (int)

### Device Info (`/deviceInfo`)

* **`GET /deviceInfo/getAll`**

  * **Description:** Retrieves information about all devices.
  * **Response:** A `DeviceInfoResponse` object.
* **`POST /deviceInfo/saveOrUpdate`**

  * **Description:** Saves or updates device information.
  * **Request Body:** A `DeviceInfo` object.
  * **Response:** A `DeviceInfoResponse` object.
* **`GET /deviceInfo/byId`**

  * **Description:** Retrieves device information by ID.
  * **Query Parameters:** `id` (int)
  * **Response:** A `DeviceInfoResponse` object.
* **`GET /deviceInfo/byName`**

  * **Description:** Retrieves device information by name.
  * **Query Parameters:** `name` (String)
  * **Response:** A `DeviceInfoResponse` object.
* **`GET /deviceInfo/byDeviceInfo`**

  * **Description:** Retrieves device information by device info string.
  * **Query Parameters:** `deviceInfo` (String)
  * **Response:** A `DeviceInfoResponse` object.
* **`GET /deviceInfo/byNameAndDeviceInfo`**

  * **Description:** Retrieves device information by both name and device info string.
  * **Query Parameters:** `name` (String), `deviceInfo` (String)
  * **Response:** A `DeviceInfoResponse` object.
* **`DELETE /deviceInfo/delete`**

  * **Description:** Deletes device information.
  * **Query Parameters:** `name` (String), `deviceInfo` (String)
  * **Response:** A `DeviceInfoResponse` object.
* **`DELETE /deviceInfo/deleteById`**

  * **Description:** Deletes device information by ID.
  * **Query Parameters:** `id` (int)
  * **Response:** A `DeviceInfoResponse` object.

### Gutschein (Vouchers) (`/gutschein`)

* **`GET /gutschein/all`**

  * **Description:** Retrieves all vouchers.
  * **Response:** A list of `Gutschein` objects.
* **`GET /gutschein/allOpen`**

  * **Description:** Retrieves all open vouchers.
  * **Response:** A list of `Gutschein` objects.
* **`GET /gutschein/barcode`**

  * **Description:** Retrieves a voucher by its barcode number.
  * **Query Parameters:** `barcodeNumber` (String)
  * **Response:** A `Gutschein` object.
* **`POST /gutschein/save`**

  * **Description:** Saves a new voucher.
  * **Request Body:** A `Gutschein` object.
  * **Response:** The saved `Gutschein` object.
* **`DELETE /gutschein/delete`**

  * **Description:** Deletes a voucher by its ID.
  * **Query Parameters:** `id` (int)

### Keep Alive (`/keepalive`)

* **`GET /keepalive/alive`**
  * **Description:** A simple endpoint to check if the server is running.
  * **Response:** An `AliveKeeper` object with a `true` value.

### Kitchen Messages (`/kitchenMessage`)

* **`GET /kitchenMessage/all`**

  * **Description:** Retrieves all kitchen messages.
  * **Response:** A list of `KitchenMessage` objects.
* **`POST /kitchenMessage/msgToKitchen`**

  * **Description:** Sends a message to the kitchen.
  * **Query Parameters:** `tableNr` (String), `kitchenMessage` (String), `userName` (String)
  * **Request Body:** A list of printer names (Strings).
  * **Response:** `true` if successful.

### Menu Categories (`/category`)

* **`GET /category/all`**

  * **Description:** Retrieves all menu categories.
  * **Response:** A list of `MenuCategory` objects.
* **`GET /category/type`**

  * **Description:** Retrieves menu categories by type.
  * **Query Parameters:** `type` (boolean)
  * **Response:** A list of `MenuCategory` objects.
* **`POST /category/save`**

  * **Description:** Saves a new menu category.
  * **Request Body:** A `MenuCategory` object.
* **`POST /category/delete`**

  * **Description:** Deletes a menu category by its ID.
  * **Query Parameters:** `id` (int)

### Menu Groups (`/group`)

* **`GET /group/all`**

  * **Description:** Retrieves all menu groups.
  * **Response:** A list of `MenuGroup` objects.
* **`GET /group/category`**

  * **Description:** Retrieves menu groups by category ID.
  * **Query Parameters:** `id` (int)
  * **Response:** A list of `MenuGroup` objects.
* **`POST /group/save`**

  * **Description:** Saves a new menu group.
  * **Request Body:** A `MenuGroup` object.
* **`POST /group/delete`**

  * **Description:** Deletes a menu group by its ID.
  * **Query Parameters:** `id` (int)

### Menu Items (`/item`)

* **`GET /item/all`**

  * **Description:** Retrieves all menu items.
  * **Response:** A list of `MenuItem` objects.
  * **Note:** Each product has two variants - one for in-house consumption (`ausserhaus: false`) and one for out-of-house (delivery/takeout) with `ausserhaus: true`. These variants have the same `itemId` but different tax rates (19% vs 7%).
  * **Roles Allowed:** `ADMIN`
* **`GET /item/allByType`**

  * **Description:** Retrieves all menu items by type.
  * **Query Parameters:** `type` (boolean)
  * **Response:** A list of `MenuItem` objects.
  * **Note:** When `type` is true, returns out-of-house items; when false, returns in-house items.
* **`GET /item/byCategory`**

  * **Description:** Retrieves menu items by category ID.
  * **Query Parameters:** `categoryId` (int)
  * **Response:** A list of `MenuItem` objects.
* **`GET /item/group`**

  * **Description:** Retrieves menu items by group ID.
  * **Query Parameters:** `id` (int)
  * **Response:** A list of `MenuItem` objects.
* **`POST /item/save`**

  * **Description:** Saves a new menu item.
  * **Request Body:** A `MenuItem` object.
* **`DELETE /item/delete`**

  * **Description:** Deletes a menu item by its ID.
  * **Query Parameters:** `menuId` (int)

### Miscellaneous (`/others`)

* **`GET /others/wlanList`**
  * **Description:** Retrieves the list of WLAN networks.
  * **Response:** A list of `WlanList` objects.

### Printers (`/printers`)

* **`GET /printers/all`**
  * **Description:** Retrieves a map of all available printers, categorized by type (kitchen and bar).
  * **Response:** A `Map<String, Map<Integer, String>>` object.

### Shop Tables (`/shoptable`)

* **`GET /shoptable/all`**

  * **Description:** Retrieves all shop tables.
  * **Response:** A list of `ShopTable` objects.
* **`GET /shoptable/floor`**

  * **Description:** Retrieves shop tables by floor number.
  * **Query Parameters:** `floorNumber` (int)
  * **Response:** A list of `ShopTable` objects.
* **`GET /shoptable/getFloorPlans`**

  * **Description:** Retrieves the floor plans.
  * **Response:** A list of `ShopFloor` objects.
* **`GET /shoptable/isAvailable`**

  * **Description:** Checks if a table is available.
  * **Query Parameters:** `id` (int)
  * **Response:** `true` if available, `false` otherwise.
* **`GET /shoptable/lockTable`**

  * **Description:** Locks a table for editing.
  * **Query Parameters:** `number` (String)
  * **Headers:** `appUid` (String)
  * **Response:** `true` if the table is booked by the current device, `false` otherwise.
* **`POST /shoptable/freeTable`**

  * **Description:** Releases a locked table.
  * **Query Parameters:** `number` (String)
  * **Headers:** `appUid` (String)
  * **Response:** `true` if successful, `false` otherwise.
* **`POST /shoptable/save`**

  * **Description:** Saves a new shop table.
  * **Request Body:** A `ShopTable` object.
* **`DELETE /shoptable/delete`**

  * **Description:** Deletes a shop table by its ID.
  * **Query Parameters:** `id` (int)

### Streets (`/street`)

* **`GET /street/all`**

  * **Description:** Retrieves all streets.
  * **Response:** A list of `Street` objects.
* **`POST /street/save`**

  * **Description:** Saves a new street.
  * **Request Body:** A `Street` object.
  * **Response:** The saved `Street` object.

### Tax (`/tax`)

* **`GET /tax/all`**

  * **Description:** Retrieves all tax rates.
  * **Response:** A list of `Tax` objects.
* **`GET /tax/byType`**

  * **Description:** Retrieves a tax rate by type (`home_delivery` or `dine_in`).
  * **Query Parameters:** `type` (String)
  * **Response:** A `Tax` object.
* **`POST /tax/save`**

  * **Description:** Saves a new tax rate.
  * **Request Body:** A `Tax` object.
  * **Response:** The saved `Tax` object.

### Tickets (`/ticket`)

This is the most complex endpoint, with many methods for managing tickets.

* **`GET /ticket/all`**

  * **Description:** Retrieves all tickets.
  * **Response:** A list of `Ticket` objects.
* **`GET /ticket/byDateVal`**

  * **Description:** Retrieves tickets by date.
  * **Query Parameters:** `date` (long, Unix timestamp)
  * **Response:** A list of `Ticket` objects.
* **`GET /ticket/getById`**

  * **Description:** Retrieves a ticket by its ID.
  * **Query Parameters:** `ticketId` (int)
  * **Response:** A `TicketResponse` object containing the ticket.
* **`GET /ticket/getByTable`**

  * **Description:** Retrieves the open ticket for a given table number.
  * **Query Parameters:** `tableNr` (String), `ticketType` (String)
  * **Response:** A `Ticket` object.
* **`GET /ticket/queryOpenTicketByTableNumber`**

  * **Description:** Retrieves a list of all open tickets for a given table number.
  * **Query Parameters:** `tableNumber` (String)
  * **Response:** A list of `Ticket` objects.
* **`GET /ticket/getsplitted`**

  * **Description:** Retrieves all open tickets for a given table, including split tickets.
  * **Query Parameters:** `table` (String)
  * **Response:** A list of `Ticket` objects.
* **`POST /ticket/save`**

  * **Description:** Saves a ticket. Can be used to initiate a split payment by setting the `split` property in the `Ticket` object to `true`.
  * **Request Body:** A `Ticket` object.
  * **Query Parameters:**
    * `official` (boolean): Marks the ticket for official accounting and forces a print.
    * `print` (boolean): Whether to print the ticket.
    * `saveType` (int): See `TicketSaveType` enum table for values.
    * `paymentType` (int): See `PaymentType` enum table for values.
    * `tableId` (int)
  * **Response:** A `TicketResponse` object.
* **`POST /ticket/saveAndPrint`**

  * **Description:** Saves and prints a ticket.
  * **Request Body:** A `Ticket` object.
  * **Query Parameters:**
    * `official` (boolean): Marks the ticket for official accounting and forces a print.
    * `print` (boolean): Whether to print the ticket.
    * `saveType` (int): See `TicketSaveType` enum table for values.
    * `paymentType` (int): See `PaymentType` enum table for values.
  * **Response:** A `TicketResponse` object.
* **`POST /ticket/splitPayment`**

  * **Description:** Saves a split ticket. This is likely used for subsequent steps in a split payment process after the initial split is created via `POST /ticket/save`.
  * **Request Body:** A `Ticket` object.
  * **Query Parameters:**
    * `official` (boolean): Marks the ticket for official accounting and forces a print.
    * `print` (boolean): Whether to print the ticket.
    * `saveType` (int): See `TicketSaveType` enum table for values.
    * `paymentType` (int): See `PaymentType` enum table for values.
  * **Response:** A `TicketResponse` object.
* **`POST /ticket/splitPaymentBoth`**

  * **Description:** Finalizes a split payment. The request body must contain an array of two `Ticket` objects: the first is the original ticket with the items that remain, and the second is the new ticket with the items that have been split off.
  * **Request Body:** A list of two `Ticket` objects.
  * **Query Parameters:**
    * `official` (boolean): Marks the ticket for official accounting and forces a print.
    * `print` (boolean): Whether to print the ticket.
    * `saveType` (int): See `TicketSaveType` enum table for values.
    * `paymentType` (int): See `PaymentType` enum table for values.
  * **Response:** A `TicketResponse` object containing the updated original ticket.
* **`POST /ticket/saveTicketItemChange`**

  * **Description:** Moves a ticket item to another table.
  * **Request Body:** A `Ticket` object.
  * **Query Parameters:** `change` (boolean), `tableId` (String)
  * **Response:** A `TicketResponse` object.
* **`POST /ticket/saveTicketItemAdded`**

  * **Description:** Moves a ticket item to another table.
  * **Request Body:** A `Ticket` object.
  * **Query Parameters:** `tableNr` (String)
  * **Response:** A `TicketResponse` object.
* **`POST /ticket/update`**

  * **Description:** Updates a ticket.
  * **Request Body:** A `Ticket` object.
  * **Response:** A `TicketResponse` object.
* **`POST /ticket/print`**

  * **Description:** Prints a ticket.
  * **Query Parameters:** `id` (int), `official` (boolean)
  * **Response:** A `TicketResponse` object.
* **`POST /ticket/isEditedOnAnotherDevice`**

  * **Description:** Sets the "editing on another device" flag for a ticket.
  * **Query Parameters:** `id` (int), `editingOnAnotherDevice` (boolean)
  * **Response:** A `TicketResponse` object.
* **`POST /ticket/updateDeviceId`**

  * **Description:** Updates the device ID associated with a ticket.
  * **Query Parameters:** `id` (int), `deviceId` (String)
  * **Response:** A `TicketResponse` object.
* **`POST /ticket/editTicket`**

  * **Description:** Puts a ticket into edit mode.
  * **Query Parameters:** `id` (int)
  * **Response:** A `TicketResponse` object.
* **`POST /ticket/changePaymentType`**

  * **Description:** Changes the payment type for a ticket.
  * **Query Parameters:** `id` (int), `paymentType` (int), `cardType` (int)
  * **Response:** A `TicketResponse` object.
* **`POST /ticket/switch`**

  * **Description:** Switches two tables.
  * **Query Parameters:** `source` (int, ticket ID), `destination` (int, table ID)
  * **Response:** A map with a "success" or "failure" key.
* **`DELETE /ticket/delete`**

  * **Description:** Deletes a ticket by its ID.
  * **Query Parameters:** `id` (int)
* **`POST /ticket/saveOnline`**

  * **Description:** Saves an online order as a ticket.
  * **Request Body:** A `FrischerGehtsRestOrder` object.
  * **Query Parameters:**
    * `sourceType` (int): See `sourceType` enum table for values.
    * `ticketType` (int): See `ticketType` enum table for values.
    * `print` (boolean)
    * `paymentType` (int): See `PaymentType` enum table for values.
  * **Response:** A `TicketResponse` object.
* **`POST /ticket/saveOnline_`**

  * **Description:** Saves and prints an online order.
  * **Request Body:** A `FrischerGehtsRestOrder` object.
  * **Query Parameters:**
    * `sourceType` (int): See `sourceType` enum table for values.
    * `ticketType` (int): See `ticketType` enum table for values.
    * `print` (boolean)
    * `paymentType` (int): See `PaymentType` enum table for values.
  * **Response:** A `TicketResponse` object.
* **`POST /ticket/artikelRabatt`**

  * **Description:** Applies a discount to a specific item.
  * **Query Parameters:** `id` (int, item ID), `artikelRabatt` (int), `pin` (int), `userId` (int)
  * **Response:** A `TicketResponse` object.
* **`POST /ticket/directRabatt`**

  * **Description:** Applies a direct discount to the ticket.
  * **Query Parameters:** `id` (int, ticket ID), `directRabatt` (double), `pin` (int), `userId` (int)
  * **Response:** A `TicketResponse` object.
* **`POST /ticket/kundenRabatt`**

  * **Description:** Applies a customer-specific discount.
  * **Query Parameters:** `id` (int, ticket ID), `kundenRabatt` (double), `pin` (int), `userId` (int)
  * **Response:** A `TicketResponse` object.
* **`POST /ticket/addCouponToTicket`**

  * **Description:** Adds a coupon to a ticket.
  * **Query Parameters:** `id` (int, ticket ID), `gutscheinId` (int), `addToTip` (boolean)
  * **Response:** A `TicketResponse` object.
* **`GET /ticket/allOpenGutscheins`**

  * **Description:** Retrieves all open vouchers.
  * **Response:** A list of `Gutschein` objects.
* **`GET /ticket/GutscheinById`**

  * **Description:** Retrieves a voucher by its ID.
  * **Query Parameters:** `id` (int)
  * **Response:** A `Gutschein` object.
* **`POST /ticket/removeRabatts`**

  * **Description:** Removes all discounts from a ticket.
  * **Query Parameters:** `id` (int, ticket ID)
  * **Response:** A `TicketResponse` object.
* **`POST /ticket/removeCoupons`**

  * **Description:** Removes all coupons from a ticket.
  * **Query Parameters:** `id` (int, ticket ID)
  * **Response:** A `TicketResponse` object.

### Users (`/user`)

* **`GET /user/all`**

  * **Description:** Retrieves all users.
  * **Response:** A list of `User` objects.
* **`GET /user`**

  * **Description:** Retrieves a user by their ID.
  * **Query Parameters:** `id` (int)
  * **Response:** A `User` object.
* **`GET /user/byPassword`**

  * **Description:** Retrieves a user by their password.
  * **Query Parameters:** `password` (String)
  * **Response:** A `User` object.
* **`GET /user/byName`**

  * **Description:** Retrieves a user by their first name.
  * **Query Parameters:** `firstName` (String)
  * **Response:** A `User` object.
* **`POST /user/save`**

  * **Description:** Saves a new user.
  * **Request Body:** A `User` object.
  * **Response:** The saved `User` object.
* **`DELETE /user/delete`**

  * **Description:** Deletes a user by their ID.
  * **Query Parameters:** `id` (int)
