# Accounting.BillPaymentRuns

## Overview

### Available Operations

* [list](#list) - List Bill Payment Runs
* [create](#create) - Create Bill Payment Run
* [get](#get) - Get Bill Payment Run
* [delete](#delete) - Delete Bill Payment Run

## list

List Bill Payment Runs

### Example Usage

<!-- UsageSnippet language="java" operationID="accounting.billPaymentRunsAll" method="get" path="/accounting/bill-payment-runs" -->
```java
package hello.world;

import com.apideck.unify.Apideck;
import com.apideck.unify.models.errors.*;
import com.apideck.unify.models.operations.AccountingBillPaymentRunsAllRequest;
import com.apideck.unify.models.operations.AccountingBillPaymentRunsAllResponse;
import java.lang.Exception;
import java.util.Map;

public class Application {

    public static void main(String[] args) throws Exception {

        Apideck sdk = Apideck.builder()
                .consumerId("test-consumer")
                .appId("dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX")
                .apiKey(System.getenv().getOrDefault("API_KEY", ""))
            .build();

        AccountingBillPaymentRunsAllRequest req = AccountingBillPaymentRunsAllRequest.builder()
                .serviceId("salesforce")
                .companyId("12345")
                .passThrough(Map.ofEntries(
                    Map.entry("search", "San Francisco")))
                .fields("id,updated_at")
                .build();


        sdk.accounting().billPaymentRuns().list()
                .callAsStream()
                .forEach((AccountingBillPaymentRunsAllResponse item) -> {
                   // handle page
                });

    }
}
```

### Parameters

| Parameter                                                                                             | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `request`                                                                                             | [AccountingBillPaymentRunsAllRequest](../../models/operations/AccountingBillPaymentRunsAllRequest.md) | :heavy_check_mark:                                                                                    | The request object to use for the request.                                                            |

### Response

**[AccountingBillPaymentRunsAllResponse](../../models/operations/AccountingBillPaymentRunsAllResponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| models/errors/BadRequestResponse       | 400                                    | application/json                       |
| models/errors/UnauthorizedResponse     | 401                                    | application/json                       |
| models/errors/PaymentRequiredResponse  | 402                                    | application/json                       |
| models/errors/NotFoundResponse         | 404                                    | application/json                       |
| models/errors/MethodNotAllowedResponse | 405                                    | application/json                       |
| models/errors/UnprocessableResponse    | 422                                    | application/json                       |
| models/errors/APIException             | 4XX, 5XX                               | \*/\*                                  |

## create

Record one payment from one bank account that settles many bills, possibly of different suppliers. The API records the payment in the accounting system and does not start a bank transfer. A run cannot be changed after it is created, only deleted.

### Example Usage

<!-- UsageSnippet language="java" operationID="accounting.billPaymentRunsAdd" method="post" path="/accounting/bill-payment-runs" -->
```java
package hello.world;

import com.apideck.unify.Apideck;
import com.apideck.unify.models.components.*;
import com.apideck.unify.models.errors.*;
import com.apideck.unify.models.operations.AccountingBillPaymentRunsAddRequest;
import com.apideck.unify.models.operations.AccountingBillPaymentRunsAddResponse;
import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import java.util.Map;

public class Application {

    public static void main(String[] args) throws Exception {

        Apideck sdk = Apideck.builder()
                .consumerId("test-consumer")
                .appId("dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX")
                .apiKey(System.getenv().getOrDefault("API_KEY", ""))
            .build();

        AccountingBillPaymentRunsAddRequest req = AccountingBillPaymentRunsAddRequest.builder()
                .billPaymentRunCreateInput(BillPaymentRunCreateInput.builder()
                    .account(BillPaymentRunCreateInputBankAccount.builder()
                        .id("123456")
                        .build())
                    .transactionDate(OffsetDateTime.parse("2021-05-01T12:00:00.000Z"))
                    .payments(List.of(
                        BillPaymentRunPaymentCreateInput.builder()
                            .billId("53a7ab6e-2f1c-4bd2-9d0a-4a6f0f3c2b11")
                            .amount(49.99)
                            .build()))
                    .reference("123456")
                    .passThrough(List.of(
                        PassThroughBody.builder()
                            .serviceId("<id>")
                            .extendPaths(List.of(
                                ExtendPaths.builder()
                                    .path("$.nested.property")
                                    .value(Map.ofEntries(
                                        Map.entry("TaxClassificationRef", Map.ofEntries(
                                            Map.entry("value", "EUC-99990201-V1-00020000")))))
                                    .build()))
                            .build()))
                    .build())
                .serviceId("salesforce")
                .companyId("12345")
                .build();

        AccountingBillPaymentRunsAddResponse res = sdk.accounting().billPaymentRuns().create()
                .request(req)
                .call();

        if (res.createBillPaymentRunResponse().isPresent()) {
            System.out.println(res.createBillPaymentRunResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                             | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `request`                                                                                             | [AccountingBillPaymentRunsAddRequest](../../models/operations/AccountingBillPaymentRunsAddRequest.md) | :heavy_check_mark:                                                                                    | The request object to use for the request.                                                            |

### Response

**[AccountingBillPaymentRunsAddResponse](../../models/operations/AccountingBillPaymentRunsAddResponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| models/errors/BadRequestResponse       | 400                                    | application/json                       |
| models/errors/UnauthorizedResponse     | 401                                    | application/json                       |
| models/errors/PaymentRequiredResponse  | 402                                    | application/json                       |
| models/errors/NotFoundResponse         | 404                                    | application/json                       |
| models/errors/MethodNotAllowedResponse | 405                                    | application/json                       |
| models/errors/UnprocessableResponse    | 422                                    | application/json                       |
| models/errors/APIException             | 4XX, 5XX                               | \*/\*                                  |

## get

Get Bill Payment Run

### Example Usage

<!-- UsageSnippet language="java" operationID="accounting.billPaymentRunsOne" method="get" path="/accounting/bill-payment-runs/{id}" -->
```java
package hello.world;

import com.apideck.unify.Apideck;
import com.apideck.unify.models.errors.*;
import com.apideck.unify.models.operations.AccountingBillPaymentRunsOneRequest;
import com.apideck.unify.models.operations.AccountingBillPaymentRunsOneResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Apideck sdk = Apideck.builder()
                .consumerId("test-consumer")
                .appId("dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX")
                .apiKey(System.getenv().getOrDefault("API_KEY", ""))
            .build();

        AccountingBillPaymentRunsOneRequest req = AccountingBillPaymentRunsOneRequest.builder()
                .id("<id>")
                .serviceId("salesforce")
                .companyId("12345")
                .fields("id,updated_at")
                .build();

        AccountingBillPaymentRunsOneResponse res = sdk.accounting().billPaymentRuns().get()
                .request(req)
                .call();

        if (res.getBillPaymentRunResponse().isPresent()) {
            System.out.println(res.getBillPaymentRunResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                             | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `request`                                                                                             | [AccountingBillPaymentRunsOneRequest](../../models/operations/AccountingBillPaymentRunsOneRequest.md) | :heavy_check_mark:                                                                                    | The request object to use for the request.                                                            |

### Response

**[AccountingBillPaymentRunsOneResponse](../../models/operations/AccountingBillPaymentRunsOneResponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| models/errors/BadRequestResponse       | 400                                    | application/json                       |
| models/errors/UnauthorizedResponse     | 401                                    | application/json                       |
| models/errors/PaymentRequiredResponse  | 402                                    | application/json                       |
| models/errors/NotFoundResponse         | 404                                    | application/json                       |
| models/errors/MethodNotAllowedResponse | 405                                    | application/json                       |
| models/errors/UnprocessableResponse    | 422                                    | application/json                       |
| models/errors/APIException             | 4XX, 5XX                               | \*/\*                                  |

## delete

Delete Bill Payment Run

### Example Usage

<!-- UsageSnippet language="java" operationID="accounting.billPaymentRunsDelete" method="delete" path="/accounting/bill-payment-runs/{id}" -->
```java
package hello.world;

import com.apideck.unify.Apideck;
import com.apideck.unify.models.errors.*;
import com.apideck.unify.models.operations.AccountingBillPaymentRunsDeleteRequest;
import com.apideck.unify.models.operations.AccountingBillPaymentRunsDeleteResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Apideck sdk = Apideck.builder()
                .consumerId("test-consumer")
                .appId("dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX")
                .apiKey(System.getenv().getOrDefault("API_KEY", ""))
            .build();

        AccountingBillPaymentRunsDeleteRequest req = AccountingBillPaymentRunsDeleteRequest.builder()
                .id("<id>")
                .serviceId("salesforce")
                .companyId("12345")
                .build();

        AccountingBillPaymentRunsDeleteResponse res = sdk.accounting().billPaymentRuns().delete()
                .request(req)
                .call();

        if (res.deleteBillPaymentRunResponse().isPresent()) {
            System.out.println(res.deleteBillPaymentRunResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                   | [AccountingBillPaymentRunsDeleteRequest](../../models/operations/AccountingBillPaymentRunsDeleteRequest.md) | :heavy_check_mark:                                                                                          | The request object to use for the request.                                                                  |

### Response

**[AccountingBillPaymentRunsDeleteResponse](../../models/operations/AccountingBillPaymentRunsDeleteResponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| models/errors/BadRequestResponse       | 400                                    | application/json                       |
| models/errors/UnauthorizedResponse     | 401                                    | application/json                       |
| models/errors/PaymentRequiredResponse  | 402                                    | application/json                       |
| models/errors/NotFoundResponse         | 404                                    | application/json                       |
| models/errors/MethodNotAllowedResponse | 405                                    | application/json                       |
| models/errors/UnprocessableResponse    | 422                                    | application/json                       |
| models/errors/APIException             | 4XX, 5XX                               | \*/\*                                  |