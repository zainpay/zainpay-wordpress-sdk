# ZainpayNG WooCommerce Payment Gateway

A WooCommerce payment gateway plugin for [Zainpay NG](https://zainpay.ng) that allows you to accept payments via **debit/credit cards** (Visa, Mastercard, Verve) and **bank transfers** on your WordPress store.

---

## Table of Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Payment Flows](#payment-flows)
- [Webhook Setup](#webhook-setup)
- [Supported Currencies](#supported-currencies)
- [Troubleshooting](#troubleshooting)
- [API Reference](#api-reference)

---

## Features

- Accept card payments (Visa, Mastercard, Verve)
- Accept bank transfers via virtual accounts
- Two payment modes: **Popup** (inline) and **Redirect**
- WooCommerce Blocks checkout support
- Test mode for development
- Configurable payment completion status
- Automatic order verification

---

## Requirements

- WordPress 6.0+
- PHP 7.4+
- WooCommerce 6.0+
- A [Zainpay NG](https://zainpay.ng/signup) merchant account

---

## Installation

### Method 1: WordPress Admin (Recommended)

1. Download the plugin ZIP file
2. Go to **WordPress Admin → Plugins → Add New → Upload Plugin**
3. Choose the ZIP file and click **Install Now**
4. Click **Activate Plugin**

### Method 2: Manual Installation

1. Download and unzip the plugin
2. Upload the `woo-zainpayng` folder to `/wp-content/plugins/`
3. Activate the plugin through **WordPress Admin → Plugins**

---

## Configuration

### Step 1: Get Your API Keys

1. Sign up at [https://zainpay.ng/signup](https://zainpay.ng/signup)
2. Login at [https://zainpay.ng/login](https://zainpay.ng/login)
3. Navigate to **Settings → API** tab
4. Copy your **Private Key** (used for authentication)
5. Copy your **Inline Payment Key** (required for popup payments)

### Step 2: Configure WooCommerce

1. Go to **WooCommerce → Settings → Payments**
2. Click **ZainPay by BetaStack**
3. Configure the following settings:

| Setting | Description |
|---------|-------------|
| **Enable/Disable** | Check to enable the payment gateway |
| **Title** | Display name at checkout (default: "ZainpayNG - Debit/Credit Cards") |
| **Description** | Customer-facing description |
| **Test Mode** | Enable for testing (recommended during setup) |
| **Payment Option** | Choose **Popup** or **Redirect** |
| **Zainbox Code** | Your Zainbox code from Zainpay dashboard |
| **Test Secret Key** | API key for test mode |
| **Test Public Key** | Public key for test mode |
| **Test Inline Payment Key** | Inline key for popup payments in test mode |
| **Live Secret Key** | API key for production |
| **Live Public Key** | Public key for production |
| **Live Inline Payment Key** | Inline key for popup payments in production |
| **Payment Completion Status** | Order status after successful payment (Processing/Completed/On Hold) |

### Step 3: Get Your Zainbox Code

A Zainbox is a collection container for your payments. To create one:

1. Login to your [Zainpay Dashboard](https://zainpay.ng/merchant/dashboard)
2. Navigate to **Zainboxes → Create New**
3. Enter a name and callback URL
4. Copy the generated **Zainbox Code** (format: `PREFIX_XXXXXXXXXXXXXXXXXXXX`)

---

## Payment Flows

### Popup (Inline) Mode

The popup mode displays the Zainpay payment form directly on your checkout page without redirecting the customer.

**Setup:**
1. Set **Payment Option** to **Popup**
2. Enter your **Inline Payment Key** (Test or Live)

**Flow:**
1. Customer clicks "Pay Now" on the receipt page
2. Zainpay popup appears with card/bank transfer options
3. Customer completes payment in the popup
4. Order is automatically verified and updated

### Redirect Mode

The redirect mode sends the customer to Zainpay's hosted payment page.

**Setup:**
1. Set **Payment Option** to **Redirect**

**Flow:**
1. Customer proceeds to checkout
2. Customer is redirected to Zainpay payment page
3. Customer completes payment
4. Customer is redirected back to your store
5. Order is automatically verified and updated

---

## Webhook Setup

Webhooks allow Zainpay to notify your store about payment status changes.

### Configure Webhook URL

1. Login to your [Zainpay Dashboard](https://zainpay.ng/merchant/dashboard)
2. Go to **Zainboxes → Edit → Callback URL**
3. Set the URL to: `https://yourstore.com/?wc-api=WC_Gateway_Zainpayng`

> **Note:** Replace `yourstore.com` with your actual domain.

### Webhook Events

The plugin handles the following webhook events:

| Event | Description |
|-------|-------------|
| Deposit Success | Payment received into virtual account |
| Transfer Success | Outbound transfer completed |
| Transfer Failed | Outbound transfer failed |

---

## Supported Currencies

| Currency | Code |
|----------|------|
| Nigerian Naira | NGN |
| US Dollar | USD |

> **Note:** Your WooCommerce currency must be set to NGN or USD. You can change this in **WooCommerce → Settings → General → Currency**.

---

## Troubleshooting

### "ZainpayNG does not support your store currency"

Your WooCommerce currency is not set to NGN or USD. Go to **WooCommerce → Settings → General** and change the currency.

### Payment not verifying

1. Check that your API keys are correct
2. Ensure the webhook URL is accessible
3. Check **WooCommerce → Status → Logs** for error details

### Plugin not appearing in payment methods

1. Verify WooCommerce is active
2. Check that your store currency is NGN or USD
3. Ensure the plugin is enabled in **WooCommerce → Settings → Payments**

---

# Zainpay API Documentation

> **Base URL:** `https://sandbox.zainpay.ng`
>
> All protected endpoints require a `Bearer` JWT token in the `Authorization` header obtained from the [Authentication](#1-authentication) endpoint.

---

## Table of Contents

1. [Authentication](#1-authentication)
2. [Zainbox Management](#2-zainbox-management)
3. [Service Subscriptions](#3-service-subscriptions)
4. [Virtual Accounts — Static](#4-virtual-accounts--static)
5. [Virtual Accounts — Dynamic](#5-virtual-accounts--dynamic)
6. [Wallet](#6-wallet)
7. [Payouts / Funds Transfer](#7-payouts--funds-transfer)
8. [Card Payments](#8-card-payments)
9. [Settlement](#9-settlement)

---

## Standard Response Envelope

All endpoints return JSON in this shape (unless noted):

```json
{
  "status": "<HTTP status string>",
  "code": "<two-digit result code>",
  "description": "<human-readable message>",
  "data": {}
}
```

### Common Result Codes

| Code | Meaning                                     |
| ---- | ------------------------------------------- |
| `00` | Success                                     |
| `04` | Invalid / expired resource / application error |
| `05` | Internal config error                       |
| `20` | Business rule rejection / invalid account   |
| `23` | Insufficient balance / amount too low for charges |
| `24` | Invalid destination account                 |
| `28` | Inactive source account                     |
| `32` | Upstream bank failed to create account      |
| `33` | Source and destination account are the same |
| `34` | Transfer restriction active / daily limit exceeded |
| `35` | Zainbox is not active                       |

---

## 1. Authentication

After you signup for your account at https://zainpay.ng/signup,
You can then login to your account at https://zainpay.ng/login and navigate to Settings page to obtain your Live or Test Private Key, under the API tab.

You will need the Private Key in all endpoints that require authentication by sending it in each request header as a bearer token.
Token format: `Authorization: Bearer <token>`

The base URls for sandbox and live environments are as follows (Note that before you can switch to live environment, you need to complete your KYC and get your account approved, read more at https://zainpay.ng/merchant/dashboard/get-started)

SANDBOX BASE URL: https://sandbox.zainpay.ng

LIVE BASE URL: https://api.zainpay.ng

---

---

## 2. Zainbox Management

All routes are prefixed with `/zainbox`. All require **Bearer auth**.

---

### POST `/zainbox/create/request`

Creates a new Zainbox collection container for a merchant.

**Auth required:** Yes (Bearer JWT)

**Request body:**

| Field                       | Type    | Required | Description                                                                                                                                                                                                                                                                                                  |
| --------------------------- | ------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `name`                      | string  | Yes      | Display name for the Zainbox. Minimum 3 characters.                                                                                                                                                                                                                                                          |
| `callbackUrl`               | string  | Yes      | Webhook URL where deposit/payout notifications are sent.                                                                                                                                                                                                                                                     |
| `emailNotification`         | string  | No       | Email address for transaction notifications.                                                                                                                                                                                                                                                                 |
| `description`               | string  | No       | Free-text description of the Zainbox purpose.                                                                                                                                                                                                                                                                |
| `tags`                      | string  | No       | Comma-separated tags for grouping/filtering.                                                                                                                                                                                                                                                                 |
| `codeNamePrefix`            | string  | No       | Exactly 5 alphanumeric characters used as the prefix of the generated `codeName`. If omitted, a random 5-digit numeric prefix is used. If less than 5 characters is supplied, the remaining characters will be auto generated. If more than 5 characters are supplied, the first five characters will be used |
| `allowAutoInternalTransfer` | boolean | No       | When `true`, incoming deposits are automatically transferred to the internal settlement account of the zanibox. Defaults to `false`.                                                                                                                                                                         |

```json
{
  "name": "My Box",
  "callbackUrl": "https://example.com/webhook",
  "emailNotification": "notify@example.com",
  "description": "Main collection box",
  "tags": "sales,online",
  "codeNamePrefix": "ABCDE",
  "allowAutoInternalTransfer": false
}
```

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": {
    "name": "My Box",
    "codeName": "STORE_Xy9Kp2mNqRtVwZ1sL"
  }
}
```

**Response `data` fields:**

| Field      | Type   | Description                                                                                                                    |
| ---------- | ------ | ------------------------------------------------------------------------------------------------------------------------------ |
| `name`     | string | Display name of the newly created Zainbox.                                                                                     |
| `codeName` | string | System-generated unique identifier in the format `{prefix}_{20-char alphanumeric}`. Used in all subsequent Zainbox operations. |

**Notes:**

- If `codeNamePrefix` is not supplied, a random 5-digit numeric prefix is generated.
- `codeName` format: `{prefix}_{20-char alphanumeric random}`.
- An internal settlement virtual account is automatically created for the new zainbox.

**Error `400 Bad Request`** — validation failure (e.g. name too short):

```json
{
  "status": "400 Bad Request",
  "code": "04",
  "description": "name must be at least 3 characters",
  "data": null
}
```

**`401 Unauthorized`** — missing or invalid bearer token:

```json
{
  "status": "401 Unauthorized",
  "code": "04",
  "description": "Unauthorized",
  "data": null
}
```

---

### PATCH `/zainbox/update`

Updates an existing Zainbox.

**Auth required:** Yes (Bearer JWT)

**Request body:**

| Field                       | Type    | Required | Description                                    |
| --------------------------- | ------- | -------- | ---------------------------------------------- |
| `codeName`                  | string  | Yes      | The unique code name of the Zainbox to update. |
| `name`                      | string  | Yes      | New display name. Minimum 3 characters.        |
| `callbackUrl`               | string  | No       | New webhook callback URL.                      |
| `emailNotification`         | string  | No       | New email for notifications.                   |
| `description`               | string  | No       | Updated description.                           |
| `tags`                      | string  | No       | Updated tags.                                  |
| `allowAutoInternalTransfer` | boolean | No       | Enable or disable auto internal transfer.      |
| `status`                    | boolean | No       | `true` to activate, `false` to deactivate.     |

```json
{
  "codeName": "STORE_Xy9Kp2mNqRtVwZ1sL",
  "name": "My Updated Box",
  "callbackUrl": "https://example.com/webhook/v2",
  "emailNotification": "notify@example.com",
  "description": "Updated description",
  "tags": "sales,online,updated",
  "allowAutoInternalTransfer": true,
  "status": true
}
```

### Success Response — 200

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": null
}
```

**Error `400 Bad Request`** — validation failure (e.g. name too short):

```json
{
  "status": "400 Bad Request",
  "code": "04",
  "description": "name must be at least 3 characters",
  "data": null
}
```

**Error `400 Bad Request`** — zainbox not found or belongs to another merchant:

```json
{
  "status": "400 Bad Request",
  "code": "20",
  "description": "Zainbox not found",
  "data": null
}
```

**`401 Unauthorized`** — missing or invalid bearer token:

```json
{
  "status": "401 Unauthorized",
  "code": "04",
  "description": "Unauthorized",
  "data": null
}
```

---

### GET `/zainbox/list`

Returns all Zainboxes belonging to the authenticated merchant.

**Auth required:** Yes (Bearer JWT)

**Query params:**

| Param    | Type    | Required | Description                                             |
| -------- | ------- | -------- | ------------------------------------------------------- |
| `status` | boolean | No       | Filter active (`true`) or inactive (`false`) zainboxes. |

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": [
    {
      "callbackUrl": "https://example.com/webhook",
      "codeName": "STORE_Xy9Kp2mNqRtVwZ1sL",
      "emailNotification": "notify@example.com",
      "isActive": true,
      "name": "My Box",
      "tags": "sales"
    }
  ]
}
```

**Response data fields (each item in `data` array):**

| Field               | Type    | Description                                              |
| ------------------- | ------- | -------------------------------------------------------- |
| `callbackUrl`       | string  | Webhook URL configured for deposit/payout notifications. |
| `codeName`          | string  | System-generated unique identifier for the Zainbox.      |
| `emailNotification` | string  | Email address that receives transaction notifications.   |
| `isActive`          | boolean | Whether the Zainbox is currently active.                 |
| `name`              | string  | Display name of the Zainbox.                             |
| `tags`              | string  | Comma-separated tags associated with this Zainbox.       |

**`401 Unauthorized`** — missing or invalid bearer token:

```json
{
  "status": "401 Unauthorized",
  "code": "04",
  "description": "Unauthorized",
  "data": null
}
```

---

### `GET /zainbox/profile/v2/{zainboxCode}`

Returns the profile details for a specific zainbox. The zainbox must belong to the authenticated merchant.

**Path Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `zainboxCode` | string | Yes | Unique code identifier of the zainbox |

**Success Response** `200 OK`

```json
{
  "status": "200 OK",
  "description": "successful",
  "code": "00",
  "data": {
    "name": "My Zainbox",
    "zainboxCode": "THbfnDvK5o",
    "callbackUrl": "https://example.com/webhook",
    "emailNotification": "payments@example.com",
    "description": "Zainbox for product sales",
    "tags": "ecommerce,sales",
    "isActive": true,
    "allowAutoInternalTransfer": false,
    "createdOn": "2026-01-15 09:30:00",
    "updatedOn": "2026-03-20 14:00:00"
  }
}
```

**Data Fields**

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `name` | string | No | Display name of the zainbox |
| `zainboxCode` | string | No | Unique code identifier |
| `callbackUrl` | string | No | Webhook URL for payment notifications |
| `emailNotification` | string | Yes | Email address for payment notifications |
| `description` | string | Yes | Optional description of the zainbox |
| `tags` | string | Yes | Comma-separated tags |
| `isActive` | boolean | No | Whether the zainbox is currently active |
| `allowAutoInternalTransfer` | boolean | No | Whether auto internal transfer is enabled |
| `createdOn` | string | No | Datetime of creation (`YYYY-MM-DD HH:MM:SS`) |
| `updatedOn` | string | No | Datetime of last update (`YYYY-MM-DD HH:MM:SS`) |

**Error `400 Bad Request`** — zainbox code not found or belongs to a different merchant:

```json
{
  "status": "400 Bad Request",
  "description": "Invalid ZainboxCode",
  "code": "04",
  "data": null
}
```

**`401 Unauthorized`** — missing or invalid bearer token:

```json
{
  "status": "401 Unauthorized",
  "code": "04",
  "description": "Unauthorized",
  "data": null
}
```

---

### `GET /zainbox/billing/config/{zainboxCode}`

Returns the effective billing configuration for all payment channels on a zainbox. Custom merchant-specific entries override the platform-level defaults. The response always contains all 4 payment channels.

**Path Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `zainboxCode` | string | Yes | Unique code identifier of the zainbox |

**Success Response** `200 OK`

```json
{
  "status": "200 OK",
  "description": "successful",
  "code": "00",
  "data": [
    {
      "paymentChannel": "virtualAccountDeposit",
      "fixedCharge": "5000",
      "percentageCharge": "0.014",
      "capAmount": "100000",
      "currencyCode": "NGN",
      "billingType": "default"
    },
    {
      "paymentChannel": "cardPayment",
      "fixedCharge": "0",
      "percentageCharge": "0.015",
      "capAmount": "190000",
      "currencyCode": "NGN",
      "billingType": "custom"
    },
    {
      "paymentChannel": "interBankTransfer",
      "fixedCharge": "5000",
      "percentageCharge": "0",
      "capAmount": "0",
      "currencyCode": "NGN",
      "billingType": "default"
    },
    {
      "paymentChannel": "internalTransfer",
      "fixedCharge": "0",
      "percentageCharge": "0",
      "capAmount": "0",
      "currencyCode": "NGN",
      "billingType": "default"
    }
  ]
}
```

**Data Array Item Fields**

| Field | Type | Description |
|-------|------|-------------|
| `paymentChannel` | string | Payment channel identifier (see table below) |
| `fixedCharge` | string | Fixed fee in kobos (e.g. `"5000"` = ₦50.00) |
| `percentageCharge` | string | Percentage rate as a decimal (e.g. `"0.014"` = 1.4%) |
| `capAmount` | string | Maximum charge cap in kobos; `"0"` means no cap |
| `currencyCode` | string | Currency code, always `"NGN"` |
| `billingType` | string | `"default"` = platform rate; `"custom"` = merchant-specific override |

**Payment Channels**

| `paymentChannel` value | Description |
|------------------------|-------------|
| `virtualAccountDeposit` | Incoming deposits via virtual bank account |
| `cardPayment` | Card payments via Interswitch |
| `interBankTransfer` | Outbound bank payouts |
| `internalTransfer` | Internal wallet-to-wallet transfers |

**Platform Default Rates**

| Channel | Fixed Charge | Percentage | Cap |
|---------|-------------|------------|-----|
| `virtualAccountDeposit` | ₦50.00 (5000 kobos) | 1.4% | ₦1,000.00 (100000 kobos) |
| `cardPayment` | ₦0.00 | 1.5% | ₦1,900.00 (190000 kobos) |
| `interBankTransfer` | ₦50.00 (5000 kobos) | 0% | none |
| `internalTransfer` | ₦0.00 | 0% | none |

**Error `400 Bad Request`** — zainbox code not found or belongs to a different merchant:

```json
{
  "status": "400 Bad Request",
  "description": "Invalid ZainboxCode",
  "code": "04",
  "data": null
}
```

**`401 Unauthorized`** — missing or invalid bearer token:

```json
{
  "status": "401 Unauthorized",
  "code": "04",
  "description": "Unauthorized",
  "data": null
}
```

---

> **Note on monetary values:** All `fixedCharge` and `capAmount` values are in **kobos**.
> ₦1 = 100 kobos. A value of `"5000"` equals ₦50.00.


### GET `/zainbox/profile/{zainboxCode}`

Returns a Zainbox profile with full billing configuration per payment channel.

**Auth required:** Yes (Bearer JWT)

**Path params:**

| Param         | Type   | Required | Description                                 |
| ------------- | ------ | -------- | ------------------------------------------- |
| `zainboxCode` | string | Yes      | The unique code of the Zainbox to retrieve. |

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": {
    "zainbox": {
      "name": "My Store",
      "callbackUrl": "https://mystore.com/webhook",
      "emailNotification": "payments@mystore.com",
      "tags": "retail",
      "codeName": "STORE_Xy9Kp2mNqRtVwZ1sL",
      "isActive": true
    },
    "virtualAccountDepositBilling": {
      "capAmount": "2000",
      "fixedCharge": "100",
      "percentageCharge": 1.5
    },
    "cardPaymentBilling": {
      "capAmount": "2000",
      "fixedCharge": "100",
      "percentageCharge": 1.5
    },
    "posPaymentBilling": {
      "capAmount": "2000",
      "fixedCharge": "100",
      "percentageCharge": 1.5
    },
    "interbankTransferBilling": {
      "capAmount": "2000",
      "fixedCharge": "100",
      "percentageCharge": 1.5
    },
    "account2accountTransferBilling": {
      "capAmount": "2000",
      "fixedCharge": "100",
      "percentageCharge": 1.5
    }
  }
}
```

**Notes:**

- `capAmount` and `fixedCharge` are in kobo.

**Error responses:**

**`400 Bad Request`** — invalid source or zainbox code:

```json
{
  "status": "400 Bad Request",
  "code": "02",
  "description": "Invalid source or zainbox code",
  "data": null
}
```

**`502 Bad Gateway`** — application error:

```json
{
  "status": "502 Bad Gateway",
  "code": "04",
  "description": "Application error",
  "data": null
}
```

---

### GET `/zainbox/virtual-accounts/{zainboxCode}`

Lists all virtual accounts under a Zainbox.

**Auth required:** Yes (Bearer JWT)

**Path params:**

| Param         | Type   | Required | Description                     |
| ------------- | ------ | -------- | ------------------------------- |
| `zainboxCode` | string | Yes      | The unique code of the Zainbox. |

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": [
    {
      "name": "Muhammad Ahmad",
      "bankAccount": "0123456789",
      "bankName": "058",
      "bankType": "gtBank"
    }
  ]
}
```

**Error responses:**

**`404 Not Found`** — zainbox not found:

```json
{
  "status": "404 Not Found",
  "code": "02",
  "description": "Zainbox not found",
  "data": null
}
```

---

### GET `/zainbox/internal-settlement-account/{zainboxCode}`

Returns the internal settlement account for a Zainbox.

**Auth required:** Yes (Bearer JWT)

**Path params:**

| Param         | Type   | Required | Description                     |
| ------------- | ------ | -------- | ------------------------------- |
| `zainboxCode` | string | Yes      | The unique code of the Zainbox. |

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": {
    "name": "Internal Settlement Account",
    "bankAccount": "0123456789",
    "bankName": "035",
    "bankType": "wemaBank"
  }
}
```

**Error responses:**

**`404 Not Found`** — zainbox not found or merchant mismatch:

```json
{
  "status": "404 Not Found",
  "code": "02",
  "description": "Zainbox not found or merchant mismatch",
  "data": null
}
```

---

### GET `/zainbox/transactions`

Returns all transactions for the authenticated merchant, across all Zainboxes.

**Auth required:** Yes (Bearer JWT)

**Query params:**

| Param            | Type    | Required | Description                                                       |
| ---------------- | ------- | -------- | ----------------------------------------------------------------- |
| `count`          | integer | No       | Max records to return. Default: `10`.                             |
| `txnType`        | string  | No       | Filter by type (e.g. `deposit`, `transfer`).                      |
| `accountNumber`  | string  | No       | Filter by virtual account number.                                 |
| `paymentChannel` | string  | No       | `virtualAccountDeposit`, `cardPayment`, `interBankTransfer`, etc. |
| `dateFrom`       | string  | No       | Start datetime, e.g. `2026-01-01` or `2026-01-01 00:00:00`.       |
| `dateTo`         | string  | No       | End datetime.                                                     |

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": [
    {
      "transactionRef": "ORDER_4471_DEP",
      "narration": "Payment for order #1234",
      "transactionType": "deposit",
      "amount": 150000,
      "balance": 500000,
      "transactionDate": "2026-06-01T10:30:00",
      "accountNumber": "7760000001",
      "bankType": "zainBank",
      "zainboxCode": "STORE_Xy9Kp2mNqRtVwZ1sL"
    }
  ]
}
```

**Notes:**

- `amount` and `balance` are in kobo.

---

### GET `/zainbox/transactions/summary`

Returns transaction summary grouped by transaction type for the authenticated merchant.

**Auth required:** Yes (Bearer JWT)

**Query params:**

| Param      | Type   | Required | Description                         |
| ---------- | ------ | -------- | ----------------------------------- |
| `dateFrom` | string | No       | Start date. Date format: `YYYY-MM-DD`.         |
| `dateTo`   | string | No       | End date. Date format: `YYYY-MM-DD`.           |

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "Summary grouped by txn type",
  "data": [
    {
      "transactionType": "deposit",
      "total": "45000000",
      "count": 120,
      "dateFrom": "2026-06-01",
      "dateTo": "2026-06-05"
    }
  ]
}
```

---

### GET `/zainbox/accounts/balance/{zainboxCode}`

Returns balances for all virtual accounts under a Zainbox.

**Auth required:** Yes (Bearer JWT)

**Path params:**

| Param         | Type   | Required | Description                     |
| ------------- | ------ | -------- | ------------------------------- |
| `zainboxCode` | string | Yes      | The unique code of the Zainbox. |

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": [
    {
      "accountNumber": "0123456789",
      "accountName": "Muhammad Ahmad",
      "bankCode": "058",
      "balanceAmount": 500000,
      "transactionDate": "2026-06-05",
      "bankType": "gtBank"
    }
  ]
}
```

**Notes:**

- `balanceAmount` is in kobo.

---

### GET `/zainbox/transactions/{zainboxCode}/{count?}`

Returns transactions for a specific Zainbox.

**Auth required:** Yes (Bearer JWT)

**Path params:**

| Param         | Type    | Required | Description                     |
| ------------- | ------- | -------- | ------------------------------- |
| `zainboxCode` | string  | Yes      | The unique code of the Zainbox. |
| `count`       | integer | No       | Max records. Default: `10`.     |

**Query params:**

| Param            | Type   | Required | Description              |
| ---------------- | ------ | -------- | ------------------------ |
| `txnType`        | string | No       | Transaction type filter. |
| `accountNumber`  | string | No       | Account number filter.   |
| `paymentChannel` | string | No       | Payment channel filter.  || `dateFrom` | string | No       | Start date. Date format: `YYYY-MM-DD`.         |
| `dateTo`   | string | No       | End date. Date format: `YYYY-MM-DD`.           |

**Response `200 OK`:** Same structure as `GET /zainbox/transactions`.

**Error `502 Bad Gateway`** — invalid ZainboxCode or application error:

```json
{
  "status": "502 Bad Gateway",
  "code": "04",
  "description": "Invalid ZainboxCode or application error",
  "data": null
}
```

---

### GET `/zainbox/transfer/deposit/summary/{zainboxCode}`

Returns deposit and transfer summary for a Zainbox, optionally filtered by date range.

**Auth required:** Yes (Bearer JWT)

**Path params:**

| Param         | Type   | Required | Description                     |
| ------------- | ------ | -------- | ------------------------------- |
| `zainboxCode` | string | Yes      | The unique code of the Zainbox. |

**Query params:**

| Param      | Type   | Required | Description |
| ---------- | ------ | -------- | ----------- |
| `dateFrom` | string | No       | Start Date format (YYYY-MM-DD)  |
| `dateTo`   | string | No       | End Date format (YYYY-MM-DD)    |

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "Summary grouped by txn type",
  "data": [
    {
      "transactionType": "deposit",
      "total": "5000000",
      "count": 45,
      "dateFrom": "2026-06-01",
      "dateTo": "2026-06-05"
    }
  ]
}
```

---

### GET `/zainbox/repush/deposit/{txnRef}`

Re-sends the webhook notification for a deposit that failed to deliver.

**Auth required:** Yes (Bearer JWT)

**Path params:**

| Param    | Type   | Required | Description                                        |
| -------- | ------ | -------- | -------------------------------------------------- |
| `txnRef` | string | Yes      | The merchant transaction reference of the deposit. |

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": null
}
```

**Error `404 Not Found`** — transaction reference not found:

```json
{
  "status": "404 Not Found",
  "code": "04",
  "description": "Txn not found",
  "data": null
}
```

---

### GET `/zainbox/repush/card-payment/{txnRef}`

Re-sends the webhook notification for a card payment.

**Auth required:** Yes (Bearer JWT)

**Path params:**

| Param    | Type   | Required | Description                                             |
| -------- | ------ | -------- | ------------------------------------------------------- |
| `txnRef` | string | Yes      | The merchant transaction reference of the card payment. |

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": null
}
```

**Error `404 Not Found`** — transaction reference not found:

```json
{
  "status": "404 Not Found",
  "code": "04",
  "description": "Txn not found",
  "data": null
}
```

---

### GET `/zainbox/card/transactions/{zainboxCode}`

Returns card payment transactions for a specific Zainbox.

**Auth required:** Yes (Bearer JWT)

**Path params:**

| Param         | Type   | Required | Description                     |
| ------------- | ------ | -------- | ------------------------------- |
| `zainboxCode` | string | Yes      | The unique code of the Zainbox. |

**Query params:**

| Param      | Type    | Required | Description                      |
| ---------- | ------- | -------- | -------------------------------- |
| `count`    | integer | No       | Max records. Default: `10`.      |
| `dateFrom` | string  | No       | Start date filter. Date format: `YYYY-MM-DD`.  |
| `dateTo`   | string  | No       | End date filter. Date format: `YYYY-MM-DD`.    |
| `status`   | string  | No       | Filter by transaction status.    |
| `email`    | string  | No       | Filter by payer email.           |
| `txnRef`   | string  | No       | Filter by transaction reference. |

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": [
    {
      "zainboxCode": "STORE_Xy9Kp2mNqRtVwZ1sL",
      "amount": "500000",
      "txnStatus": "successful",
      "txnRef": "ORDER_PAY_001",
      "createdOn": "2026-06-01T10:30:00",
      "paymentRef": "090405260601123456789",
      "narration": "Payment for order #4471",
      "mobileNumber": "08012345678",
      "emailAddress": "customer@example.com",
      "allowRecurringPayment": false,
      "paymentCategory": "byCard",
      "currencyCode": "NGN",
      "conversionRate": null,
      "logoUrl": "https://example.com/logo.png",
      "internalTxnRef": "3f7a9b0c-4e8d-4f09-bc12-2e3d5f7a9b0c",
      "cardBasicInfo": {
        "last4": "4242",
        "scheme": "visa",
        "bank": "GTBank",
        "type": "debit"
      }
    }
  ]
}
```

**Error `400 Bad Request`** — invalid ZainboxCode:

```json
{
  "status": "400 Bad Request",
  "code": "04",
  "description": "Invalid ZainboxCode",
  "data": null
}
```

---

## 3. Service Subscriptions

All routes are prefixed with `/zainbox/service-subscription`. All require **Bearer auth**.

---

### POST `/zainbox/service-subscription/subscribe`

Subscribes a Zainbox to a named service.

**Auth required:** Yes (Bearer JWT)

**Request body:**

| Field         | Type   | Required | Description                                  |
| ------------- | ------ | -------- | -------------------------------------------- |
| `zainboxCode` | string | Yes      | The unique code of the Zainbox to subscribe. |
| `serviceName` | string | Yes      | The name of the service to subscribe to. See [ZainboxServiceName](#zainboxservicename) in the Enum Reference for valid values (`emailNotificationForInflows`, `emailNotificationForSuccessfulTransfers`, `emailNotificationForFailedTransfers`, `emailNotificationForReversedTransfers`). |

```json
{
  "zainboxCode": "STORE_Xy9Kp2mNqRtVwZ1sL",
  "serviceName": "emailNotificationForInflows"
}
```

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": {
    "id": "a3f1c2d4-58b7-4e90-bd12-1c3e5f7a9b0d",
    "zainboxCode": "STORE_Xy9Kp2mNqRtVwZ1sL",
    "serviceName": "emailNotificationForInflows",
    "isActive": true,
    "subscribedAt": "2026-06-01T09:00:00",
    "unsubscribedAt": null
  }
}
```

**Response `data` fields:**

| Field            | Type                      | Description                                                                      |
| ---------------- | ------------------------- | -------------------------------------------------------------------------------- |
| `id`             | string (UUID)             | Unique identifier of this subscription record.                                   |
| `zainboxCode`    | string                    | The Zainbox code the subscription belongs to.                                    |
| `serviceName`    | string                    | The name of the subscribed service.                                              |
| `isActive`       | boolean                   | Whether the subscription is currently active.                                    |
| `subscribedAt`   | string (datetime)         | timestamp when the subscription was created.                            |
| `unsubscribedAt` | string (datetime) \| null | timestamp when the service was unsubscribed, or `null` if still active. |

**Error responses:**

**`404 Not Found`** — invalid zainbox code:

```json
{
  "status": "404 Not Found",
  "code": "03",
  "description": "Invalid zainbox code",
  "data": null
}
```

**`400 Bad Request`** — service already subscribed:

```json
{
  "status": "400 Bad Request",
  "code": "06",
  "description": "Service already subscribed",
  "data": null
}
```

---

### POST `/zainbox/service-subscription/unsubscribe`

Unsubscribes a Zainbox from a named service.

**Auth required:** Yes (Bearer JWT)

**Request body:**

| Field         | Type   | Required | Description                                    |
| ------------- | ------ | -------- | ---------------------------------------------- |
| `zainboxCode` | string | Yes      | The unique code of the Zainbox to unsubscribe. |
| `serviceName` | string | Yes      | The name of the service to unsubscribe from.   |

```json
{
  "zainboxCode": "STORE_Xy9Kp2mNqRtVwZ1sL",
  "serviceName": "emailNotificationForInflows"
}
```

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": {
    "id": "a3f1c2d4-58b7-4e90-bd12-1c3e5f7a9b0d",
    "zainboxCode": "STORE_Xy9Kp2mNqRtVwZ1sL",
    "serviceName": "emailNotificationForInflows",
    "isActive": false,
    "subscribedAt": "2026-01-10T08:00:00",
    "unsubscribedAt": "2026-06-05T14:22:10"
  }
}
```

**Error responses:**

**`404 Not Found`** — invalid zainbox code:

```json
{
  "status": "404 Not Found",
  "code": "03",
  "description": "Invalid zainbox code",
  "data": null
}
```

**`400 Bad Request`** — service already unsubscribed:

```json
{
  "status": "400 Bad Request",
  "code": "07",
  "description": "Service already unsubscribed",
  "data": null
}
```

---

### GET `/zainbox/service-subscription/subscriptions/all/{zainbox_code}`

Returns all (active and inactive) subscriptions for a Zainbox, optionally filtered by service name.

**Auth required:** Yes (Bearer JWT)

**Path params:**

| Param          | Type   | Required | Description                                     |
| -------------- | ------ | -------- | ----------------------------------------------- |
| `zainbox_code` | string | Yes      | The Zainbox code to retrieve subscriptions for. |

**Query params:**

| Param          | Type   | Required | Description                                |
| -------------- | ------ | -------- | ------------------------------------------ |
| `service_name` | string | No       | Filter results to a specific service name. |

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": [
    {
      "id": "a3f1c2d4-58b7-4e90-bd12-1c3e5f7a9b0d",
      "zainboxCode": "STORE_Xy9Kp2mNqRtVwZ1sL",
      "serviceName": "emailNotificationForInflows",
      "isActive": true,
      "subscribedAt": "2026-01-10T08:00:00",
      "unsubscribedAt": null
    },
    {
      "id": "b7e2d3c5-69a8-4f01-ce23-2d4f6g8b0c1e",
      "zainboxCode": "STORE_Xy9Kp2mNqRtVwZ1sL",
      "serviceName": "emailNotificationForSuccessfulTransfers",
      "isActive": false,
      "subscribedAt": "2026-01-10T08:05:00",
      "unsubscribedAt": "2026-03-15T12:30:00"
    },
    {
      "id": "c9f4e5d6-70b9-4102-df34-3e5g7h9c1d2f",
      "zainboxCode": "STORE_Xy9Kp2mNqRtVwZ1sL",
      "serviceName": "emailNotificationForFailedTransfers",
      "isActive": true,
      "subscribedAt": "2026-02-01T09:15:00",
      "unsubscribedAt": null
    }
  ]
}
```

---

### GET `/zainbox/service-subscription/subscriptions/active/{zainbox_code}`

Returns only active subscriptions for a Zainbox.

**Auth required:** Yes (Bearer JWT)

**Path params:**

| Param          | Type   | Required | Description                                            |
| -------------- | ------ | -------- | ------------------------------------------------------ |
| `zainbox_code` | string | Yes      | The Zainbox code to retrieve active subscriptions for. |

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": [
    {
      "id": "a3f1c2d4-58b7-4e90-bd12-1c3e5f7a9b0d",
      "zainboxCode": "STORE_Xy9Kp2mNqRtVwZ1sL",
      "serviceName": "emailNotificationForInflows",
      "isActive": true,
      "subscribedAt": "2026-01-10T08:00:00",
      "unsubscribedAt": null
    },
    {
      "id": "c9f4e5d6-70b9-4102-df34-3e5g7h9c1d2f",
      "zainboxCode": "STORE_Xy9Kp2mNqRtVwZ1sL",
      "serviceName": "emailNotificationForFailedTransfers",
      "isActive": true,
      "subscribedAt": "2026-02-01T09:15:00",
      "unsubscribedAt": null
    }
  ]
}
```

---

## 4. Virtual Accounts — Static

All routes are prefixed with `/virtual-account`. All require **Bearer auth**.

---

### POST `/virtual-account/create/request`

Creates a permanent (static) virtual account linked to a real person's KYC details.

**Auth required:** Yes (Bearer JWT)

**Request body:**

| Field          | Type   | Required | Description                                                                                     |
| -------------- | ------ | -------- | ----------------------------------------------------------------------------------------------- |
| `bankType`     | string | Yes      | The bank provider to issue the virtual account from (e.g. `"ZainBank"`).                        |
| `zainboxCode`  | string | Yes      | The code of the Zainbox to associate this account with.                                         |
| `firstName`    | string | Yes      | Account holder's first name. Minimum 3 characters.                                              |
| `middleName`   | string | No       | Account holder's middle name.                                                                   |
| `surname`      | string | Yes      | Account holder's surname. Minimum 3 characters.                                                 |
| `email`        | string | Yes      | Account holder's email address.                                                                 |
| `mobileNumber` | string | Yes      | Nigerian phone number. Format: `+234XXXXXXXXXX`, `234XXXXXXXXXX`, or `0XXXXXXXXXX` (07xx–09xx). |
| `dob`          | string | Yes      | Date of birth in `DD-MM-YYYY` format (e.g. `"15-06-1990"`).                                     |
| `gender`       | string | Yes      | Account holder's gender (e.g. `"M"` or `"F"`).                                                  |
| `address`      | string | Yes      | Account holder's residential address.                                                           |
| `title`        | string | Yes      | Account holder's title (e.g. `"Mr"`, `"Mrs"`).                                                  |
| `state`        | string | Yes      | State of residence.                                                                             |
| `bvn`          | string | Yes      | Bank Verification Number — exactly 11 digits, starting with 22xxx                               |

```json
{
  "bankType": "ZainBank",
  "zainboxCode": "STORE_Xy9Kp2mNqRtVwZ1sL",
  "firstName": "Muhammad",
  "middleName": "Ahmad",
  "surname": "Abdullahi",
  "email": "maa@example.com",
  "mobileNumber": "08012345678",
  "dob": "15-06-1990",
  "gender": "M",
  "address": "123 Main Street, Lagos",
  "title": "Mr",
  "state": "Lagos",
  "bvn": "12345678901"
}
```

**Response `200 OK`:** Virtual account details from the ZainBank service (account number, account name, bank code, etc.)

**Error responses:**

**`400 Bad Request`** — invalid ZainboxCode:

```json
{
  "status": "400 Bad Request",
  "code": "04",
  "description": "Invalid ZainboxCode",
  "data": null
}
```

**`400 Bad Request`** — zainbox is not active:

```json
{
  "status": "400 Bad Request",
  "code": "35",
  "description": "Zainbox is not active",
  "data": null
}
```

---

### POST `/virtual-account/update/bvn`

Updates the BVN for an existing virtual account.

**Auth required:** Yes (Bearer JWT)

**Request body:**

| Field           | Type   | Required | Description                              |
| --------------- | ------ | -------- | ---------------------------------------- |
| `zainboxCode`   | string | Yes      | The Zainbox code the account belongs to. |
| `accountNumber` | string | Yes      | The virtual account number to update.    |
| `bvn`           | string | Yes      | The new 11-digit BVN.                    |

```json
{
  "zainboxCode": "STORE_Xy9Kp2mNqRtVwZ1sL",
  "accountNumber": "0123456789",
  "bvn": "12345678901"
}
```

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": null
}
```

**Error responses:**

**`400 Bad Request`** — invalid zainbox code:

```json
{
  "status": "400 Bad Request",
  "code": "02",
  "description": "Invalid zainbox code",
  "data": null
}
```

**`404 Not Found`** — account not found under zainbox:

```json
{
  "status": "404 Not Found",
  "code": "04",
  "description": "Account not found under zainbox",
  "data": null
}
```

**`502 Bad Gateway`** — application error:

```json
{
  "status": "502 Bad Gateway",
  "code": "20",
  "description": "Application error",
  "data": null
}
```

---

### PATCH `/virtual-account/change/account/status`

Activates or deactivates a static virtual account.

**Auth required:** Yes (Bearer JWT)

**Request body:**

| Field           | Type    | Required | Description                                               |
| --------------- | ------- | -------- | --------------------------------------------------------- |
| `zainboxCode`   | string  | Yes      | The Zainbox code the account belongs to.                  |
| `accountNumber` | string  | Yes      | The 10-digit virtual account number to update.            |
| `status`        | boolean | Yes      | `true` to activate the account, `false` to deactivate it. |

```json
{
  "zainboxCode": "STORE_Xy9Kp2mNqRtVwZ1sL",
  "accountNumber": "0123456789",
  "status": true
}
```

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "Successfully Updated",
  "data": null
}
```

**Error responses:**

**`400 Bad Request`** — error while updating status (account not found or wrong zainbox):

```json
{
  "status": "400 Bad Request",
  "code": "04",
  "description": "Error while updating status",
  "data": null
}
```

---

### GET `/virtual-account/wallet/deposit/verify/v2/{txn_ref}`

Verifies the status of a deposit transaction by its merchant transaction reference.

**Auth required:** Yes (Bearer JWT)

**Path params:**

| Param     | Type   | Required | Description                                    |
| --------- | ------ | -------- | ---------------------------------------------- |
| `txn_ref` | string | Yes      | The merchant transaction reference to look up. |

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "Successful",
  "data": {
    "txnType":                  "deposit",
    "sender":                   "Amina Yusuf",
    "depositedAmount":          "150000",
    "txnChargesAmount":         "7100",
    "amountAfterCharges":       "142900",
    "senderName":               "Amina Yusuf",
    "narration":                "Payment for order #4471",
    "zainboxCode":              "STORE_Xy9Kp2mNqRtVwZ1sL",
    "zainboxName":              "STORE_Xy9Kp2mNqRtVwZ1sL",
    "beneficiaryAccountName":   "7760000001",
    "beneficiaryAccountNumber": "7760000001",
    "paymentRef":               "090405260601123456789",
    "txnRef":                   "ORDER_4471_DEP",
    "txnDate":                  "2026-06-01 10:30:00",
    "bankName":                 "zainBank",
    "paymentDate":              "2026-06-01 10:29:45"
  }
}
```

> **Note:** `zainboxName` and `beneficiaryAccountName` currently return the zainbox code and account number respectively (same values as `zainboxCode` / `beneficiaryAccountNumber`).

**Response `data` fields:**

| Field                      | Type              | Description                                                                           |
| -------------------------- | ----------------- | ------------------------------------------------------------------------------------- |
| `txnType`                  | string            | Transaction type: `"deposit"` for incoming deposits, `"transfer"` for outbound transfers. |
| `sender`                   | string            | Name of the person who sent the funds.                                                |
| `depositedAmount`          | string            | Gross amount received in kobo before charges.                                         |
| `txnChargesAmount`         | string            | Fees deducted from the deposited amount (in kobo).                                    |
| `amountAfterCharges`       | string            | Net amount credited after fees (in kobo).                                             |
| `senderName`               | string            | Full name of the depositor.                                                           |
| `narration`                | string            | Payment description or narration provided by the sender.                              |
| `zainboxCode`              | string            | Code of the Zainbox that received the deposit.                                        |
| `zainboxName`              | string            | Name of the Zainbox that received the deposit. (Note: may return the zainbox code)     |
| `beneficiaryAccountName`   | string            | Name on the virtual account that received the deposit. (Note: may return the account number) |
| `beneficiaryAccountNumber` | string            | Virtual account number that received the deposit.                                     |
| `paymentRef`               | string            | Bank-generated payment reference.                                                     |
| `txnRef`                   | string            | Merchant's transaction reference.                                                     |
| `txnDate`                  | string (datetime) | Date and time the transaction was processed.                                          |
| `bankName`                 | string            | Name of the bank that originated the deposit.                                         |
| `paymentDate`              | string (datetime) | Date and time the payment was created in the system.                                  |

**Error responses:**

**`404 Not Found`** — transaction reference not found:

```json
{
  "status": "404 Not Found",
  "code": "04",
  "description": "Txn not found",
  "data": null
}
```

---

## 5. Virtual Accounts — Dynamic

Prefixed with `/virtual-account`. Requires **Bearer auth**.

---

### POST `/virtual-account/dynamic/create/request`

Creates a time-limited (dynamic) virtual account for a one-time collection.

**Auth required:** Yes (Bearer JWT)

**Request body:**

| Field         | Type    | Required | Description                                                                                                                      |
| ------------- | ------- | -------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `bankType`    | string  | Yes      | The bank provider to issue the temporary account from.                                                                           |
| `amount`      | string  | Yes      | Amount to collect in kobo (smallest currency unit). Must be a numeric string. Minimum `500` (₦5.00).                             |
| `email`       | string  | Yes      | Payer's email address.                                                                                                           |
| `duration`    | integer | Yes      | Account lifetime in seconds. Must be between `60` (1 min) and `2880` (48 hrs).                                                   |
| `txnRef`      | string  | Yes      | Merchant's unique transaction reference for this payment.                                                                        |
| `zainboxCode` | string  | Yes      | The Zainbox code to collect into.                                                                                                |
| `callBackUrl` | string  | No       | URL to receive the deposit notification webhook. Falls back to the Zainbox default callback URL if omitted. Must be a valid URL. |

```json
{
  "bankType": "ZainBank",
  "amount": "50000",
  "email": "customer@example.com",
  "duration": 900,
  "txnRef": "ORDER_12345_DVA",
  "zainboxCode": "STORE_Xy9Kp2mNqRtVwZ1sL",
  "callBackUrl": "https://example.com/webhook/deposit"
}
```

**Response `200 OK` (new account):**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": {
    "txnRef":             "ORDER_12345_DVA",
    "accountNumber":      "7760000099",
    "accountName":        "Zainpay/My Online Store",
    "bankType":           "gtBank",
    "amountAfterCharges": "49250",
    "paymentStatus":      "success",
    "createdDate":        "2026-06-05 14:00:00",
    "timeToLive":         900,
    "email":              "customer@example.com",
    "zainboxCode":        "STORE_Xy9Kp2mNqRtVwZ1sL",
    "duration":           900,
    "txnChargesAmount":   "750",
    "amount":             "50000",
    "callBackUrl":        "https://example.com/webhook/deposit"
  }
}
```

**Response `200 OK` (existing unexpired account):**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "DVA status",
  "data": {
    "txnRef":             "ORDER_12345_DVA",
    "accountNumber":      "7760000099",
    "accountName":        "Zainpay/My Online Store",
    "bankType":           "zainBank",
    "amountAfterCharges": "49250",
    "paymentStatus":      "pending",
    "createdDate":        "2026-06-05 14:00:00",
    "timeToLive":         423,
    "email":              "customer@example.com",
    "zainboxCode":        "STORE_Xy9Kp2mNqRtVwZ1sL",
    "duration":           900,
    "txnChargesAmount":   "750",
    "amount":             "50000",
    "callBackUrl":        "https://example.com/webhook/deposit"
  }
}
```

**Response `data` fields (DVA object):**

| Field                | Type              | Description                                                 |
| -------------------- | ----------------- | ----------------------------------------------------------- |
| `txnRef`             | string            | The merchant transaction reference for this DVA session.    |
| `accountNumber`      | string            | The temporary virtual account number to pay into.           |
| `accountName`        | string            | Account name displayed to the payer.                        |
| `bankType`           | string            | The bank that issued the temporary account.                 |
| `amountAfterCharges` | string            | Net amount the merchant will receive after fees (in kobo).  |
| `paymentStatus`      | string            | Current payment status (e.g. `"pending"`, `"paid"`).        |
| `createdDate`        | string (datetime) | When the temporary account was created.                     |
| `timeToLive`         | integer           | Remaining lifetime of the account in seconds.               |
| `email`              | string            | Payer's email address associated with this session.         |
| `zainboxCode`        | string            | Zainbox code collecting this payment.                       |
| `duration`           | integer           | Total lifetime of the account in seconds as originally set. |
| `txnChargesAmount`   | string            | Fee amount deducted (in kobo).                              |
| `amount`             | string            | Original requested collection amount (in kobo).             |
| `callBackUrl`        | string            | Webhook URL to notify on payment completion.                |

**Error responses:**

**`400 Bad Request`** — invalid ZainboxCode:

```json
{
  "status": "400 Bad Request",
  "code": "04",
  "description": "Invalid ZainboxCode",
  "data": null
}
```

**`400 Bad Request`** — zainbox is not active:

```json
{
  "status": "400 Bad Request",
  "code": "35",
  "description": "Zainbox is not active",
  "data": null
}
```

**`400 Bad Request`** — DVA already expired:

```json
{
  "status": "400 Bad Request",
  "code": "04",
  "description": "DVA already expired",
  "data": null
}
```

**`400 Bad Request`** — amount too low to cover charges:

```json
{
  "status": "400 Bad Request",
  "code": "23",
  "description": "Amount is too low to cover charges",
  "data": null
}
```

**`502 Bad Gateway`** — upstream bank failed to create virtual account:

```json
{
  "status": "502 Bad Gateway",
  "code": "32",
  "description": "error while creating a virtual account",
  "data": null
}
```

---

### GET `/virtual-account/dynamic/deposit/status/{txnRef}`

Checks the deposit status of a dynamic virtual account.

**Auth required:** Yes (Bearer JWT)

**Path params:**

| Param    | Type   | Required | Description                                    |
| -------- | ------ | -------- | ---------------------------------------------- |
| `txnRef` | string | Yes      | The merchant transaction reference of the DVA. |

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": {
    "txnRef": "ORDER_12345",
    "status": "successful",
    "amount": 500000,
    "accountNumber": "0123456789",
    "bankType": "gtBank",
    "paymentRef": "090405260601123456789",
    "depositorName": "Amina Ahmad",
    "createdOn": "2026-06-05T10:00:00"
  }
}
```

**Error responses:**

**`502 Bad Gateway`** — application error:

```json
{
  "status": "502 Bad Gateway",
  "code": "04",
  "description": "Application error",
  "data": null
}
```

---

## 6. Wallet

Prefixed with `/virtual-account`. Requires **Bearer auth**.

---

### GET `/virtual-account/wallet/balance/v2/{account_number}`

Returns the current wallet balance including transit/pending funds for a virtual account.

**Auth required:** Yes (Bearer JWT)

**Path params:**

| Param            | Type   | Required | Description                                                   |
| ---------------- | ------ | -------- | ------------------------------------------------------------- |
| `account_number` | string | Yes      | The 10-digit virtual account number to check the balance for. |

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": {
    "accountNumber": "1234567890",
    "accountName": "Muhammad Ahmad",
    "bankCode": "000017",
    "transactionDate": "2026-06-05 14:22:10",
    "balanceAmount": 50000,
    "bankType": "ZainBank",
    "transitAmount": "0"
  }
}
```

