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