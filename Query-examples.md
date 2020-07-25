For class
```cs
class Person
{
    public Guid Id { get; set; }
    public string Name { get; set; }
}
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
SELECT p."id"   AS "id", 
       p."name" AS "Name" 
FROM   "person" AS p 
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
SELECT p."id" AS "id", 
FROM   "person" AS p 
WHERE  p."id" = 5 
```