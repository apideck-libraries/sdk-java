# TimeEntriesSortBy

The field on which to sort the Time Entries

## Example Usage

```java
import com.apideck.unify.models.components.TimeEntriesSortBy;

TimeEntriesSortBy value = TimeEntriesSortBy.TRANSACTION_DATE;

// Open enum: use .of() to create instances from custom string values
TimeEntriesSortBy custom = TimeEntriesSortBy.of("custom_value");
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `TRANSACTION_DATE` | transaction_date   |
| `UPDATED_AT`       | updated_at         |
| `CREATED_AT`       | created_at         |