For class
```
class Person
{
    public Guid Id { get; set; }
    public string Name { get; set; }
}
```
## `SELECT` query
```
_qb.From<Person>()
   .Select(x => new {id = x.Id, x.Name});
```
## `SELECT` with `WHERE` query
```
_qb.From<Person>()
   .Where(x => x.id == 5)
   .Select(x => new {id = x.Id})
```