**Response `data` fields:**

| Field             | Type              | Description                                               |
| ----------------- | ----------------- | --------------------------------------------------------- |
| `accountNumber`   | string            | The 10-digit virtual account number.                      |
| `accountName`     | string            | Name registered on the virtual account.                   |
| `bankCode`        | string            | Bank code of the issuing bank.                            |
| `transactionDate` | string (datetime) | Date of the most recent transaction on this account.      |
| `balanceAmount`   | integer           | Current available balance in **kobo**.                    |
| `bankType`        | string            | Name of the issuing bank (e.g. `"zainBank"`).             |
| `transitAmount`   | string            | Funds currently in-transit (pending settlement), in kobo. |

**Error responses:**

**`400 Bad Request`** — account not found or invalid account number:

```json
{
  "status": "400 Bad Request",
  "code": "04",
  "description": "Invalid account number or account not found",
  "data": null
}
```

---

### GET `/virtual-account/wallet/transaction/verify/{txn_ref}`

Verifies an outbound transfer transaction.

**Auth required:** Yes (Bearer JWT)

**Path params:**

| Param     | Type   | Required | Description                                   |
| --------- | ------ | -------- | --------------------------------------------- |
| `txn_ref` | string | Yes      | The merchant transaction reference to verify. |

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": {
    "destinationAccountNumber": "0123456789",
    "destinationBankCode": "058",
    "amount": "500000",
    "narration": "Payment for services",
    "txnDate": "2026-06-05T10:00:00",
    "txnStatus": "successful",
    "sourceAccountNumber": "9876543210"
  }
}
```

**Error responses:**

**`400 Bad Request`** — transaction not found:

```json
{
  "status": "400 Bad Request",
  "code": "04",
  "description": "Transaction not found",
  "data": null
}
```

**`502 Bad Gateway`** — application error:

```json
{
  "status": "502 Bad Gateway",
  "code": "05",
  "description": "Application error",
  "data": null
}
```

---

### GET `/virtual-account/wallet/transactions/{account_number}/{count?}`

Returns transaction history for a virtual account.

**Auth required:** Yes (Bearer JWT)

**Path params:**

| Param            | Type    | Required | Description                          |
| ---------------- | ------- | -------- | ------------------------------------ |
| `account_number` | string  | Yes      | The 10-digit virtual account number. |
| `count`          | integer | No       | Max records. Default: `10`.          |

**Query params:**

| Param            | Type   | Required | Description              |
| ---------------- | ------ | -------- | ------------------------ |
| `txnType`        | string | No       | Transaction type filter. |
| `paymentChannel` | string | No       | Payment channel filter.  |
| `dateFrom`       | string | No       | Start date.              |
| `dateTo`         | string | No       | End date.                |

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": [
    {
      "transactionRef": "ORDER_4471_DEP",
      "narration": "Payment received",
      "transactionType": "deposit",
      "amount": 150000,
      "balance": 500000,
      "transactionDate": "2026-06-01T10:30:00",
      "accountNumber": "7760000001",
      "bankType": "zainBank",
      "zainboxCode": "STORE_Xy9Kp2mNqRtVwZ1sL"
    }
  ]
}
```

