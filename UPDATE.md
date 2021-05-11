The `UPDATE` statement is used to modify the existing records in a table.

```
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition
```

### Example

```typescript
await db.query("UPDATE Customers SET column1 = $value1, column2 = $value2 WHERE customerId = $id", { value1: "new value", value2: false, id: 4 });
```