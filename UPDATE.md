The `UPDATE` statement is used to modify the existing records in a table. In the SQL statement below a record is receiving a partial update meaning only the `column1` and `column2` values will be overwritten.

```
UPDATE key FROM table_name SET column1 = value1, column2 = value2
```

You can also update the entire record by providing the full model.

```
UPDATE key FROM tabe_name SET value
```

### Example

```typescript
// Partial update
await db.query("UPDATE $key FROM Customers SET column1 = $value1, column2 = $value2", { value1: "new value", value2: false, key: 4, });

// Overwrite
await db.query("UPDATE $key FROM Customers SET $value,", { value: {/*...snip...*/}, key: 4, });
```