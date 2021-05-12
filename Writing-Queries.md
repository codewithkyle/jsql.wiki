## Using SQL

```javascript
// Query data from IndexedDB
db.query("SELECT * FROM users LIMIT 10")
    .then(users => {
        users.map(user => { console.log(user) });
    })
    .catch(error => {
        console.error(error);
    });

// Insert data into IndexedDB
db.query("INSERT INTO users VALUES ($user1, $user2)", {
    user1: {
        name: "Frank",
        email: "franky123@example.com",
    },
    user2: {
        name: "April Summers",
        email: "popartfan18@example.com",
    }
});
```

## Using the Query object

We recommend **NOT** using the raw query function. The Query object is designed to be used by the library internally. The interface can and will be broken outside of major releases. Limit your usage to debugging.

```typescript
// Build your own query object
db.raw({
    type: "SELECT",
    function: null,
    table: "users",
    columns: ["*"],
    offset: 0,
    limit: null,
    where: [
        [
            type: 1,
            columns: {
                name: ["Frank"],
            },
        ],
    ],
    values: null,
    order: null,
    set: null,
});
```