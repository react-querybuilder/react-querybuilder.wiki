## Removing properties

To convert a standard query object to a JSON string containing only certain properties, you can take advantage of the second parameter of the `JSON.stringify` function.

```ts
const query: RuleGroupType = {
  id: "root",
  combinator: "and",
  rules: [
    {
      field: "firstName",
      operator: "=",
      value: "Steve",
    },
  ],
};

// This will leave off the `id` and `combinator` properties:
console.log(JSON.stringify(query, ["rules", "field", "operator", "value"]));
// --> '{"rules":[{"field":"firstName","operator":"=","value":"Steve"}]}'
```

The `formatQuery` function also provides a shortcut for producing a JSON string representing everything in the query except the `id` properties:

```ts
console.log(formatQuery(query, "json_without_ids"));
// --> '{"combinator":"and","rules":[{"field":"firstName","operator":"=","value":"Steve"}]}'
```

## Adding properties

To produce a query object with additional properties, you can recursively loop through the `rules` array. In the example below (from [#226](../issues/226)), the `inputType` from the `fields` array is added to each rule.

```ts
import { Field, RuleGroupType, RuleType } from 'react-querybuilder';

const fields: Field[] = [
  { name: 'description', label: 'Description', inputType: 'string' },
  { name: 'price', label: 'Price', inputType: 'number' }
];

const processRule = (r: RuleType): RuleType & { inputType?: string } => ({
  ...r,
  inputType: fields.find((f) => f.name === r.field)?.inputType
});

const processGroup = (rg: RuleGroupType): RuleGroupType => ({
  ...rg,
  rules: rg.rules.map((r: RuleType | RuleGroupType) => {
    if (r['field' as 'id']) {
      return processRule(r as RuleType);
    }
    return processGroup(r as RuleGroupType);
  })
});

const result = processGroup(query);
```