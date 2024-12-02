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
Webflow: <div af-sock="foo" id="baz">...</div>
Output: <div id="baz">Bar</div>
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

When no content is provided, the socket element is emptied (the content is removed from the output).

### `<Swap>`

The `Swap` plug replaces not only the content but the entire socket element.

```jsx
<Swap sock={sock.foo}>Bar</Swap>
```

```html
Webflow: <div af-sock="foo">...</div>
Output: Bar
```

This is useful when adding placeholders in Webflow that should not appear on the page.

When no replacement is provided, the socket element is removed entirely.

### `<Proxy>`

To keep the socket element but alter it in some way at the same time, use the `Proxy` plug.

```jsx
<Proxy sock={sock.foo}>
  <div className="bar" role="heading" />
</Proxy>
```

```html
Webflow: <div af-sock="foo" id="someid" class="baz">...</div>
Output: <div id="someid" class="baz bar" role="heading">...</div>
```

A `Proxy` plug contains a single element, called the proxy element.

The proxy element can add/override attributes and content of the socket element. The `className` attribute is special - it's merged by concatenating both values.

If the proxy element has no content, the content from the socket element is reused (proxies are often used to add attributes without altering the content).

An empty `<Proxy />` plug is allowed, it reuses the entire socket element unchanged (effectively a nop).

The type of the proxy element, `div` in this case, can also be changed - either to another primitive type or to a React component.

If a component is used, it will be rendered with the merged properties (of the proxy and the socket element) and it will be able to further decide how to render the element.

A common use case for this is turning plain `a`-links into [react-router-dom's links](https://reactrouter.com/en/main/components/link) using the `Link` component.

```jsx
<Proxy sock={sock.foo}>
  <Link to="/" />
</Proxy>
```

```html
Webflow: <a af-sock="home" href="#" class="link">Home</a>
Output: <Link to="/" href="#" className="link">Home</Link>
```

## Lists and conditional rendering

Lists can be populated by repeating a plug multiple times. This will clone the socket element as siblings.

Because empty lists should have no instances of the socket element, a socket needs to be declared as having no default value.

There is no special syntax for this, it's done using an empty `Swap` plug, which removes the existing socket element entirely.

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

  // Render it when user is logged in.
  {loggedIn && <Plug sock={sock.username} text={username} />}
</Render>
```

The removal of the default element can itself be conditional. This example removes the `user` socket only when the user is not logged in, otherwise it sets the content of `user.name` inside of it while keeping the `user` socket. The end effect is the same but this syntax might be more readable.

```jsx
<Render>
  {loggedIn
    ? <Plug sock={sock.user.name} text={username} />
    : <Swap sock={sock.user} />}
</Render>
```

Continue reading about advanced usage in [Render](Render).