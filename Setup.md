We recommend downloading the Web Worker JavaScript files from the jsDelivr CDN and hosting the files yourself. Ideally from your own server, your CDN, or through a service like [Cloudflare](https://developers.cloudflare.com/workers/tutorials/configure-your-cdn).

### JSQL Database Worker

- [v1.x.x](https://cdn.jsdelivr.net/npm/@codewithkyle/jsql@1/jsql.worker.js)

### Stream Parser Worker

- [v1.x.x](https://cdn.jsdelivr.net/npm/@codewithkyle/jsql@1/stream-parser.worker.js)

## JavaScript

```javascript
import db from "@codewithkyle/jsql";

// Start the database
db.start();

// Override file URLs
db.start({
    scheam: "/scheam.json", // default
    dbWorker: "/js/jsql.worker.js", // defaults to CDN
    streamWorker: "/js/stream.worker.js", // defaults to CDN
});
```

## Schema

You can control the IndexedDB schema through a static JSON file. You could also create an API endpoint if you need to lock users into different versions. Database changes are triggered by changing the `version` integer. When a version change is detected all local data will be deleted. We recommend syncing your database changes with your application update process allowing the user to restart or relaunch the app with the latest database schema, fresh data, and the latest JavaScript/CSS files.

```json
{
    "name": "demo",
    "version": 1,
    "tables": [
        {
            "name": "users",
            "keyPath": "uid",
            "columns": [
                {
                    "key": "uid",
                    "unique": true
                },
                {
                    "key": "name"
                },
                {
                    "key": "customerId"
                }
            ]
        },
        {
            "name": "orders",
            "keyPath": "id",
            "columns": [
                {
                    "key": "id",
                    "unique": true,
                    "autoIncrement": true
                },
                {
                    "key": "name"
                },
                {
                    "key": "products"
                }
            ]
        }
    ]
}
```