---

### GET `/virtual-account/wallet/transaction/reconcile/bank-deposit`

Reconciles a bank deposit that was not credited.

**Auth required:** Yes (Bearer JWT)

**Query params:**

| Param              | Type   | Required | Description                                                       |
| ------------------ | ------ | -------- | ----------------------------------------------------------------- |
| `bankType`         | string | Yes      | `moniepoint`, `gtBank` or `fidelity`.                                  |
| `verificationType` | string | Yes      | `ReferenceNumber` or `AccountNumber`.                             |
| `accountNumber`    | string | Yes      | Account number to check.                                          |
| `sessionId`        | string | No       | Session/reference ID (required for reference-based verification). |

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": null
}
```

**Error responses:**

```json
{
  "status": "404 Not Found",
  "code": "20",
  "description": "Account not found",
  "data": null
}
```

```json
{
  "status": "502 Bad Gateway",
  "code": "20",
  "description": "Failed to verify deposit",
  "data": null
}
```

---

### GET `/virtual-account/wallet/transaction/reconcile/card-payment`

Reconciles a card payment transaction.

**Auth required:** Yes (Bearer JWT)

**Query params:**

| Param    | Type   | Required | Description                                      |
| -------- | ------ | -------- | ------------------------------------------------ |
| `txnRef` | string | Yes      | The merchant transaction reference to reconcile. |

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": null
}
```

