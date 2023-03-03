Plugs are components used to describe how to modify the [socket](Socket) elements (elements with `af-sock` attribute) from React.

They are used to change the content, add attributes or even override the type of corresponding HTML elements.

Plugs can only appear in a [Render](Render) component.

## Example

###### Webflow
```html
<div>
  <h3 af-sock="title">Will be overridden</h3>
</div>
```

###### React
```js
import { IndexView, indexSock as sock, Render, Plug } from "views";

export function Index() {
  return (
    <IndexView>
      <Render>
        <Plug sock={sock.title}>My Page</Plug>
      </Render>
    </IndexView>
  );
}
```

###### Result
```html
<div>
  <h3>My Page</h3>
</div>
```

A socket element is identified using a [sock tree](Sock-tree) which is automatically generated along with the view.

## Types of plugs

### `<Plug>`

The basic plug simply sets/replaces the content of the socket element.

```jsx
<Plug sock={sock.foo}>Bar</Plug>
```

The socket element itself remains unchanged, only its content is replaced with `Bar`.

```html
Before: <div af-sock="foo" id="baz">...</div>
After: <div id="baz">Bar</div>
```

The same can also be expressed as:

```jsx
<Plug sock={sock.foo} text="Bar" />
```

Content can be replaced with any JSX, including React components.

```jsx
<Plug sock={sock.foo}><Foo /></Plug>
<Plug sock={sock.foo} element={<Foo />} />
```

When no content is provided, the socket element is emptied.

### `<Swap>`

The `Swap` plug replaces the entire socket element (including its content).

```jsx
<Swap sock={sock.foo}>Bar</Plug>
```

```html
Before: <div af-sock="foo">...</div>
After: Bar
```

When no replacement is provided, the socket element is removed entirely.

### `<Proxy>`

To keep the socket element but alter it in some way at the same time, use the `Proxy` plug.

```jsx
<Proxy sock={sock.foo}>
  <div className="bar" role="heading" />
</Proxy>
```

```html
Before: <div af-sock="foo" id="someid" class="baz">...</div>
After: <div id="someid" class="baz bar" role="heading">...</div>
```

A `Proxy` plug contains a single element, called the proxy element.

Any property that isn't specified on the proxy element falls back to values from Webflow.

An empty `<Proxy />` is allowed but outputs the socket element unchanged and as such has no use case.

Attributes provided on the proxy element are merged by adding the new ones and overriding the existing ones to the socket element. One special case is `className`, which is merged by concatenating both values.

If the proxy element has no content, the content from the socket element is reused.

The type of the proxy element, `div` in this case, can also be changed - either to another primitive type or to a React component.

If a component is used, it will be rendered after all the properties have been merged and it will be able to further decide how to render the element.

A prime use case for this is replacing plain `a`-links with the `Link` component from [react-router-dom](https://reactrouter.com/en/main/components/link) for linking between views without reloading the page.

```jsx
<Proxy sock={sock.foo}>
  <Link to="/" />
</Proxy>
```

```html
Before: <a af-sock="home" href="#" class="link">Home</a>
After: <Link to="/" href="#" className="link">Home</Link>
```

## Lists and conditional rendering

Lists can be populated by repeating a plug multiple times. This will clone the socket element as siblings.

Because empty lists should remove the socket element entirely, a socket needs to be declared as having no default value.

There is no special syntax for this, it's simply an empty `Swap` plug (replaces the socket element with nothing).

```jsx
<Render>
  // Remove the default sock.item socket element.
  <Swap sock={sock.item} />

  {items.map(item => (
    <Plug sock={sock.item} key={item.id}>
      <ListItem item={item} />
    </Plug>
  )}
</Render>
```

The same applies to conditional rendering.

```jsx
<Render>
  // Don't render sock.username by default at all.
  <Swap sock={sock.username} />

  {loggedIn && <Plug sock={sock.username} text={username} />}
</Render>
```

The removal of the default element can itself be conditional as well. This example removes the "user" socket only when the user is not logged in, otherwise it keeps it and sets "user.name" inside of it.

```jsx
<Render>
  {loggedIn
    ? <Plug sock={sock.user.name} text={username} />
    : <Swap sock={sock.user} />}
</Render>
```
