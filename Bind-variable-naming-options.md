Different SQL flavors have different requirements for bind variables placeholders. Some use a simple `?` character (which is what `formatQuery(query, 'parameterized')` produces by default), and others require a bind variable placeholder to start with `$` and be followed by a unique string.

The following code will produce the latter type, with each bind variable placeholder being numbered from "$1" to "$_n_", where _n_ is the number of bind variables (also, appropriately, the number of elements in the `params` array).

```ts
let i = 0;
const sql = (
  formatQuery(query, "parameterized") as ParameterizedSQL
).sql.replaceAll("?", () => {
  i++;
  return `$${i}`;
});
```

For example, if `formatQuery(query, "parameterized")` produced the following object:

```json
{
  "sql": "(firstName = ? and lastName = ?)",
  "params": ["Steve", "Vai"]
}
```

...then the code above would assign the following string to the `sql` variable:

`"(firstName = $1 and lastName = $2)"`