---

## 7. Payouts / Funds Transfer

All routes are prefixed with `/bank`. All require **Bearer auth**.

---

### GET `/bank/name-enquiry`

Verifies a bank account holder's name before initiating a transfer.

**Auth required:** Yes (Bearer JWT)

**Query params:**

| Param           | Type   | Required | Description                                  |
| --------------- | ------ | -------- | -------------------------------------------- |
| `bankCode`      | string | Yes      | The 6-character bank code.                   |
| `accountNumber` | string | Yes      | The 10-digit bank account number to look up. |

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": {
    "accountNumber": "0123456789",
    "accountName": "Muhammad Ahmad",
    "bankCode": "000014"
  }
}
```

**Response `data` fields:**

| Field           | Type   | Description                                                    |
| --------------- | ------ | -------------------------------------------------------------- |
| `accountNumber` | string | The queried 10-digit bank account number.                      |
| `accountName`   | string | Registered name of the account holder as returned by the bank. |
| `bankCode`      | string | 6-character bank code of the account's bank.                   |

**Error responses:**

**`400 Bad Request`** — invalid account / account not found:

```json
{
  "status": "400 Bad Request",
  "code": "20",
  "description": "invalid Account",
  "data": null
}
```

**`502 Bad Gateway`** — name enquiry service unreachable:

```json
{
  "status": "502 Bad Gateway",
  "code": "20",
  "description": "Name enquiry not reachable",
  "data": null
}
```

---

### POST `/bank/transfer/v2`

Initiates a funds transfer from a virtual account to a destination bank account.

**Auth required:** Yes (Bearer JWT)

**Request body:**

| Field                      | Type   | Required | Description                                                           |
| -------------------------- | ------ | -------- | --------------------------------------------------------------------- |
| `destinationAccountNumber` | string | Yes      | The 10-digit account number of the beneficiary.                       |
| `destinationBankCode`      | string | Yes      | The bank code of the destination bank. 3–6 characters.                |
| `sourceAccountNumber`      | string | Yes      | The 10-digit virtual account to debit. Must differ from destination.  |
| `sourceBankCode`           | string | Yes      | The bank code of the source virtual account. 3–6 characters.          |
| `amount`                   | string | Yes      | Transfer amount in kobo as a numeric string. Minimum `500` (₦5.00).   |
| `txnRef`                   | string | Yes      | Merchant's unique transaction reference. Minimum 10 characters.       |
| `zainboxCode`              | string | Yes      | The Zainbox the source account belongs to.                            |
| `callBackUrl`              | string | No       | URL to receive the transfer status notification. Must be a valid URL. |
| `narration`                | string | No       | Transfer description / payment narration.                             |

```json
{
  "destinationAccountNumber": "0123456789",
  "destinationBankCode": "000014",
  "sourceAccountNumber": "9876543210",
  "sourceBankCode": "090976",
  "amount": "50000",
  "txnRef": "TXN_PAYOUT_001",
  "zainboxCode": "STORE_Xy9Kp2mNqRtVwZ1sL",
  "callBackUrl": "https://example.com/webhook/transfer",
  "narration": "Payment for invoice #001"
}
```

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "Funds transfer was successful",
  "data": {
    "txnRef":                   "TXN_PAYOUT_001",
    "destinationAccountNumber": "0123456789",
    "destinationAccountName":   "Muhammad Ahmad",
    "destinationBankCode":      "000014",
    "sourceAccountNumber":      "9876543210",
    "sourceBankAccountName":    "ZainBank",
    "sourceBankCode":           "090976",
    "amount":                   "50000",
    "txnFee":                   "5000",
    "totalTxnAmount":           "55000",
    "narration":                "Payment for invoice #001",
    "paymentRef":               "090405260601123456789",
    "callBackUrl":              "https://example.com/webhook/transfer",
    "zainboxCode":              "STORE_Xy9Kp2mNqRtVwZ1sL",
    "status":                   "success",
    "txnDate":                  "2026-06-05 14:22:10 UTC"
  }
}
```

