The `WHERE` clause is used to filter records. It is used to extract only those records that fulfill a specified condition.

```
SELECT * FROM table_name WHERE condition
```

> **Note:** the `WHERE` clause is not only used in `SELECT` statements.

## AND, OR and NOT Operators

The `WHERE` clause can be combined with `AND`, `OR`, and `NOT` operators. The `AND` and `OR` operators are used to filter records based on more than one condition:

- The `AND` operator displays a record if all the conditions separated by `AND` are TRUE.
- The `OR` operator displays a record if any of the conditions separated by `OR` is TRUE.
- The `NOT` operator displays a record if the condition(s) is NOT TRUE.

```
SELECT * FROM table_name WHERE condition = value OR condition = value
```

You can also combine the AND, OR and NOT operators along with using parenthesis to form complex expressions:

```
SELECT * FROM table_name WHERE condition = value AND NOT (condition = value OR condition = value)
```

### Known Limitations

Currently JSQL is limited to single top level parenthesis groups and any query preformed with nested groups will result in a `Invalid Syntax` error. Support for nested groups is currently on the project roadmap.

## Using `NULL` Values?

Use the `IS NULL` and `IS NOT NULL` operators.

```
SELECT * FROM table_name WHERE column_name IS NULL AND column_name IS NOT NULL
```

Alternatively you could use parameter injection to provide the `null` value.

```javascript
await db.query("SELECT * FROM table_name WHERE column_name = $value", { value: null });
```

## Search

The `LIKE` operator is used in a `WHERE` clause to search for a specified pattern in a column.

```
SELECT * FROM table_name WHERE column LIKE value
```

> **Note:** Search uses a modified [Bitap algorithm](https://en.wikipedia.org/wiki/Bitap_algorithm) implemented via [Fuse.js](https://fusejs.io/). Also note that we've chosen to override the Fuse.js `ignoreLocation` default to true. This means that if the columns value contains the value at any location within the string it will always be included in the output.