While developing DeepLynx, you may often find yourself in a situation where you need to retrieve certain information from the database beyond the default `SELECT * FROM table`. There are various ways to go about this, depending on your needs. This article will serve as a guide for which methods to use in which cases, as well as details on how to use the various functions in the repository layer.

## Using a Mapper Function vs. Using the Repo Layer

The first question to ask yourself is if you even need to use the dynamic repository layer to build your query, or if it is more appropriate to use a mapper function. Mapper functions should be used if you don't need any filters on your query, or if you need the same filter every time you call the query. If there is a filter that is only applied sometimes, it is better to use a repository listing function. Below are a few examples of using mapper functions.

### Mapper Function Example

Mapper functions could be used for a simple retrieval when targeting a specific node:

`SELECT * FROM type_mappings WHERE id = $1` (where $1 is mapping ID)

You also might use a mapper function with a few filters on it to retrieve only specific fields that you need:

`SELECT key, user_id, note FROM keypairs WHERE user_id = $1 AND note = $2` to fetch all key-secret pairs for a user with a specific note (only returning relevant fields)

Or you may use a mapper to apply filters from multiple tables, such as when searching for an edge based on its relationship:

``` sql
SELECT e.* FROM current_edges e
JOIN metatype_relationship_pairs mp
    ON mp.id = e.relationship_pair_id
LEFT JOIN metatype_relationships mr
    ON mp.relationship_id = mr.id
LEFT JOIN metatypes origin
    ON origin.id = mp.origin_id
LEFT JOIN metatypes destination
    ON destination.id = mp.destination_id
WHERE origin.name = $1
AND relationship.name = $2
AND destination.name = $3
```

## Using the Repository to Build Queries

If you find yourself needing something more complex or dynamic than what the mapper layer can provide, it may be time to use the repository layer for data retrieval. The repository layer builds off of the most basic mapper functions but allows for more flexibility in querying. Any interactions with the frontend query layer, graphQL, or optional filters (such as listing datasources with the parameter `timeseries=true`) are accomplished by using the repository layer. 

### Quick Reference

Below is a table describing various SQL query clauses, their repo equivalent, any arguments the method may take, and examples of those arguments. These functions will be described in more detail below the table.

<table>
<tr>
<td>Desired Output</td> <td>SQL Clause</td> <td width=60%>Repo Method</td> <td>Arguments</td> <td>Example</td>
</tr>
<!--REPO FUNCTIONS-->
<tr> <td colspan="5" style="text-align: center"> <h3> Repository-specific Functions <h3> </td> </tr>
<!--vanilla listing function-->
<tr>
<td>Select all fields from table</td>
<td>

```sql
SELECT t.*
FROM table t
```

</td>
<td>list() with no arguments</td>
<td>
N/A
</td>
<td>

```javascript
repo.list()
```

</td>
</tr>

<!--count-->
<tr>
<td>Count all rows in table</td>
<td>

```sql
SELECT COUNT(*)
FROM nodes
```

</td>
<td>count()</td>
<td>
N/A
</td>
<td>

```javascript
repo.count()
```

</td>
</tr>

<!--specific query-->
<tr>
<td>Filter on a specific column using a wrapper function from the repository</td>
<td>

```sql
WHERE thisTable.name = 'bob'
```

</td>
<td>columnName(operator, value)</td>
<td>

**operator**: comparison or matching operator for filter <br/><br/> **value**: value to match or compare to

</td>
<td>

```javascript
repo.where().name('eq', 'bob')
```

</td>
</tr>

<!--LISTING OPTIONS-->
<tr> <td colspan="5" style="text-align: center"> <h3> Listing Options <h3> </td> </tr>
<!--group by-->
<tr>
<td>Use grouping to aggregate data</td>
<td>

```sql
SELECT id, COUNT(*)
FROM nodes
GROUP BY id
```

</td>
<td>groupBy(fields, table?)</td>
<td>

**fields**: string or array of strings specifying fields to group by. <br/><br/>**table** (optional): alias of table to select from (uses default table if none specfied)

</td>
<td>

```javascript
repo.addFields('id')
    .groupBy('id')
    .count()
```

</td>
</tr>

<!--limit-->
<tr>
<td>

Limit (select first *n*) results

</td>
<td>

```sql
LIMIT 25
```

</td>
<td>list({limit})</td>
<td>

