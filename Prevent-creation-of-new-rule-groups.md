As a developer you may be required to maintain a flat, rule-only hierarchy within the query builder, or perhaps it should allow group creation only under certain conditions. There are several ways to accomplish this.

The simplest way to prevent creation of new groups is to hide the "+Group" button. Returning `null` from a custom `addGroupAction` function component is one way to accomplish this.

```tsx
  controlElements={{
    addGroupAction: () => null,
  }}
```

To hide the "+Group" button with CSS, use the `ruleGroup-addGroup` class which is assigned to the button by default:

```css
.ruleGroup-addGroup {
  display: none;
}
```

To show the "+Group" button at the top level, but hide it in sub-groups, spread the `props` object into the standard `ActionElement` component and return that if the `level` prop is zero; otherwise return `null` as before:

```tsx
  controlElements={{
    addGroupAction: (props) => props.level === 0 ? <ActionElement {...props} /> : null,
  }}
```

And the CSS method for the same effect:

```css
.ruleGroup .ruleGroup .ruleGroup-addGroup {
  display: none;
}
```

Another option for preventing the addition of new groups is to return `false` from the `onAddGroup` callback. (On its own, this may be a little confusing to the user since they would be able to click a "+Group" button, but nothing would happen. Probably best to combine this method with other information and behaviors that will help the user understand what's going on.)

```tsx
  onAddGroup={() => false}
```