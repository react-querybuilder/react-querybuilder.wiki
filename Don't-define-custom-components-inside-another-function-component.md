A common mistake when defining custom components for React Query Builder is to define them within the body of another function component, like this:

```tsx
const App = () => {
  // ...

  const CustomValueEditor = (props) => {
    // ...
    return <input {...} />;
  };

  return (
    <QueryBuilder
      fields={fields}
      query={query}
      handleOnChange={setQuery}
      controlElements={{
        valueEditor: CustomValueEditor
      }}
    />
  )
}
```

This is wrong and can lead to undesirable behavior, such as the value editor losing focus after each keystroke. This happens because the `CustomValueEditor` component is being redefined each time the `App` component renders. Fortunately, the fix is very simple: move the custom component declaration outside of the other function component (it can still be in the same file, just not within the function body):

```tsx
const CustomValueEditor = (props) => {
  // ...
  return <input {...} />;
};

const App = () => {
  // ...

  return (
    <QueryBuilder
      fields={fields}
      query={query}
      handleOnChange={setQuery}
      controlElements={{
        valueEditor: CustomValueEditor
      }}
    />
  )
}
```