**limit**: integer specifying number of records to limit to. <br/><br/>This is one of many query options. Note that there may be another argument to `.list()` before options, as this function is repo-specific.

</td>
<td>

```javascript
repo.list({limit: 25})
```

</td>
</tr>

<!--order by-->
<tr>
<td>Order results</td>
<td>

```sql
ORDER BY name DESC
```

</td>
<td>list({sortBy, sortDesc})</td>
<td>

**sortBy**: column to sort by <br/><br/>**sortDesc**: boolean indicating whether to sort descending. Defaults to false, which sorts query in ascending order. <br/><br/>These are two of many query options. Note that there may be another argument to `.list()` before options, as this function is repo-specific.

</td>
<td>

```javascript
repo.list({sortBy: 'name', sortDesc: true})
```

</td>
</tr>

<!--offset-->
<tr>
<td>

Offset (skip first *n*) results

</td>
<td>

```sql
OFFSET 10
```

</td>
<td>list({offset})</td>
<td>

**offset**: integer specifying number of records to skip. <br/><br/>This is one of many query options. Note that there may be another argument to `.list()` before options, as this function is repo-specific.

</td>
<td>

```javascript
repo.list({offset: 10})
```

</td>
</tr>

<!--distinct-->
<tr>
<td>Eliminate duplicate records</td>
<td>

```sql
SELECT DISTINCT t.*
```

</td>
<td>list({distinct})</td>
<td>

**distinct**: boolean specifying whether to SELECT DISTINCT. <br/><br/>This is one of many query options. Note that there may be another argument to `.list()` before options, as this function is repo-specific.

</td>
<td>

```javascript
repo.list({distinct: true})
```

</td>
</tr>

<!--distinct on-->
<tr>
<td>Eliminate duplicates for one field</td>
<td>

```sql
SELECT DISTINCT ON (t.id) t.*
```

</td>
<td>list({distinct_on})</td>
<td>

**distinct_on**: string specifying column to select distinct on. <br/><br/>This is one of many query options. Note that there may be another argument to `.list()` before options, as this function is repo-specific.

</td>
<td>

```javascript
repo.list({distinct_on: 'id'})
```

</td>
</tr>

<!--SELECT-->
<tr> <td colspan="5" style="text-align: center"> <h3> Manipulating the SELECT-list <h3> </td> </tr>
<!--replace select-->
<tr>
<td>Select specific fields from table (replacing the default SELECT *)</td>
<td>

```sql
SELECT t.x, t.y, t.z
```

</td>
<td>select(fields, table?)</td>
<td>

**fields**: string or array of strings specifying fields to be selected. This replaces the default select-list. <br/><br/>**table** (optional): alias of table to select from (uses default table if none specfied)

</td>
<td>

```javascript
repo.select(['x', 'y', 'z'], 't')
```

</td>
</tr>

<!--add fields-->
<tr>
<td>Add fields to current select-list (in addition to the default SELECT *)</td>
<td>

```sql
SELECT t.*, t2.name
```

</td>
<td>addFields(fields, table?)</td>
<td>

**fields**: string or array of strings specifying fields to be selected. This adds to the default select-list. <br/><br/>**table** (optional): alias of table to select from (uses default table if none specfied)

</td>
<td>

```javascript
repo.addFields(['name'], 't2')
```

</td>
</tr>

<!--FROM-->
<tr> <td colspan="5" style="text-align: center"> <h3> Choosing Tables to Query From <h3> </td> </tr>
<!--from-->
<tr>
<td>Override default table</td>
<td>

```sql
FROM new_table nt
```

</td>
<td>from(table, alias?)</td>
<td>

**table**: name of new table to select from <br/><br/>**alias** (optional): alias of new table (if none specified, alias will be auto-generated)

</td>
<td>

```javascript
repo.from('new_table', 'nt')
```

</td>
</tr>

<!--join-->
<tr>
<td>Join two tables</td>
<td>

```sql
FROM books b
INNER JOIN authors a
ON b.author_id = a.id
```

</td>
<td>join(destination, options, origin?)</td>
<td>

**destination**: table you want to join to <br/><br/>**options**: conditions for the join clause, alias of destination table, and join type. See below for more details. <br/><br/>**origin** (optional): table you want to join from (uses default table if none specified)

</td>
<td>

```javascript
repo.from('books', 'b')
    .join('authors', {
            conditions: {origin_col: 'author_id', destination_col: 'id'}, 
            destination_alias: 'a', 
            join_type: 'INNER'
        }
    )
```

