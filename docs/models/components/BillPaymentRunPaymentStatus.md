# BillPaymentRunPaymentStatus

Status of payment

## Example Usage

```java
import com.apideck.unify.models.components.BillPaymentRunPaymentStatus;

BillPaymentRunPaymentStatus value = BillPaymentRunPaymentStatus.DRAFT;

// Open enum: use .of() to create instances from custom string values
BillPaymentRunPaymentStatus custom = BillPaymentRunPaymentStatus.of("custom_value");
```


## Values

| Name         | Value        |
| ------------ | ------------ |
| `DRAFT`      | draft        |
| `AUTHORISED` | authorised   |
| `REJECTED`   | rejected     |
| `PAID`       | paid         |
| `VOIDED`     | voided       |
| `DELETED`    | deleted      |