For class
```cs
class Person
{
    public Guid Id { get; set; }
    public string Name { get; set; }
}
```
## `FROM` 
### Query
```cs
_qb.From<Person>().ToQueryString();
```
### Result
```sql
SELECT p."Id"   AS "Id", 
       p."Name" AS "Name" 
FROM   "Person" AS p 
```
## `SELECT` 
### Query
```cs
_qb.From<Person>()
   .Select(x => new {id = x.Id, x.Name})
   .ToQueryString();
```
### Result
```sql
SELECT p."Id"   AS "id", 
       p."Name" AS "Name" 
FROM   "Person" AS p 
```
## `SELECT` with `WHERE`
### Query
```cs
_qb.From<Person>()
   .Where(x => x.id == 5)
   .Select(x => new {id = x.Id})
   .ToQueryString();
```
### Result
```sql
SELECT p."Id" AS "id", 
FROM   "Person" AS p 
WHERE  p."Id" = 5 
```
## `SELECT DISTINCT`
### Query
```cs
_qb.From<Person>()
   .SelectDistinct(x => new {name = x.Name})
   .ToQueryString();
```
### Result
```sql
SELECT DISTINCT p."Name" AS "name" 
FROM            "Person" AS p 
```
## `DISTINCT ON`
### Query
```cs
_qb.From<Person>()
   .SelectDistinct(x => new {id = x.Id, name = x.Name}, x => x.name)
   .ToQueryString();
```
### Result
```sql
SELECT DISTINCT ON (p."Name") p."Id"   AS "id", 
                              p."Name" AS "name" 
FROM                          "Person" AS p 
```