</td>
</tr>

<!--BASIC QUERYING-->
<tr> <td colspan="5" style="text-align: center"> <h3> Basic Querying <h3> </td> </tr>
<!--general query-->
<tr>
<td>Filter on a column that does not have a repo wrapper function</td>
<td>

```sql
WHERE notThisTable.name = 'bob'
```

</td>
<td>query(column, operator, value, conditions?)</td>
<td>

**column**: the column to query on <br/><br/>**operator**: comparison or matching operator for filter <br/><br/>**value**: value to match or compare to <br/><br/>**conditions**: data type (for casting value), table name and table alias (if none specified, uses default table). For details on query conditions, see below.

</td>
<td>

```javascript
repo.where()
    .query('name', 'eq', 'bob', {tableAlias: 'notThisTable'})
```

</td>
</tr>

<!--jsonb query-->
<tr>
<td>Filter on property of JSON column</td>
<td>

```sql
WHERE properties->>'name' = 'bob'
```

</td>
<td>queryJsonb(key, column, operator, string, conditions?)</td>
<td>

**key**: subproperty to filter on <br/><br/>**column**: name of JSON column which contains subproperty <br/><br/>**operator**: comparison or matching operator for filter <br/><br/>**value**: value to match or compare to <br/><br/>**conditions**: data type (for casting value), table name and table alias (if none specified, uses default table). For details on query conditions, see below.

</td>
<td>

```javascript
repo.where()
    .queryJsonb('name', 'properties', 'eq', 'bob')
```

</td>
</tr>

<!--and query-->
<tr>
<td>Combine two filters</td>
<td>

```sql
WHERE name = 'bob'
AND state = 'ID'
```

</td>
<td>query(...args).and().query(...args)</td>
<td>
N/A
</td>
<td>

```javascript
repo.where()
    .name('eq', 'bob')
    .and()
    .state('eq', 'ID')
```

</td>
</tr>

<!--or query-->
<tr>
<td>Use one filter or another</td>
<td>

```sql
WHERE name = 'bob'
OR state = 'ID'
```

</td>
<td>query(...args).or().query(...args)</td>
<td>
N/A
</td>
<td>

```javascript
repo.where()
    .name('eq', 'bob')
    .or()
    .state('eq', 'ID')
```

</td>
</tr>

<!--ADVANCED QUERYING-->
<tr> <td colspan="5" style="text-align: center"> <h3> Advanced Querying <h3> </td> </tr>
<!--and or query-->
<tr>
<td>Use one filter, then one or another</td>
<td>

```sql
WHERE containerID = 1
AND (name = 'bob' OR state = 'ID')
```

</td>
<td>and(repo)</td>
<td>

**repo**: a new repository object containing the nested filters

</td>
<td>

```javascript
repo.where()
    .containerID('eq', 1)
    .and(
        new MyRepository()
            .name('eq', 'bob')
            .or()
            .state('eq', 'ID')
    )
```

</td>
</tr>

<!--or and query-->
<tr>
<td>Use one filter or a combination of other filters</td>
<td>

```sql
WHERE containerID = 1 OR
(name = 'bob' AND state = 'ID')
```

</td>
<td>or(repo)</td>
<td>

**repo**: a new repository object containing the nested filters

</td>
<td>

```javascript
repo.where()
    .containerID('eq', 1)
    .or(
        new MyRepository()
            .name('eq', 'bob')
            .and()
            .state('eq', 'ID')
    )
```

</td>
</tr>

<!--subquery-->
<tr>
<td>Filter using a subquery</td>
<td>

```sql
WHERE import_id IN (
    SELECT sub.id
    FROM imports sub
    WHERE sub.data_source_id = 123
)
```

</td>
<td>subquery(repo)</td>
<td>

**repo**: a new repository object containing the subquery

</td>
<td>

```javascript
const sub = repo.subquery(
    new MyRepository()
        .select('id', 'sub')
        .from('imports', 'sub')
        .where()
        .query('data_source_id', 'eq', 123, {tableAlias: 'sub'})
)
repo = repo.where().import_id('in', sub)
```

</td>
</tr>

</table>

### Repository-specific Functions

### Listing Options

### Manipulating the SELECT-list

### Choosing Tables to Query From

### Basic Querying

### Advanced Querying

### Examples