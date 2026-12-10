# Webhook.WebhookConsumers

## Overview

### Available Operations

* [list](#list) - List webhook consumers
* [create](#create) - Add webhook consumers
* [get](#get) - Get webhook consumer
* [delete](#delete) - Remove webhook consumer

## list

List the consumers linked to a webhook subscription, in consumer id order.

With `consumer_scope: included`, the webhook receives only the events of these consumers. With `consumer_scope: excluded`, it receives the events of every consumer except these.


### Example Usage

<!-- UsageSnippet language="java" operationID="webhook.webhookConsumersAll" method="get" path="/webhook/webhooks/{id}/consumers" -->
```java
package hello.world;

import com.apideck.unify.Apideck;
import com.apideck.unify.models.errors.*;
import com.apideck.unify.models.operations.WebhookWebhookConsumersAllResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws BadRequestResponse, UnauthorizedResponse, PaymentRequiredResponse, NotFoundResponse, UnprocessableResponse, Exception {

        Apideck sdk = Apideck.builder()
                .appId("dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX")
                .apiKey(System.getenv().getOrDefault("API_KEY", ""))
            .build();


        sdk.webhook().webhookConsumers().list()
                .id("<id>")
                .limit(20L)
                .callAsStream()
                .forEach((WebhookWebhookConsumersAllResponse item) -> {
                   // handle page
                });

    }
}
```

### Parameters

| Parameter                                                                                                        | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      | Example                                                                                                          |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                             | *String*                                                                                                         | :heavy_check_mark:                                                                                               | JWT Webhook token that represents the unifiedApi and applicationId associated to the event source.               |                                                                                                                  |
| `appId`                                                                                                          | *Optional\<String>*                                                                                              | :heavy_minus_sign:                                                                                               | The ID of your Unify application                                                                                 | dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX                                                                          |
| `cursor`                                                                                                         | *JsonNullable\<String>*                                                                                          | :heavy_minus_sign:                                                                                               | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response. |                                                                                                                  |
| `limit`                                                                                                          | *Optional\<Long>*                                                                                                | :heavy_minus_sign:                                                                                               | Number of results to return. Minimum 1, Maximum 200, Default 20                                                  |                                                                                                                  |

### Response

**[WebhookWebhookConsumersAllResponse](../../models/operations/WebhookWebhookConsumersAllResponse.md)**

### Errors

| Error Type                            | Status Code                           | Content Type                          |
| ------------------------------------- | ------------------------------------- | ------------------------------------- |
| models/errors/BadRequestResponse      | 400                                   | application/json                      |
| models/errors/UnauthorizedResponse    | 401                                   | application/json                      |
| models/errors/PaymentRequiredResponse | 402                                   | application/json                      |
| models/errors/NotFoundResponse        | 404                                   | application/json                      |
| models/errors/UnprocessableResponse   | 422                                   | application/json                      |
| models/errors/APIException            | 4XX, 5XX                              | \*/\*                                 |

## create

Link up to 100 consumers to a webhook subscription per request. Consumers that are already linked are not changed.

On a webhook for all consumers, linking consumers sets `consumer_scope` to `included`: from then on the webhook receives the events of its linked consumers only. On an `included` or `excluded` webhook, the scope does not change.

Available on Enterprise plans.


### Example Usage

<!-- UsageSnippet language="java" operationID="webhook.webhookConsumersAdd" method="post" path="/webhook/webhooks/{id}/consumers" -->
```java
package hello.world;

import com.apideck.unify.Apideck;
import com.apideck.unify.models.components.AddWebhookConsumersRequest;
import com.apideck.unify.models.errors.*;
import com.apideck.unify.models.operations.WebhookWebhookConsumersAddResponse;
import java.lang.Exception;
import java.util.List;

public class Application {

    public static void main(String[] args) throws Exception {

        Apideck sdk = Apideck.builder()
                .appId("dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX")
                .apiKey(System.getenv().getOrDefault("API_KEY", ""))
            .build();

        WebhookWebhookConsumersAddResponse res = sdk.webhook().webhookConsumers().create()
                .id("<id>")
                .addWebhookConsumersRequest(AddWebhookConsumersRequest.builder()
                    .consumerIds(List.of(
                        "test_consumer_id"))
                    .build())
                .call();

        if (res.addWebhookConsumersResponse().isPresent()) {
            System.out.println(res.addWebhookConsumersResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        | Example                                                                                            |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `id`                                                                                               | *String*                                                                                           | :heavy_check_mark:                                                                                 | JWT Webhook token that represents the unifiedApi and applicationId associated to the event source. |                                                                                                    |
| `appId`                                                                                            | *Optional\<String>*                                                                                | :heavy_minus_sign:                                                                                 | The ID of your Unify application                                                                   | dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX                                                            |
| `addWebhookConsumersRequest`                                                                       | [AddWebhookConsumersRequest](../../models/components/AddWebhookConsumersRequest.md)                | :heavy_check_mark:                                                                                 | N/A                                                                                                |                                                                                                    |

### Response

**[WebhookWebhookConsumersAddResponse](../../models/operations/WebhookWebhookConsumersAddResponse.md)**

### Errors

| Error Type                            | Status Code                           | Content Type                          |
| ------------------------------------- | ------------------------------------- | ------------------------------------- |
| models/errors/BadRequestResponse      | 400                                   | application/json                      |
| models/errors/UnauthorizedResponse    | 401                                   | application/json                      |
| models/errors/PaymentRequiredResponse | 402                                   | application/json                      |
| models/errors/NotFoundResponse        | 404                                   | application/json                      |
| models/errors/ConflictResponse        | 409                                   | application/json                      |
| models/errors/UnprocessableResponse   | 422                                   | application/json                      |
| models/errors/APIException            | 4XX, 5XX                              | \*/\*                                 |

## get

Check whether a consumer is linked to a webhook subscription. Returns 404 when it is not.

### Example Usage

<!-- UsageSnippet language="java" operationID="webhook.webhookConsumersOne" method="get" path="/webhook/webhooks/{id}/consumers/{consumer_id}" -->
```java
package hello.world;

import com.apideck.unify.Apideck;
import com.apideck.unify.models.errors.*;
import com.apideck.unify.models.operations.WebhookWebhookConsumersOneResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws BadRequestResponse, UnauthorizedResponse, PaymentRequiredResponse, NotFoundResponse, UnprocessableResponse, Exception {

        Apideck sdk = Apideck.builder()
                .appId("dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX")
                .apiKey(System.getenv().getOrDefault("API_KEY", ""))
            .build();

        WebhookWebhookConsumersOneResponse res = sdk.webhook().webhookConsumers().get()
                .id("<id>")
                .consumerId("<id>")
                .call();

        if (res.getWebhookConsumerResponse().isPresent()) {
            System.out.println(res.getWebhookConsumerResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        | Example                                                                                            |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `id`                                                                                               | *String*                                                                                           | :heavy_check_mark:                                                                                 | JWT Webhook token that represents the unifiedApi and applicationId associated to the event source. |                                                                                                    |
| `consumerId`                                                                                       | *String*                                                                                           | :heavy_check_mark:                                                                                 | ID of the consumer linked to the webhook.                                                          |                                                                                                    |
| `appId`                                                                                            | *Optional\<String>*                                                                                | :heavy_minus_sign:                                                                                 | The ID of your Unify application                                                                   | dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX                                                            |

### Response

**[WebhookWebhookConsumersOneResponse](../../models/operations/WebhookWebhookConsumersOneResponse.md)**

### Errors

| Error Type                            | Status Code                           | Content Type                          |
| ------------------------------------- | ------------------------------------- | ------------------------------------- |
| models/errors/BadRequestResponse      | 400                                   | application/json                      |
| models/errors/UnauthorizedResponse    | 401                                   | application/json                      |
| models/errors/PaymentRequiredResponse | 402                                   | application/json                      |
| models/errors/NotFoundResponse        | 404                                   | application/json                      |
| models/errors/UnprocessableResponse   | 422                                   | application/json                      |
| models/errors/APIException            | 4XX, 5XX                              | \*/\*                                 |

## delete

Unlink a consumer from a webhook subscription. On an `included` webhook, the webhook stops receiving events of that consumer. On an `excluded` webhook, it starts receiving them again.

The `consumer_scope` does not change, also when no consumers are left: an `included` webhook then receives no events, and an `excluded` webhook receives the events of every consumer. Set `consumer_scope` to `all` to receive events of every consumer and remove the links.


### Example Usage

<!-- UsageSnippet language="java" operationID="webhook.webhookConsumersDelete" method="delete" path="/webhook/webhooks/{id}/consumers/{consumer_id}" -->
```java
package hello.world;

import com.apideck.unify.Apideck;
import com.apideck.unify.models.errors.*;
import com.apideck.unify.models.operations.WebhookWebhookConsumersDeleteResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws BadRequestResponse, UnauthorizedResponse, PaymentRequiredResponse, NotFoundResponse, UnprocessableResponse, Exception {

        Apideck sdk = Apideck.builder()
                .appId("dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX")
                .apiKey(System.getenv().getOrDefault("API_KEY", ""))
            .build();

        WebhookWebhookConsumersDeleteResponse res = sdk.webhook().webhookConsumers().delete()
                .id("<id>")
                .consumerId("<id>")
                .call();

        if (res.deleteWebhookConsumerResponse().isPresent()) {
            System.out.println(res.deleteWebhookConsumerResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        | Example                                                                                            |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `id`                                                                                               | *String*                                                                                           | :heavy_check_mark:                                                                                 | JWT Webhook token that represents the unifiedApi and applicationId associated to the event source. |                                                                                                    |
| `consumerId`                                                                                       | *String*                                                                                           | :heavy_check_mark:                                                                                 | ID of the consumer linked to the webhook.                                                          |                                                                                                    |
| `appId`                                                                                            | *Optional\<String>*                                                                                | :heavy_minus_sign:                                                                                 | The ID of your Unify application                                                                   | dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX                                                            |

### Response

**[WebhookWebhookConsumersDeleteResponse](../../models/operations/WebhookWebhookConsumersDeleteResponse.md)**

### Errors

| Error Type                            | Status Code                           | Content Type                          |
| ------------------------------------- | ------------------------------------- | ------------------------------------- |
| models/errors/BadRequestResponse      | 400                                   | application/json                      |
| models/errors/UnauthorizedResponse    | 401                                   | application/json                      |
| models/errors/PaymentRequiredResponse | 402                                   | application/json                      |
| models/errors/NotFoundResponse        | 404                                   | application/json                      |
| models/errors/UnprocessableResponse   | 422                                   | application/json                      |
| models/errors/APIException            | 4XX, 5XX                              | \*/\*                                 |