**Error responses:**

**`400 Bad Request`** — source and destination accounts are the same:

```json
{
  "status": "400 Bad Request",
  "code": "33",
  "description": "source account and destination account are same",
  "data": null
}
```

**`400 Bad Request`** — auto-settlement is enabled, manual transfer disabled:

```json
{
  "status": "400 Bad Request",
  "code": "04",
  "description": "Funds Transfer is Disabled for Auto Settlement Enabled Zainbox",
  "data": null
}
```

**`400 Bad Request`** — invalid source account number or zainbox code:

```json
{
  "status": "400 Bad Request",
  "code": "20",
  "description": "Invalid Source Account Number or ZainboxCode",
  "data": null
}
```

**`400 Bad Request`** — invalid destination account number:

```json
{
  "status": "400 Bad Request",
  "code": "24",
  "description": "invalid destination account number",
  "data": null
}
```

**`400 Bad Request`** — source account is inactive:

```json
{
  "status": "400 Bad Request",
  "code": "28",
  "description": "in active account",
  "data": null
}
```

**`400 Bad Request`** — transfer restriction active / daily limit exceeded:

```json
{
  "status": "400 Bad Request",
  "code": "34",
  "description": "Funds Transfer is Disabled for this Account",
  "data": null
}
```

**`400 Bad Request`** — insufficient wallet balance:

