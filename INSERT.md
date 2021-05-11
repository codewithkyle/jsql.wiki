The `INSERT INTO` statement is used to insert new records in a table.

**SQL statement:**

```
INSERT INTO table_name VALUES ($value1, $value2, 'exmaple')
```

**JavaScript example:**

```typescript
await db.query("INSERT INTO table_name VALUES ($value1, $value2, $value3)", { value1: "my", value2: "cool" });
```