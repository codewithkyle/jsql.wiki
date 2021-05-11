## SQL Statements

Most of the actions you need to perform on a database are done with SQL statements. The following SQL statement selects all the records in the "Customers" table:

```
SELECT * FROM Customers
```

## Supported SQL Commands:

- `SELECT` - extracts data from a database
- `UPDATE` - updates data in a database
- `DELETE` - deletes data from a database
- `INSERT INTO` - inserts new data into a database

## Injecting Parameters

Conditions are performed using the strict (`===`) operator. If you need to provide non-string values use parameter injections. In the following SQL statement the number `4` will be injected into the query:

```
SELECT * from Customers WHERE customerId = $id
```

In JavaScript you will provide the parameter to the parameters object after your query:

```typescript
const customer = await db.query("SELECT * from Customers WHERE customerId = $id", { id: 4 });
```