```json
{
  "status": "400 Bad Request",
  "code": "23",
  "description": "Insufficient wallet balance",
  "data": null
}
```

**`400 Bad Request`** — transfer failed at gateway:

```json
{
  "status": "400 Bad Request",
  "code": "04",
  "description": "Funds Transfer Failed",
  "data": null
}
```

**`400 Bad Request`** — payload validation failure:

```json
{
  "status": "400 Bad Request",
  "code": "04",
  "description": "Account Number must be 10 digit length",
  "data": null
}
```

### GET `/bank/list`

Returns a list of supported banks with their codes.

**Auth required:** Yes (Bearer JWT)

**Query params:** None

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": [
    {
      "code": "000014",
      "name": "Access Bank"
    }
  ]
}
```

---

### GET `/bank/transfer/network/status`

Checks transfer network availability for each supported bank.

**Auth required:** Yes (Bearer JWT)

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "Success",
  "data": [
    { "bankName": "ACCESS BANK",       "successRate": 98 },
    { "bankName": "GTBANK",            "successRate": 95 },
    { "bankName": "ZENITH BANK",       "successRate": 97 },
    { "bankName": "FCMB",              "successRate": 90 },
    { "bankName": "WEMA BANK",         "successRate": 88 },
    { "bankName": "POLARIS BANK",      "successRate": 75 },
    { "bankName": "STERLING BANK",     "successRate": 80 },
    { "bankName": "FIDELITY BANK",     "successRate": 85 },
    { "bankName": "MONIEPOINT",        "successRate": 92 },
    { "bankName": "OPAY",              "successRate": 0  },
    { "bankName": "UNITY BANK",        "successRate": 0  }
  ]
}
```

