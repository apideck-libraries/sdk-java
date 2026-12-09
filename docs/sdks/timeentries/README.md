# Accounting.TimeEntries

## Overview

### Available Operations

* [list](#list) - List Time Entries
* [create](#create) - Create Time Entry
* [get](#get) - Get Time Entry
* [update](#update) - Update Time Entry
* [delete](#delete) - Delete Time Entry

## list

List Time Entries

### Example Usage

<!-- UsageSnippet language="java" operationID="accounting.timeEntriesAll" method="get" path="/accounting/time-entries" -->
```java
package hello.world;

import com.apideck.unify.Apideck;
import com.apideck.unify.models.components.*;
import com.apideck.unify.models.errors.*;
import com.apideck.unify.models.operations.AccountingTimeEntriesAllRequest;
import com.apideck.unify.models.operations.AccountingTimeEntriesAllResponse;
import java.lang.Exception;
import java.time.LocalDate;
import java.time.OffsetDateTime;
import java.util.Map;

public class Application {

    public static void main(String[] args) throws Exception {

        Apideck sdk = Apideck.builder()
                .consumerId("test-consumer")
                .appId("dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX")
                .apiKey(System.getenv().getOrDefault("API_KEY", ""))
            .build();

        AccountingTimeEntriesAllRequest req = AccountingTimeEntriesAllRequest.builder()
                .serviceId("salesforce")
                .companyId("12345")
                .fields("id,updated_at")
                .filter(TimeEntriesFilter.builder()
                    .updatedSince(OffsetDateTime.parse("2026-09-01T07:43:32.000Z"))
                    .startDate(LocalDate.parse("2026-09-01"))
                    .endDate(LocalDate.parse("2026-09-30"))
                    .projectId("123456")
                    .build())
                .sort(TimeEntriesSort.builder()
                    .by(TimeEntriesSortBy.TRANSACTION_DATE)
                    .direction(SortDirection.DESC)
                    .build())
                .passThrough(Map.ofEntries(
                    Map.entry("search", "San Francisco")))
                .build();


        sdk.accounting().timeEntries().list()
                .callAsStream()
                .forEach((AccountingTimeEntriesAllResponse item) -> {
                   // handle page
                });

    }
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [AccountingTimeEntriesAllRequest](../../models/operations/AccountingTimeEntriesAllRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[AccountingTimeEntriesAllResponse](../../models/operations/AccountingTimeEntriesAllResponse.md)**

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

Create Time Entry

### Example Usage

<!-- UsageSnippet language="java" operationID="accounting.timeEntriesAdd" method="post" path="/accounting/time-entries" -->
```java
package hello.world;

import com.apideck.unify.Apideck;
import com.apideck.unify.models.components.*;
import com.apideck.unify.models.errors.*;
import com.apideck.unify.models.operations.AccountingTimeEntriesAddRequest;
import com.apideck.unify.models.operations.AccountingTimeEntriesAddResponse;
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

        AccountingTimeEntriesAddRequest req = AccountingTimeEntriesAddRequest.builder()
                .timeEntry(TimeEntryInput.builder()
                    .transactionDate(OffsetDateTime.parse("2021-05-01T12:00:00.000Z"))
                    .hours(4.75)
                    .employee(LinkedEmployee.builder()
                        .id("12345")
                        .displayId("EH")
                        .displayName("Ester Henderson")
                        .build())
                    .supplier(LinkedSupplierInput.builder()
                        .id("12345")
                        .displayName("Windsurf Shop")
                        .address(Address.builder()
                            .id("123")
                            .type(Type.PRIMARY)
                            .string("25 Spring Street, Blackburn, VIC 3130")
                            .name("HQ US")
                            .line1("Main street")
                            .line2("apt #")
                            .line3("Suite #")
                            .line4("delivery instructions")
                            .line5("Attention: Finance Dept")
                            .streetNumber("25")
                            .city("San Francisco")
                            .state("CA")
                            .postalCode("94104")
                            .country("US")
                            .latitude("40.759211")
                            .longitude("-73.984638")
                            .county("Santa Clara")
                            .contactName("Elon Musk")
                            .salutation("Mr")
                            .phoneNumber("111-111-1111")
                            .fax("122-111-1111")
                            .email("elon@musk.com")
                            .website("https://elonmusk.com")
                            .notes("Address notes or delivery instructions.")
                            .rowVersion("1-12345")
                            .build())
                        .build())
                    .userId("740add2a-a703-4b8a-a670-1093919c2040")
                    .startTime(OffsetDateTime.parse("2026-09-01T09:00:00.000Z"))
                    .endTime(OffsetDateTime.parse("2026-09-01T13:30:00.000Z"))
                    .customer(LinkedCustomerInput.builder()
                        .id("12345")
                        .displayName("Windsurf Shop")
                        .email("boring@boring.com")
                        .build())
                    .projectId("12345")
                    .taskId("7be77337-feec-4458-bb1b-dbaa5a4aafce")
                    .item(LinkedInvoiceItem.builder()
                        .id("12344")
                        .code("120-C")
                        .name("Model Y")
                        .build())
                    .rebilling(Rebilling.builder()
                        .rebillable(true)
                        .rebillStatus(RebillStatus.BILLED)
                        .linkedTransactionId("txn_abc123")
                        .linkedTransactionLineId("line_xyz789")
                        .build())
                    .hourlyRate(75d)
                    .costRate(35d)
                    .description("Roof tear-off and underlayment")
                    .status(TimeEntryStatus.APPROVED)
                    .departmentId("12345")
                    .locationId("12345")
                    .companyId("12345")
                    .trackingCategories(List.of(
                        LinkedTrackingCategory.builder()
                            .id("123456")
                            .code("100")
                            .name("New York")
                            .parentId("123456")
                            .parentName("New York")
                            .build()))
                    .customFields(List.of(
                        CustomField.of(CustomField1.builder()
                            .id("2389328923893298")
                            .name("employee_level")
                            .refName("Marketing")
                            .description("Employee Level")
                            .value(CustomField1Value.of("Uses Salesforce and Marketo"))
                            .build())))
                    .rowVersion("1-12345")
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
                .build();

        AccountingTimeEntriesAddResponse res = sdk.accounting().timeEntries().create()
                .request(req)
                .call();

        if (res.createTimeEntryResponse().isPresent()) {
            System.out.println(res.createTimeEntryResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [AccountingTimeEntriesAddRequest](../../models/operations/AccountingTimeEntriesAddRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[AccountingTimeEntriesAddResponse](../../models/operations/AccountingTimeEntriesAddResponse.md)**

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

Get Time Entry

### Example Usage

<!-- UsageSnippet language="java" operationID="accounting.timeEntriesOne" method="get" path="/accounting/time-entries/{id}" -->
```java
package hello.world;

import com.apideck.unify.Apideck;
import com.apideck.unify.models.errors.*;
import com.apideck.unify.models.operations.AccountingTimeEntriesOneRequest;
import com.apideck.unify.models.operations.AccountingTimeEntriesOneResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Apideck sdk = Apideck.builder()
                .consumerId("test-consumer")
                .appId("dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX")
                .apiKey(System.getenv().getOrDefault("API_KEY", ""))
            .build();

        AccountingTimeEntriesOneRequest req = AccountingTimeEntriesOneRequest.builder()
                .id("<id>")
                .serviceId("salesforce")
                .fields("id,updated_at")
                .build();

        AccountingTimeEntriesOneResponse res = sdk.accounting().timeEntries().get()
                .request(req)
                .call();

        if (res.getTimeEntryResponse().isPresent()) {
            System.out.println(res.getTimeEntryResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [AccountingTimeEntriesOneRequest](../../models/operations/AccountingTimeEntriesOneRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[AccountingTimeEntriesOneResponse](../../models/operations/AccountingTimeEntriesOneResponse.md)**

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

## update

Update Time Entry

### Example Usage

<!-- UsageSnippet language="java" operationID="accounting.timeEntriesUpdate" method="patch" path="/accounting/time-entries/{id}" -->
```java
package hello.world;

import com.apideck.unify.Apideck;
import com.apideck.unify.models.components.*;
import com.apideck.unify.models.errors.*;
import com.apideck.unify.models.operations.AccountingTimeEntriesUpdateRequest;
import com.apideck.unify.models.operations.AccountingTimeEntriesUpdateResponse;
import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import java.util.Map;
import org.openapitools.jackson.nullable.JsonNullable;

public class Application {

    public static void main(String[] args) throws Exception {

        Apideck sdk = Apideck.builder()
                .consumerId("test-consumer")
                .appId("dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX")
                .apiKey(System.getenv().getOrDefault("API_KEY", ""))
            .build();

        AccountingTimeEntriesUpdateRequest req = AccountingTimeEntriesUpdateRequest.builder()
                .id("<id>")
                .timeEntryUpdateInput(TimeEntryUpdateInput.builder()
                    .employee(JsonNullable.of(null))
                    .supplier(LinkedSupplierInput.builder()
                        .id("12345")
                        .displayName("Windsurf Shop")
                        .address(Address.builder()
                            .id("123")
                            .type(Type.PRIMARY)
                            .string("25 Spring Street, Blackburn, VIC 3130")
                            .name("HQ US")
                            .line1("Main street")
                            .line2("apt #")
                            .line3("Suite #")
                            .line4("delivery instructions")
                            .line5("Attention: Finance Dept")
                            .streetNumber("25")
                            .city("San Francisco")
                            .state("CA")
                            .postalCode("94104")
                            .country("US")
                            .latitude("40.759211")
                            .longitude("-73.984638")
                            .county("Santa Clara")
                            .contactName("Elon Musk")
                            .salutation("Mr")
                            .phoneNumber("111-111-1111")
                            .fax("122-111-1111")
                            .email("elon@musk.com")
                            .website("https://elonmusk.com")
                            .notes("Address notes or delivery instructions.")
                            .rowVersion("1-12345")
                            .build())
                        .build())
                    .userId("740add2a-a703-4b8a-a670-1093919c2040")
                    .transactionDate(OffsetDateTime.parse("2021-05-01T12:00:00.000Z"))
                    .startTime(OffsetDateTime.parse("2026-09-01T09:00:00.000Z"))
                    .endTime(OffsetDateTime.parse("2026-09-01T13:30:00.000Z"))
                    .hours(4.75)
                    .customer(LinkedCustomerInput.builder()
                        .id("12345")
                        .displayName("Windsurf Shop")
                        .email("boring@boring.com")
                        .build())
                    .projectId("12345")
                    .taskId("7be77337-feec-4458-bb1b-dbaa5a4aafce")
                    .item(LinkedInvoiceItem.builder()
                        .id("12344")
                        .code("120-C")
                        .name("Model Y")
                        .build())
                    .rebilling(Rebilling.builder()
                        .rebillable(true)
                        .rebillStatus(RebillStatus.BILLED)
                        .linkedTransactionId("txn_abc123")
                        .linkedTransactionLineId("line_xyz789")
                        .build())
                    .hourlyRate(75d)
                    .costRate(35d)
                    .description("Roof tear-off and underlayment")
                    .status(TimeEntryUpdateInputStatus.APPROVED)
                    .departmentId("12345")
                    .locationId("12345")
                    .companyId("12345")
                    .trackingCategories(List.of(
                        LinkedTrackingCategory.builder()
                            .id("123456")
                            .code("100")
                            .name("New York")
                            .parentId("123456")
                            .parentName("New York")
                            .build()))
                    .customFields(List.of(
                        CustomField.of(CustomField1.builder()
                            .id("2389328923893298")
                            .name("employee_level")
                            .refName("Marketing")
                            .description("Employee Level")
                            .value(CustomField1Value.of("Uses Salesforce and Marketo"))
                            .build())))
                    .rowVersion("1-12345")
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
                .build();

        AccountingTimeEntriesUpdateResponse res = sdk.accounting().timeEntries().update()
                .request(req)
                .call();

        if (res.updateTimeEntryResponse().isPresent()) {
            System.out.println(res.updateTimeEntryResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                           | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `request`                                                                                           | [AccountingTimeEntriesUpdateRequest](../../models/operations/AccountingTimeEntriesUpdateRequest.md) | :heavy_check_mark:                                                                                  | The request object to use for the request.                                                          |

### Response

**[AccountingTimeEntriesUpdateResponse](../../models/operations/AccountingTimeEntriesUpdateResponse.md)**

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

Delete Time Entry

### Example Usage

<!-- UsageSnippet language="java" operationID="accounting.timeEntriesDelete" method="delete" path="/accounting/time-entries/{id}" -->
```java
package hello.world;

import com.apideck.unify.Apideck;
import com.apideck.unify.models.errors.*;
import com.apideck.unify.models.operations.AccountingTimeEntriesDeleteRequest;
import com.apideck.unify.models.operations.AccountingTimeEntriesDeleteResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Apideck sdk = Apideck.builder()
                .consumerId("test-consumer")
                .appId("dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX")
                .apiKey(System.getenv().getOrDefault("API_KEY", ""))
            .build();

        AccountingTimeEntriesDeleteRequest req = AccountingTimeEntriesDeleteRequest.builder()
                .id("<id>")
                .serviceId("salesforce")
                .build();

        AccountingTimeEntriesDeleteResponse res = sdk.accounting().timeEntries().delete()
                .request(req)
                .call();

        if (res.deleteTimeEntryResponse().isPresent()) {
            System.out.println(res.deleteTimeEntryResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                           | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `request`                                                                                           | [AccountingTimeEntriesDeleteRequest](../../models/operations/AccountingTimeEntriesDeleteRequest.md) | :heavy_check_mark:                                                                                  | The request object to use for the request.                                                          |

### Response

**[AccountingTimeEntriesDeleteResponse](../../models/operations/AccountingTimeEntriesDeleteResponse.md)**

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