Proxies are components used to describe how to modify the [socket](Socket) elements (elements with `af-sock` attribute) from React.

They are used to change the content, add attributes or even override the type of corresponding HTML elements.

Proxies can only appear in a [Render](Render) component.

## Example

###### Webflow
```html
<div>
  <h3 af-sock="title">Will be overridden</h3>
</div>
```

###### React
```js
import { IndexView, indexSock as sock, Render, Proxy } from "views";

export function Index() {
  return (
    <IndexView>
      <Render>
        <Proxy sock={sock.title}>My Page</Proxy>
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

A socket element is identified using a [sock enum](Sock-enum) which is automatically generated along with the view.

## Setting the content

Setting the content of the socket element is the default behavior of a proxy.

```jsx
<Proxy sock={sock.foo}>Bar</Proxy>
```

The socket element remains unchanged but its content is replaced with `Bar`.

```html
Before: <div af-sock="foo" id="baz">...</div>
After: <div id="baz">Bar</div>
```

The same can also be expressed as:

```jsx
<Proxy sock={sock.foo} text="Bar" />
```

Content can be replaced with any JSX, including React components.

```jsx
<Proxy sock={sock.foo}><Foo /></Proxy>
<Proxy sock={sock.foo} element={<Foo />} />
```

When no content is provided, the socket element will be emptied.

## Replacing the element

To replace the entire socket element, add the `replace` flag.

```jsx
<Proxy sock={sock.foo} replace>Bar</Proxy>
```

```html
Before: <div af-sock="foo">...</div>
After: Bar
```

When no replacement is provided, the element is removed.

## Merging elements

To keep the socket element but alter it at the same time (for example to add attributes), use the `merge` flag.

```jsx
<Proxy sock={sock.foo} merge>
  <div className="bar" role="heading" />
</Proxy>
```

```html
Before: <div af-sock="foo" id="someid" class="baz">...</div>
After: <div id="someid" class="baz bar" role="heading">...</div>
```

Generally, anything that isn't specified inside the proxy falls back to values from Webflow.

This means that an empty `<Proxy merge />` outputs the socket element unchanged.

Attributes are merged by adding new attributes and overriding existing ones (with one special case, `className`, which is merged by joining both values).

If the element inside proxy has no content, the original content is reused.

The type of the element, `div` in this case, can also be replaced - either with another primitive type or with a React component.

If a component is used, it will be rendered after all the details have been merged and it will be able to further decide how to render them.

A prime use case is replacing plain links with the `Link` component from [react-router-dom](https://reactrouter.com/en/main/components/link) for linking between views without reloading the page.

```jsx
<Proxy sock={sock.foo} merge>
  <Link to="/" />
</Proxy>
```

```html
Before: <a af-sock="home" href="#" class="link">Home</a>
After: <Link to="/" href="#" className="link">Home</Link>
```

## Lists and conditional rendering

Lists can be populated by repeating a proxy multiple times. This will clone the socket element as siblings.

```jsx
<Render>
  {items.map(item => (
    <Proxy sock={sock.item} key={item.id}>
      <ListItem item={item} />
    </Proxy>
  )}
  <Proxy sock={sock.item} replace />
</Render>
```

The `replace` proxy at the end is there for when the `items` list is empty. In that case the list generates no proxies and therefore another proxy is needed to prevent the socket element from being rendered unchanged. The `replace` proxy removes the socket element in that case. It has no influence on other proxies when the list is not empty.

The same applies to conditional rendering.

```jsx
<Render>
  {loggedIn
    ? <Proxy sock={sock.username} text={username} />
    : <Proxy sock={sock.username} replace />
  }
</Render>
```