> **Note:** `successRate` is a percentage (0–100) representing recent transfer success for that bank. A value of `0` indicates the bank is currently unavailable or experiencing issues.

**Response `data` fields (each item):**

| Field        | Type    | Description                                                                         |
| ------------ | ------- | ----------------------------------------------------------------------------------- |
| `bankName`   | string  | Display name of the bank (uppercase).                                               |
| `successRate`| integer | Recent transfer success rate as a percentage (0–100). `0` means currently down.     |

---

## 8. Card Payments

All routes are prefixed with `/zainbox/card`.

The card payment flow has two entry points (standard and Inline-JS) followed by a multi-step validation sequence.

---

### POST `/zainbox/card/initialize/payment`

Initializes a card payment session using the standard merchant JWT.

**Auth required:** Yes (Bearer JWT — `access-token`)

**Request body:**

| Field                   | Type             | Required | Description                                                                                                       |
| ----------------------- | ---------------- | -------- | ----------------------------------------------------------------------------------------------------------------- |
| `zainboxCode`           | string           | Yes      | The Zainbox code to associate this payment with.                                                                  |
| `txnRef`                | string           | Yes      | Merchant's unique transaction reference. Minimum 10 characters.                                                   |
| `mobileNumber`          | string           | Yes      | Payer's Nigerian phone number. Format: `+234XXXXXXXXXX`, `234XXXXXXXXXX`, or `0XXXXXXXXXX` (07xx–09xx).           |
| `emailAddress`          | string           | Yes      | Payer's email address.                                                                                            |
| `callBackUrl`           | string           | Yes      | URL to redirect / notify after payment. Must be a valid URL.                                                      |
| `amount`                | string           | Yes      | Amount to charge in kobo as a numeric string. Minimum `500` (₦5.00).                                              |
| `allowRecurringPayment` | boolean          | No       | When `true`, enables tokenized recurring payments. Defaults to `false`.                                           |
| `logoUrl`               | string           | No       | URL of the merchant logo shown on the payment page. Must be a valid URL.                                          |
| `currencyCode`          | string           | No       | ISO 4217 currency code. Defaults to `"NGN"`.                                                                      |
| `paymentChannels`       | array of strings | No       | Allowed payment channels. Each value must be `"card"` or `"bank_transfer"`. If omitted, all channels are enabled. |

