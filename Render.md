The `Render` component is used to render a part of the view's HTML while filling in the gaps using [proxies](Proxy).

## Example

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

## Function

The `IndexView` [view](View) component itself does not output the HTML of the page. It just stores it in a React context for `Render` to use.

The `Render` component has two tasks:
- Process the [proxies](Proxy) passed to it as children.
- Render the HTML from the React context using those proxies.

`Proxy` is the only type of an element that can appear inside `Render`. Using anything else will result in an error.

## Pick up after Proxy

One way to use a `Proxy` is to override the content of an element with a React component. That component can in turn use `Render` again to render the original content of the proxy.

```js
import { IndexView, indexSock as sock, Render, Proxy } from "views";

export function Index() {
  return (
    // Proxy overrides the content of <div af-sock="navbar"> with <Navbar/>
    // while storing the original content in a React context.
    <IndexView>
      <Render>
        <Proxy sock={sock.navbar} element={<Navbar />} />
      </Render>
    </IndexView>
  );
}

function Navbar() {
  return (
    // Render retrieves the original content of <div af-sock="navbar">
    // from the context and renders it.
    <Render>
      <Proxy sock={sock.navbar.home} merge>
        <Link to="/" />
      </Proxy>
    </Render>
  );
}
```

Every `Proxy` creates a new React context letting `Render` pick up wherever the `Proxy` left off.

## Proxy resolution

When a socket element is rendered, it walks up the component tree looking for proxies.

All these examples are functionally the same.

```jsx
export function Navbar1() {
  return (
    <Render>
      <Proxy sock={sock.user}>
        <Render>
          <Proxy sock={sock.user.name} text={username} />
          <Proxy sock={sock.user.picture} merge><img src={pictureUrl} /></Proxy>
        </Render>
      </Proxy>
    </Render>
  );
}

```jsx
export function Navbar2() {
  return (
    <Render>
      <Proxy sock={sock.user}>
        <Render>
          <Proxy sock={sock.user.name} text={username} />
        </Render>
      </Proxy>
      // "user.picture" proxy moved outside of "user"
      <Proxy sock={sock.user.picture} merge><img src={pictureUrl} /></Proxy>
    </Render>
  );
}

export function Navbar3() {
  return (
    <Render>
      // no "user" proxy at all
      <Proxy sock={sock.user.name} text={username} />
      <Proxy sock={sock.user.picture} merge><img src={pictureUrl} /></Proxy>
    </Render>
  );
}
```

Note that once a proxy is found, no further parents are checked.
