DeepLynx is constantly growing and changing, and as a user of DeepLynx, you may find yourself in need of adding a new data structure to suit your needs. This page will briefly go over adding a new data structure and the necessary elements involved. These elements include the necessary data Migrations, as well as creating a Mapper, Repository and Domain Object associated with your new data structure. For more information on each of these design patterns, click the link in the heading to see the associated wiki article.

**NOTE**: any example code in this article is not complete but instead provides a general pattern for developers to follow. Looking to the existing codebase for more specific examples of this code in action may prove helpful alongside this guide.
## [Data Migration](Migrations)

Once you have decided on a data structure to add, the next step is creating the appropriate underlying SQL structure. This can be done by adding a new migration file. Migration files are raw SQL files used to create, update and delete SQL table structure or SQL functions. These files are executed upon application startup and they run in alphanumeric order. If the most recent file in the migrations folder was `075_some_structure.sql`, best practice is to name your migration file `076_new_structure.sql` to ensure that all table dependencies are properly created. A few things to note when creating a new table in the database:

- There is a possibility that this migration may be run multiple times. As such, in order to avoid creation errors, it is best practice to execute a `DROP TABLE IF EXISTS` statement before creating a table, and to use `CREATE TABLE IF NOT EXISTS` when creating the table.
- DeepLynx is built on Postgres. For guidance on Postgres table creation syntax, visit [this link](https://www.postgresql.org/docs/current/sql-createtable.html).
- Some migrations may be used to alter existing data structures. If you create your data structure and find that there is something missing, instead of altering the original migration, create a new one. In the example case from above, you could name this new migration `077_new_structure_fix.sql`.
- Migrations are executed one statement at time. Make sure that each SQL statement ends with a semicolon to avoid execution errors.
- It is common practice to include created_at/by and modified_at/by columns in your database table. See the example below.

Here is an example of what these migration may look like:

``` sql
-- 076_new_structure.sql
DROP TABLE IF EXISTS new_structure;

CREATE TABLE IF NOT EXISTS new_structure (
    -- column name followed by datatype and any constraints
    id bigserial,
    container_id bigint REFERENCES containers(id) ON UPDATE CASCADE ON DELETE CASCADE,
    name character varying(255) NOT NULL,
    properties jsonb,
    created_at timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
    modified_at timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by varchar NOT NULL,
    modified_by varchar NOT NULL,
    PRIMARY KEY (id)
);

-- 077_new_structure_fix.sql
ALTER TABLE new_structure ADD COLUMN status character varying(255);
```
## [Domain Object](Domain-Object-Pattern)

Once the data structure exists in the database, the structure should also be reflected as a class in the DeepLynx code base. This class is known as a Domain Object. Each domain object contains validation rules for each field in the data structure. This class will represent the data while it is outside the database and can be used to pass data from the repository to the mapper.
## [Data Mapper](Data-Mapper-Pattern)

After the data structure exists in the database, the next level of abstraction is the mapper layer. The Mapper contains methods to create, read, update, and delete data which call raw SQL queries agains the existing data structure in the database. It also contains an `Instance` method for instantiating it in other files. Below is a stripped-down example of what a mapper could look like, with just the `Instance` and `Create` methods:

``` typescript
// mapper class creation
export default class NewStructureMapper extends Mapper {
    // resultClass reflects the domain object in which data is stored outside the database
    public resultClass = NewStructure

    public static get Instance(): NewStructureMapper {
        // create an instance if there isn't one already
        if (!NewStructureMapper.instance){
            NewStructureMapper.instance = new NewStructureMapper();
        }

        return NewStructureMapper.instance;
    }
    
    public async Create(userID: string, new_struc: NewStructure): Promise<Result<NewStructure>>{
        // call the private create statement
        const n = await super.run(this.createStatement(userID, new_struc), {
            resultClass: this.resultClass
        });

        // return the errant structure if creation failed
        if (n.isError) {return Promise.resolve(Result.Pass(n))};

        // return successful promise if creation succeeded
        return Promise.resolve(Result.Success(n.value[0]));
    }

    // create statement could be used to insert one to many of these structures
    private createStatement(userID: string, ...new_strucs: NewStructure[]): string {
        // %L below represents the values being passed in
        const text = `INSERT INTO new_structure(
                        container_id,
                        name,
                        properties,
                        status,
                        created_by) VALUES %L RETURNING *`;
        const values = new_strucs.map((n) => [
            n.container_id, n.name, n.properties, n.status, userID
        ]);

        // the postgres format function combines the query with the 
        // mapped values passed in by the user
        return format(text, values);
    }
}
```

## [Repository](Repository-Pattern)

x