```json
{
  "zainboxCode": "STORE_Xy9Kp2mNqRtVwZ1sL",
  "txnRef": "ORDER_PAY_001",
  "mobileNumber": "08012345678",
  "emailAddress": "customer@example.com",
  "callBackUrl": "https://example.com/payment/complete",
  "amount": "50000",
  "allowRecurringPayment": false,
  "logoUrl": "https://example.com/logo.png",
  "currencyCode": "NGN",
  "paymentChannels": ["card", "bank_transfer"]
}
```

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "card processing initialization",
  "data": "https://zainpay.ng/card-payment/redirect?e=1751032215a3f1c2d458b74e90bd121c3e5f7a9b0d"
}
```

> **Note:** `data` is a plain string — the redirect URL to the card payment frontend. The session ID is embedded at the end. Redirect the customer's browser to this URL to proceed with payment.

**Error responses:**

```json
{
  "status": "400 Bad Request",
  "code": "04",
  "description": "Invalid ZainboxCode",
  "data": null
}
```

```json
{
  "status": "400 Bad Request",
  "code": "35",
  "description": "Zainbox is not active",
  "data": null
}
```

---

### POST `/zainbox/card/recurring/purchase`

Charges a previously tokenized card without re-entering card details.

**Auth required:** Yes (Bearer JWT — `access-token`)

**Request body:**

| Field          | Type   | Required | Description                                                               |
| -------------- | ------ | -------- | ------------------------------------------------------------------------- |
| `zainboxCode`  | string | Yes      | The Zainbox code to associate this payment with.                          |
| `txnRef`       | string | Yes      | Merchant's unique transaction reference. Minimum 10 characters.           |
| `mobileNumber` | string | Yes      | Payer's Nigerian phone number.                                            |
| `emailAddress` | string | Yes      | Payer's email address.                                                    |
| `callBackUrl`  | string | Yes      | URL to redirect / notify after payment. Must be a valid URL.              |
| `amount`       | string | Yes      | Amount to charge in kobo as a numeric string. Minimum `500` (₦5.00).      |
| `cardToken`    | string | Yes      | Token from a prior successful payment with `allowRecurringPayment: true`. |
| `logoUrl`      | string | No       | URL of the merchant logo shown on the payment page.                       |
| `currencyCode` | string | No       | ISO 4217 currency code. Defaults to `"NGN"`.                              |

```json
{
  "zainboxCode": "STORE_Xy9Kp2mNqRtVwZ1sL",
  "txnRef": "RECUR_PAY_002",
  "mobileNumber": "08012345678",
  "emailAddress": "customer@example.com",
  "callBackUrl": "https://example.com/payment/complete",
  "amount": "50000",
  "cardToken": "tok_1a2b3c4d5e6f",
  "logoUrl": "https://example.com/logo.png",
  "currencyCode": "NGN"
}
```

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "card processing initialization",
  "data": "https://zainpay.ng/card-payment/redirect?e=1751032215a3f1c2d458b74e90bd121c3e5f7a9b0d"
}
```

> **Note:** Same shape as `POST /zainbox/card/initialize/payment` — `data` is a plain redirect URL string.

**Error responses:**

```json
{
  "status": "400 Bad Request",
  "code": "99",
  "description": "Payload validation failure",
  "data": null
}
```

```json
{
  "status": "406 Not Acceptable",
  "code": "406",
  "description": "Card service not available",
  "data": null
}
```

---

## 9. Settlement

All routes are prefixed with `/zainbox`. All require **Bearer auth**.

---

### GET `/zainbox/settlement`

Returns the settlement configuration for a Zainbox.

**Auth required:** Yes (Bearer JWT)

**Query params:**

| Param         | Type   | Required | Description                     |
| ------------- | ------ | -------- | ------------------------------- |
| `zainboxCode` | string | Yes      | The unique code of the Zainbox. |

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "Successful",
  "data": {
    "name": "Daily Settlement",
    "zainbox": "STORE_Xy9Kp2mNqRtVwZ1sL",
    "schedulePeriod": "Daily",
    "scheduleType": "T1",
    "settlementAccounts": [
      {
        "bankCode": "058",
        "accountNumber": "0123456789",
        "percentage": "100"
      }
    ]
  }
}
```

**Error responses:**

```json
{
  "status": "404 Not Found",
  "code": "03",
  "description": "No settlement configuration found for this zainbox",
  "data": null
}
```

```json
{
  "status": "502 Bad Gateway",
  "code": "04",
  "description": "Application error",
  "data": null
}
```

---

### POST `/zainbox/settlement`

Creates a settlement configuration for a Zainbox.

**Auth required:** Yes (Bearer JWT)

**Request body:**

| Field                                   | Type    | Required | Description                                                                                         |
| --------------------------------------- | ------- | -------- | --------------------------------------------------------------------------------------------------- |
| `name`                                  | string  | Yes      | Configuration name.                                                                                 |
| `scheduleType`                          | string  | Yes      | `T1` = daily, `T7` = weekly, `T30` = monthly.                                                       |
| `schedulePeriod`                        | string  | Yes      | For T1: `"Daily"`. For T7: day of week (e.g. `"monday"`). For T30: date 1–31 or `"lastDayOfMonth"`. |
| `description`                           | string  | No       | Free-text description.                                                                              |
| `zainboxCode`                           | string  | Yes      | The unique code of the Zainbox.                                                                     |
| `status`                                | boolean | Yes      | Enable this config immediately.                                                                     |
| `settlementAccountList`                 | array   | Yes      | List of destination accounts. Must be non-empty; percentages must sum to 100.                       |
| `settlementAccountList[].bankCode`      | string  | Yes      | CBN bank code of the destination.                                                                   |
| `settlementAccountList[].accountNumber` | string  | Yes      | Destination account number.                                                                         |
| `settlementAccountList[].percentage`    | string  | Yes      | Percentage of funds to route here (e.g. `"100"`).                                                   |

```json
{
  "name": "Daily Settlement",
  "scheduleType": "T1",
  "schedulePeriod": "Daily",
  "description": "Settle funds daily to primary account",
  "zainboxCode": "STORE_Xy9Kp2mNqRtVwZ1sL",
  "status": true,
  "settlementAccountList": [
    {
      "bankCode": "000014",
      "accountNumber": "0123456789",
      "percentage": "100"
    }
  ]
}
```

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": null
}
```

**Error responses:**

```json
{
  "status": "404 Not Found",
  "code": "02",
  "description": "Invalid zainbox code",
  "data": null
}
```

```json
{
  "status": "502 Bad Gateway",
  "code": "04",
  "description": "Application error",
  "data": null
}
```

---

### GET `/zainbox/settlement/history/{zainboxCode}`

Returns settlement payment history for a Zainbox.

**Auth required:** Yes (Bearer JWT)

**Path params:**

| Param         | Type   | Required | Description                     |
| ------------- | ------ | -------- | ------------------------------- |
| `zainboxCode` | string | Yes      | The unique code of the Zainbox. |

**Query params:**

| Param      | Type    | Required | Description                  |
| ---------- | ------- | -------- | ---------------------------- |
| `count`    | integer | No       | Max records. Default: `10`.  |
| `dateFrom` | string  | No       | Start date filter. Date format: `YYYY-MM-DD`.  |
| `dateTo`   | string  | No       | End date filter. Date format: `YYYY-MM-DD`.    |
| `status`   | string  | No       | Filter by settlement status. |

**Response `200 OK`:**

```json
{
  "status": "200 OK",
  "code": "00",
  "description": "successful",
  "data": [
    {
      "id": "a3f1c2d4-58b7-4e90-bd12-1c3e5f7a9b0d",
      "zainboxCode": "STORE_Xy9Kp2mNqRtVwZ1sL",
      "merchantId": "f7b3c2d1-4a8e-4f09-bc12-2e3d5f7a9b0c",
      "amount": "500000",
      "txnRef": "SETTLE_001",
      "status": "success",
      "description": "Daily settlement",
      "createdOn": "2026-06-01T10:30:00",
      "destinationAccountNumber": "0123456789",
      "destinationBankCode": "000014",
      "destinationAccountName": "Muhammad Ahmad",
      "paymentChannel": "interBankTransfer",
      "settlementType": "T1",
      "zainboxName": "My Online Store"
    }
  ]
}
```

**Error `400 Bad Request`** — invalid zainbox code:

```json
{
  "status": "400 Bad Request",
  "code": "04",
  "description": "Invalid ZainboxCode",
  "data": null
}
```

---

## Enum Reference

### BankType

`gtBank` | `fidelity` | `moniepoint` 

### PaymentChannel

`virtualAccountDeposit` | `cardPayment` | `pos` | `interBankTransfer` | `account2AccountTransfer`

### SettlementType

`T1` (daily) | `T7` (weekly, specify day of week) | `T30` (monthly, specify date)

### CurrencyCode

`NGN` | `USD` | `GBP` | `EUR`

### CardPaymentTxnStatus

`successful` | `failed` | `pending` | `reversed`

### FundTransferStatus

`success` | `failed` | `pending` | `processing`

### DepositVerificationType

`ReferenceNumber` | `AccountNumber`

### ZainboxServiceName

`emailNotificationForInflows` | `emailNotificationForSuccessfulTransfers` | `emailNotificationForFailedTransfers` | `emailNotificationForReversedTransfers`

---

## Response Code Reference

| Code | Meaning                                                                   |
| ---- | ------------------------------------------------------------------------- |
| `00` | Success                                                                   |
| `04` | Invalid / expired resource / application error / transfer failed          |
| `05` | Internal config error (destination account misconfigured)                 |
| `20` | Business rule rejection / invalid account / upstream gateway error        |
| `23` | Insufficient wallet balance / amount too low to cover charges             |
| `24` | Invalid destination account number                                        |
| `28` | Inactive source account                                                   |
| `32` | Upstream bank failed to create virtual account                            |
| `33` | Source and destination account are the same                               |
| `34` | Transfer restriction active / daily limit exceeded                        |
| `35` | Zainbox is not active                                                     |

---

## HTTP Status Code Reference

| Status               | Usage                                         |
| -------------------- | --------------------------------------------- |
| `200 OK`             | Successful synchronous operations             |
| `202 Accepted`       | Async operation queued (inter-bank transfers) |
| `303 See Other`      | Browser redirect (Visa OTP flow)              |
| `400 Bad Request`    | Validation errors, business rule violations   |
| `401 Unauthorized`   | Invalid or missing auth credentials           |
| `403 Forbidden`      | Zero wallet balance                           |
| `404 Not Found`      | Resource does not exist                       |
| `406 Not Acceptable` | Processing failure (card service)             |
| `502 Bad Gateway`    | Downstream/bank service error                 |

---

## Notes for This Repository

This workspace contains a WordPress/WooCommerce plugin that integrates with the Zainpay payment APIs documented above. The endpoints and response contracts in this document are the source of truth for any future SDK, gateway, or webhook work built on top of this project.
