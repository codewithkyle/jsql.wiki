```typescript
interface Settings {
    schema: string,
    dbWorker: string,
    streamWorker: string,
}

interface Schema {
    name: string;
    version: number;
    tables: Array<Table>;
}

interface Table {
    name: string;
    columns: Array<Column>;
    keyPath?: string;
    autoIncrement?: boolean;
}

interface Column {
    key: string;
    unique?: boolean;
}

type SQLFunction = "COUNT" | "AVG" | "MIN" | "MAX" | "SUM";
type SQLStatement = "SELECT" | "UPDATE" | "DELETE" | "INSERT";

interface Check {
    type: number, // 0 = exclude, 1 = include
    columns: {
        [column:string]: Array<any>,
    },
};
export type Condition = Array<Check>;

interface Query {
    type: SQLStatement,
    function: SQLFunction,
    table: string,
    columns: Array<string>,
    where: Array<Condition>,
    limit: number,
    offset: number,
    order: {
        column: string,
        by: "ASC" | "DESC",
    },
    values: Array<any>,
    set: {
        [column:string]: any,
    },
}
```