## Sensitive & Private Data

TODO: explain how data stored in IndexedDB restricts access to the origin domain preventing other sites from accessing the data, however, that doesn't mean it's secure. Don't store sensitive data like credit card numbers in the local database.

## SQL Injection Attacks

TODO: explain how the queries are performed on the local dataset so if the client wants to SQL inject themselves they can. Developers should never ever ever **EVER** send constructed SQL queries directly to their database.

## Malicious Code Injections

TODO: explain how most modern browsers run scripts in a sandbox environment and it's the developers job to make sure they're not introducing sketchy libraries through 3rd party code. Also recommend that they download the worker scripts and host the files themselves.